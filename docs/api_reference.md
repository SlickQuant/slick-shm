# slick-shm API Reference

## Table of Contents

- [Core Classes](#core-classes)
  - [shared_memory](#shared_memory)
  - [shared_memory_view](#shared_memory_view)
- [Types and Enums](#types-and-enums)
- [Error Handling](#error-handling)

## Core Classes

### shared_memory

Owns a named shared memory segment's mapping in this process. The destructor unmaps and closes it.

#### Constructors

These throw `shared_memory_error` on failure:

```cpp
// Create new shared memory (fail if exists)
shared_memory(const char* name, std::size_t size, create_only_t,
              access_mode mode = access_mode::read_write);

// Create or open shared memory
shared_memory(const char* name, std::size_t size, open_or_create_t,
              access_mode mode = access_mode::read_write);

// Create, or resize if it exists. Not every platform applies the
// requested size; see "Sizing an existing segment" below.
shared_memory(const char* name, std::size_t size, open_always_t,
              access_mode mode = access_mode::read_write);

// Open existing shared memory
shared_memory(const char* name, open_existing_t,
              access_mode mode = access_mode::read_write);
```

Each one also has a no-throw form that takes `std::nothrow` as its last argument. Check `is_valid()` and `last_error()` after constructing it:

```cpp
shared_memory shm(name, size, create_only, access_mode::read_write, std::nothrow);
if (!shm.is_valid()) {
    std::cerr << "Error: " << shm.last_error().message() << std::endl;
}
```

#### Member Functions

##### data()

```cpp
void* data() noexcept;
const void* data() const noexcept;
```

Returns a pointer to the mapped memory, or `nullptr` if the object is invalid.

##### size()

```cpp
std::size_t size() const noexcept;
```

Returns the mapped size in bytes, or 0 if the object is invalid.

##### name()

```cpp
const char* name() const noexcept;
```

Returns the segment name.

##### is_valid()

```cpp
bool is_valid() const noexcept;
```

Returns `true` if the memory is mapped.

##### last_error()

```cpp
std::error_code last_error() const noexcept;
```

Returns the last error code. This is how the no-throw constructors report failure.

##### mode()

```cpp
access_mode mode() const noexcept;
```

Returns the access mode (`read_only` or `read_write`).

##### is_creator()

```cpp
bool is_creator() const noexcept;
```

Returns `true` if this object created the segment and `false` if it opened an existing one. Use it to decide which process initializes the segment or cleans it up.

What it returns:

- `create_only`: always `true`, since it only succeeds by creating
- `open_existing`: always `false`, since it only succeeds by opening
- `open_or_create`: `true` if it created the segment, `false` if it opened one
- `open_always`: `true` if it created the segment, `false` if it opened one
- After a move, the moved-to object has the flag and the moved-from object returns `false`
- An invalid or default-constructed object returns `false`

How each platform decides:

- Windows: `true` unless `CreateFileMapping()` set `ERROR_ALREADY_EXISTS`
- POSIX: `true` when `shm_open()` with `O_CREAT | O_EXCL` succeeded

For example:

```cpp
shared_memory shm(name, 1024, open_or_create);
if (shm.is_creator()) {
    std::cout << "Created new shared memory" << std::endl;
    // Initialize data structures
} else {
    std::cout << "Opened existing shared memory" << std::endl;
    // Use existing data
}
```

##### unmap()

```cpp
void unmap() noexcept;
```

Unmaps the memory but leaves the handle open.

##### close()

```cpp
void close() noexcept;
```

Unmaps the memory and closes the handle. The destructor calls this for you.

#### Static Functions

##### remove()

```cpp
static bool remove(const char* name) noexcept;
```

Removes (unlinks) a segment by name.

- **Windows**: does nothing and returns `true`, because the kernel frees the segment when its last handle closes
- **POSIX**: calls `shm_unlink()`

##### exists()

```cpp
static bool exists(const char* name) noexcept;
```

Returns `true` if a segment with this name exists.

#### Example

```cpp
using namespace slick::shm;

// Create shared memory
shared_memory shm("my_shm", 1024, create_only);

// Write data
std::memcpy(shm.data(), "Hello, World!", 14);

// Open in another process
shared_memory reader("my_shm", open_existing, access_mode::read_only);
std::cout << static_cast<const char*>(reader.data()) << std::endl;

// Cleanup
shared_memory::remove("my_shm");
```

### shared_memory_view

A non-owning view of a mapped segment.

The view owns nothing, not even its name. `name()` returns a pointer borrowed from the `shared_memory` object (or the caller's buffer) the view was built from, so that source must outlive every view of it.

You can still move the source. `shared_memory` keeps its name in address-stable storage, so a view survives a move or move-assignment of its source, including a `std::vector<shared_memory>` reallocation. Building a view from a temporary `shared_memory` won't compile.

Copying a view never allocates, since it only copies pointers and plain values.
That makes views cheap to pass by value, including into worker threads.

#### Constructors

```cpp
// Default constructor
shared_memory_view() noexcept;

// Construct from shared_memory
explicit shared_memory_view(const shared_memory& shm) noexcept;

// Construct from raw parameters
shared_memory_view(void* data, std::size_t size, const char* name,
                   access_mode mode = access_mode::read_write) noexcept;
```

#### Member Functions

It has the same accessors as `shared_memory`:

- `data()`
- `size()`
- `name()`
- `is_valid()`
- `mode()`

#### Example

```cpp
shared_memory shm("test", 256, create_only);
shared_memory_view view(shm);

// Pass view to functions without transferring ownership
process_data(view);
```

## Types and Enums

### access_mode

```cpp
enum class access_mode {
    read_only,   // Read-only access
    read_write   // Read and write access
};
```

`access_mode` describes the calling process's own mapping, not the segment. A segment created with `access_mode::read_only` gives *this* process a read-only mapping, and another process can still open the same segment read-write. That holds on every platform. On Windows the library always creates the underlying section read-write, so a read-only creator can't lock out later writers.

### create_mode

```cpp
enum class create_mode {
    create_only,      // Create new, fail if exists
    open_or_create,   // Open existing or create new
    open_always       // Create, or resize an existing segment where possible
};
```

#### Sizing an existing segment

The `size` you pass is only guaranteed to apply when the call creates the segment. When `open_or_create` or `open_always` finds an existing segment, what happens to its size depends on the platform:

| Platform | `open_always` against an existing segment of a different size |
|----------|--------------------------------------------------------------|
| Linux    | Resized to the requested size. It can grow or shrink, even while other processes have it mapped, and those processes get `SIGBUS` if they touch memory past the new end |
| macOS    | Resized only when no other process has it open. Otherwise the existing size is kept (`ftruncate` reports `EINVAL`) |
| Windows  | Never resized. The existing section comes back unchanged |

`open_or_create` never tries to resize, on any platform.

That means **`size()` can come back smaller than you asked for.** Size your work from `size()`, not from the value you passed in.

```cpp
shared_memory shm("my_shm", 16384, open_always);

if (shm.size() < 16384) {
    // An existing, smaller segment this platform would not resize.
    // Writing 16384 bytes here would run off the end of the mapping.
}
```

Use `create_only` when the size has to be exact. It fails if the segment already exists, so you never get one that somebody else sized.

### Tag Types

```cpp
inline constexpr create_only_t create_only{};
inline constexpr open_or_create_t open_or_create{};
inline constexpr open_always_t open_always{};
inline constexpr open_existing_t open_existing{};
```

Pass one of these tags to pick a constructor.

## Error Handling

### errc Enum

```cpp
enum class errc {
    success = 0,
    already_exists,
    not_found,
    permission_denied,
    invalid_argument,
    size_mismatch,
    mapping_failed,
    invalid_size,
    invalid_name,
    unknown_error
};
```

### shared_memory_error Exception

```cpp
class shared_memory_error : public std::system_error {
    // Thrown by throwing constructors on error
};
```

#### Example

```cpp
try {
    shared_memory shm("test", 1024, create_only);
} catch (const shared_memory_error& e) {
    std::cerr << "Error: " << e.what() << std::endl;
    std::cerr << "Code: " << e.code().value() << std::endl;
}
```

### Error Category

```cpp
const std::error_category& shm_category() noexcept;
std::error_code make_error_code(errc e) noexcept;
```

## Thread Safety

A single `shared_memory` object is not thread-safe, so don't touch one object from several threads without your own synchronization.

Separate `shared_memory` objects in different threads can map the same segment.

Synchronizing access to the shared data itself is up to you, for example with `std::atomic` or a mutex that lives in the shared memory.

## Platform Notes

See [platform_notes.md](platform_notes.md) for platform-specific behavior and limitations.
