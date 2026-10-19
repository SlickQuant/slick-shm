# Platform-specific notes

## Table of contents

- [Windows](#windows)
- [Linux](#linux)
- [macOS](#macos)
- [Name requirements](#name-requirements)
- [Size limits](#size-limits)
- [Permissions](#permissions)
- [Cleanup behavior](#cleanup-behavior)

## Windows

### Implementation

- `CreateFileMapping()` / `OpenFileMapping()` create and open the segment
- `MapViewOfFile()` maps it
- Backed by the system paging file

### Name format

- Names are used as-is, with no prefix added
- You can add an object namespace prefix (matched case-insensitively):
  - `Global\` for access across sessions (needs the right privileges)
  - `Local\` for the current session (the default when there's no prefix)
  - `Session\<id>\` for a specific terminal services session
- Invalid characters: `\ / : * ? " < > |`. The one backslash a name may contain
  is the separator after a leading namespace prefix
- Maximum length: 255 characters, prefix included

### Example names

```cpp
// Local to current session
shared_memory shm("my_shm", 1024, create_only);

// Global (cross-session, requires privileges)
shared_memory shm("Global\\my_shm", 1024, create_only);

// Local (explicit)
shared_memory shm("Local\\my_shm", 1024, create_only);

// Specific session
shared_memory shm("Session\\1\\my_shm", 1024, create_only);
```

### Size limits

- Maximum size: limited by available address space
- 32-bit: about 2-3 GB in practice
- 64-bit: very large (limited by physical plus virtual memory)

Windows rounds the size up to the system page size, typically 4KB. A 2048-byte
request gives you 4096 bytes, and `size()` reports the rounded value. The
creator and every opener see the same size.

### Cleanup

- The kernel frees the segment when the last handle closes. That covers crashes
  too, since a dead process's handles get closed
- `shared_memory::remove()` does nothing and always returns `true`

### Permissions

- Access is controlled by ACLs
- The library uses the default security descriptor, which comes from the process,
  and doesn't let you supply your own

## Linux

### Implementation

- POSIX shared memory: `shm_open()` / `shm_unlink()`
- `mmap()` maps it
- Backed by tmpfs (usually `/dev/shm`)

### Name format

- Names must start with `/`
- The library adds the `/` if it's missing
- No `/` anywhere except the start
- Maximum length: usually 255 characters (`NAME_MAX`)

### Example names

```cpp
// Automatically prefixed with '/'
shared_memory shm("my_shm", 1024, create_only);  // Becomes "/my_shm"

// Explicit prefix
shared_memory shm("/my_shm", 1024, create_only);
```

### Size limits

The tmpfs mounted at `/dev/shm` caps the total of all POSIX shared memory on the
system:

- Default size: half of physical RAM
- Check available space: `df -h /dev/shm`
- Increase: `sudo mount -o remount,size=8G /dev/shm` (or an `/etc/fstab` entry)
- Docker gives containers only 64 MB by default. Raise it with `docker run --shm-size=1g`
- Under cgroups, pages are charged to the process that first touches them

`kernel.shmmax` and `kernel.shmall` don't apply. They govern System V shared
memory (`shmget()`), a separate mechanism this library doesn't use, and since
Linux 4.14 their defaults are effectively unlimited anyway.

`ftruncate()` extends the object sparsely. Asking for more than `/dev/shm` can
hold may succeed at creation and fail much later, when a process touches a page
tmpfs can't back and gets `SIGBUS`. Check `df -h /dev/shm` before you size a
segment.

### Cleanup

- A segment stays until someone calls `shm_unlink()`, which is what
  `shared_memory::remove()` does
- That includes segments left by a crashed process, so clean those up by hand
- `ls /dev/shm` lists what exists

### Permissions

- Default: 0666, masked by the umask
- Actual permissions = 0666 & ~umask
- With umask 0022 you get 0644 (rw-r--r--)

## macOS

### Implementation

- POSIX shared memory: `shm_open()` / `shm_unlink()`
- `mmap()` maps it
- Backed by anonymous memory (Linux uses tmpfs)

### Name format

- Same as Linux: names must start with `/`
- The library adds the `/` if it's missing
- No `/` anywhere except the start
- Maximum length: 31 characters counting the leading `/`, far shorter than Linux

### Example names

```cpp
// Keep names short on macOS!
shared_memory shm("shm", 1024, create_only);  // Becomes "/shm"
```

### Size limits

- There is no dedicated tunable. POSIX shared memory is backed by anonymous
  memory, so the practical ceiling is physical memory plus swap, and the process
  address space
- macOS has no `/dev/shm`, and the objects don't show up in the filesystem
- In practice the size is fixed at creation: `ftruncate()` fails with `EINVAL`
  once another process has the object open, so every opener sees the creator's
  size

`kern.sysv.shmmax` and the related settings don't apply. They govern System V
shared memory (`shmget()`), which this library doesn't use.

### Cleanup

- Same as Linux: a segment stays until you call `shared_memory::remove()`

### Permissions

- Same as Linux: 0666 masked by the umask

## Name requirements

### Cross-platform safe names

To keep a name portable:

- Keep it to 30 characters or fewer, so it fits macOS's 31 with the `/` the library adds
- Use only letters, digits, and underscores: `[a-zA-Z0-9_]`
- Start with a letter or underscore
- Leave off any prefix and let the library add what each platform needs

### Examples

```cpp
// Good: portable
"my_shared_memory"
"shm_buffer_1"
"data_exchange"

// Avoid: may not work on every platform
"my-shared-memory"          // Contains '-'
"very_long_shared_memory_name_that_exceeds_limit"  // Too long for macOS
"Global\\my_shm"            // Windows-specific
"/my_shm"                   // POSIX-specific (but library handles this)
```

## Size limits

### Summary table

| Platform | Backing Store | Typical Ceiling |
|----------|---------------|-----------------|
| Windows 64-bit | Paging file | TB range (address space) |
| Windows 32-bit | Paging file | ~2-3 GB (address space) |
| Linux | `/dev/shm` tmpfs | Half of RAM (64 MB under Docker) |
| macOS | Anonymous memory | Physical memory + swap |

### Recommendations

Under 1 MB works everywhere. Between 1 MB and 100 MB, check `df -h /dev/shm` on
Linux; Docker's 64 MB default is usually the first limit people hit. Above
100 MB, remount `/dev/shm` larger on Linux or run containers with `--shm-size`.

## Permissions

### Windows

- Uses the process security context
- The default permissions are usually enough
- The library doesn't expose ACLs
- The file mapping is always created with `PAGE_READWRITE`.
  `access_mode::read_only` restricts the view this process maps, not the
  segment. A `PAGE_READONLY` mapping would stop every later process from mapping
  it for writing, and POSIX has no such restriction.

### POSIX (Linux/macOS)

- Default: 0666 & ~umask
- That usually gives 0644 (rw-r--r--), so the owner can read and write and
  everyone else can only read
- The library has no finer control and uses the defaults

## Cleanup behavior

### Windows

```cpp
shared_memory shm("test", 1024, create_only);
// ... use shared memory ...
// Cleanup is automatic when shm goes out of scope
// No need to call remove()
```

### POSIX (Linux/macOS)

```cpp
shared_memory shm("test", 1024, create_only);
// ... use shared memory ...
shm.close();  // Optional: explicit close

// IMPORTANT: Must remove to prevent leak
shared_memory::remove("test");
```

A failed construction cleans up after itself. If this call created the segment
and a later step (sizing or mapping) fails, the segment is unlinked again before
the error comes back. Only segments that were created successfully need
`remove()`.

### Best practice

In portable code, always call `remove()`:

```cpp
{
    shared_memory shm("test", 1024, create_only);
    // ... use shared memory ...
}  // Unmapped and closed here

// Explicit remove (no-op on Windows, removes on POSIX)
shared_memory::remove("test");
```

## Known issues and limitations

### All platforms

- No built-in synchronization (use `std::atomic` or your own locks)
- No size discovery at creation; you have to pass a size
- No resize operation
- `open_always` doesn't guarantee the requested size. Only Linux actually
  resizes an existing segment. macOS resizes one only when no other process has
  it open; otherwise `ftruncate` reports `EINVAL` and the library keeps the
  existing size instead of failing. Windows never resizes an existing section:
  `CreateFileMapping()` returns it as it is and ignores the requested size. So
  `size()` can be **smaller than requested** on macOS and Windows. On Linux an
  existing segment can be **shrunk while other processes have it mapped**, and
  they'll get `SIGBUS` past the new end. Drive your writes from `size()`, not
  from the size you passed in, and use `create_only` when the size has to be
  exact. See [Sizing an existing segment](api_reference.md#sizing-an-existing-segment)
  in the API reference.

### Windows

- `remove()` does nothing because it isn't needed
- The `Global\` namespace needs admin privileges in some setups

### POSIX

- Segments outlive a crash and have to be cleaned up by hand
- macOS limits names to 31 characters
- Large allocations may need system limits raised

## Debugging

### Windows

```powershell
# No direct way to list shared memory objects
# Use Process Explorer or similar tools
```

### Linux

```bash
# List shared memory segments
ls -lh /dev/shm

# Check the size limit (the /dev/shm mount, not kernel.shmmax)
df -h /dev/shm

# Remove orphaned segment
rm /dev/shm/my_shm
```

### macOS

```bash
# Similar to Linux but names are in a different location
# Use `ipcs -m` to list shared memory segments
ipcs -m

# Remove with ipcrm or shm_unlink
```

## Summary

- Use short alphanumeric names.
- Check the system limits before large allocations.
- Call `remove()` in portable code.
- The default permissions are usually fine.
- Windows and POSIX differ mostly in cleanup and naming.
