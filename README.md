# native-kt-cmake

CMake implementation of native-kt generator.

### Usage

#### Cmake (>= 3.24) 

```cmake
# Enable FetchContent
include(FetchContent)

# Add dependency and generate
FetchContent_Declare(
        nativekt
        GIT_REPOSITORY https://github.com/husker-dev/native-kt-cmake.git
        GIT_TAG        4.1.4
)
FetchContent_MakeAvailable(nativekt)

# Create the target (must be OBJECT)
add_library(my_lib OBJECT main.c)

# Generate and link bindings
nativekt_configure(my_lib "nativekt.toml")
```

#### C/C++/ObjC
```c
#include <nativekt.h>

void hello_world() {
    // ...
}
```
