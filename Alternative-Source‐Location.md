In general, the `std::source_location` is sufficient, but unfortunately not all C++20 compilers are supporting this (looking at you: gcc-10).
Setting up an alternative backend is possible but slightly more advanced.

I'm showing here an example integrating [paweldac/source_location](https://github.com/paweldac/source_location) into mimic++.

First, we need the source. I'm using my general goto method [CPM](https://github.com/cpm-cmake/CPM.cmake) for this jub, but any other way will also work (e.g. CMake's built-in `FetchContent`).

```cmake
set(SOURCE_LOCATION_BUILD_TESTS OFF) # we do not need to build the tests of `paweldac/source_location`
CPMAddPackage("gh:paweldac/source_location@0.4")
```

Now, we need to integrate it into our own test-target. In this case `${TARGET_NAME}` contains the name of that target:
```cmake
target_link_libraries(${TARGET_NAME} PRIVATE
    nostd::source_location
)

# This tells mimic++ to use `nostd::source_location` instead of `std::source_location`.
target_compile_definitions(${TARGET_NAME} PRIVATE
    "MIMICPP_CONFIG_ALTERNATIVE_SOURCE_LOCATION_BACKEND=nostd::source_location"
)
```

The last step, is to actually tell mimic++ how to *use* this alternative backend.
This usually requires to specialize the `mimicpp::util::source_location::backend_traits` type, but fortunately these specializations are already available as an optional header file.
In this case, you just need to include the header `mimic++_ext/compatibility/paweldac-source_location.hpp` before any other mimic++-header.

And that's it.