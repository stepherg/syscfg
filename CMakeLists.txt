cmake_minimum_required(VERSION 3.10)
project(syscfg C)

# Language & warnings
set(CMAKE_C_STANDARD 99)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
add_compile_options(-g -O0 -Wall -Wextra -Werror -Wno-sign-compare -DSC_POSIX_SEM)

# Shared lib
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

# Use standard install directory variables (bin, lib, lib64, include, etc.)
include(GNUInstallDirs)

# --------------------------------------------------------------------
# RPATH settings (build & install)
# --------------------------------------------------------------------
# Let executables find shared libs in the *build tree* (next to exe)
set(CMAKE_BUILD_RPATH "$ORIGIN")

# Let installed executables find shared libs after "cmake --install ."
# - $ORIGIN             : directory of the running executable
# - $ORIGIN/../lib*     : typical sibling lib dir (handles lib or lib64)
# - ${CMAKE_INSTALL_FULL_LIBDIR} : absolute fallback (/usr/local/lib[…])
set(CMAKE_INSTALL_RPATH
    "$ORIGIN;$ORIGIN/../${CMAKE_INSTALL_LIBDIR};${CMAKE_INSTALL_FULL_LIBDIR}"
)
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

# --------------------------------------------------------------------
# Targets
# --------------------------------------------------------------------
# Shared library: libsyscfg_lib.so
add_library(syscfg_lib SHARED
    syscfg_lib.c
)

# Headers in current source dir are public to dependents
target_include_directories(syscfg_lib
    PUBLIC
        ${CMAKE_CURRENT_SOURCE_DIR}
)

# Optional SONAME versioning
set_target_properties(syscfg_lib PROPERTIES
    VERSION 1.0.0
    SOVERSION 1
)

# Executable
add_executable(syscfg
    syscfgcmd.c
)

target_link_libraries(syscfg
    PRIVATE
        syscfg_lib
        # Add other libs if needed, e.g.: m pthread rt dl
)

# Ensure the built exe has a build-time RPATH using $ORIGIN
set_target_properties(syscfg PROPERTIES
    BUILD_RPATH "$ORIGIN"
    INSTALL_RPATH "${CMAKE_INSTALL_RPATH}"
)

# (Optional) tidy output dirs for build tree
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")

# --- Post-build symlinks next to built binary ---
add_custom_command(TARGET syscfg POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E make_directory $<TARGET_FILE_DIR:syscfg>
  COMMAND ${CMAKE_COMMAND} -E create_symlink $<TARGET_FILE_NAME:syscfg> $<TARGET_FILE_DIR:syscfg>/syscfg_check
  COMMAND ${CMAKE_COMMAND} -E create_symlink $<TARGET_FILE_NAME:syscfg> $<TARGET_FILE_DIR:syscfg>/syscfg_create
  COMMAND ${CMAKE_COMMAND} -E create_symlink $<TARGET_FILE_NAME:syscfg> $<TARGET_FILE_DIR:syscfg>/syscfg_destroy
  COMMAND ${CMAKE_COMMAND} -E create_symlink $<TARGET_FILE_NAME:syscfg> $<TARGET_FILE_DIR:syscfg>/syscfg_format
)

# -------------------------
# Install rules
# -------------------------
# Install the shared library
install(TARGETS syscfg_lib
  LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
  ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}  # for completeness on non-Linux
)

# Install the executable
install(TARGETS syscfg
  RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
)

# Create the same symlinks in the install tree's bin/
# Use ${CMAKE_COMMAND} -E create_symlink so they are links (not copies).
install(CODE [[
  file(MAKE_DIRECTORY "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/bin")
  execute_process(COMMAND "${CMAKE_COMMAND}" -E create_symlink "syscfg" "syscfg_check"
                  WORKING_DIRECTORY "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/bin")
  execute_process(COMMAND "${CMAKE_COMMAND}" -E create_symlink "syscfg" "syscfg_create"
                  WORKING_DIRECTORY "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/bin")
  execute_process(COMMAND "${CMAKE_COMMAND}" -E create_symlink "syscfg" "syscfg_destroy"
                  WORKING_DIRECTORY "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/bin")
  execute_process(COMMAND "${CMAKE_COMMAND}" -E create_symlink "syscfg" "syscfg_format"
                  WORKING_DIRECTORY "$ENV{DESTDIR}${CMAKE_INSTALL_PREFIX}/bin")
]])

# (Optional) install public headers
# Adjust the list if you have more headers to expose to users of the lib.
install(FILES syscfg.h syscfg_lib.h
  DESTINATION include
)
