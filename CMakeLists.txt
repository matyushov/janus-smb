# janus client SDK (libjanus_smb): builds the Rust crate `janus-smb-ffi` with cargo and exposes it as
# CMake targets, and installs a relocatable package:
#
#   cmake -S . -B build && cmake --build build && cmake --install build --prefix /opt/janus
#
#   # in an application:
#   find_package(janus-smb CONFIG REQUIRED)
#   target_link_libraries(app PRIVATE janus-smb::client_static)   # or janus-smb::client_shared
#
# Targets (the same names in this build tree and in the installed package):
#   janus-smb::client_static  libjanus_smb.a + the system libraries it needs + headers
#   janus-smb::client_shared  libjanus_smb.dylib / .so / .dll + headers
#   janus-smb::mount_macos    (macOS only) frameworks for <janus/mount_macos.hpp>
cmake_minimum_required(VERSION 3.20)
# The release version has ONE source: [workspace.package] in Cargo.toml (the first line that starts
# with `version = "`). CMake, the installed CMake package and the .pc files follow it.
file(STRINGS "${CMAKE_CURRENT_SOURCE_DIR}/Cargo.toml" _janus_version_lines REGEX "^version = \"[0-9]+\\.[0-9]+\\.[0-9]+")
list(GET _janus_version_lines 0 _janus_version_line)
string(REGEX REPLACE "^version = \"([0-9]+\\.[0-9]+\\.[0-9]+).*" "\\1" JANUS_VERSION "${_janus_version_line}")
if(NOT JANUS_VERSION MATCHES "^[0-9]+\\.[0-9]+\\.[0-9]+$")
  message(FATAL_ERROR "cannot read the version from Cargo.toml (got '${JANUS_VERSION}')")
endif()
project(janus-smb VERSION ${JANUS_VERSION} LANGUAGES C CXX)

include(GNUInstallDirs)
include(CMakePackageConfigHelpers)

option(JANUS_BUILD_EXAMPLES "Build the examples/ directory" OFF)
set(JANUS_CARGO_PROFILE "release" CACHE STRING "cargo profile of libjanus_smb: release or debug")

# ---- build libjanus_smb with cargo -------------------------------------------------------------
find_program(JANUS_CARGO cargo HINTS "$ENV{HOME}/.cargo/bin" "$ENV{CARGO_HOME}/bin")
if(NOT JANUS_CARGO)
  message(FATAL_ERROR "cargo not found: install Rust (https://rustup.rs); the toolchain is pinned by rust-toolchain.toml")
endif()

set(JANUS_CARGO_DIR "${CMAKE_BINARY_DIR}/cargo")
if(JANUS_CARGO_PROFILE STREQUAL "release")
  set(_cargo_profile_flag --release)
endif()
set(_out "${JANUS_CARGO_DIR}/${JANUS_CARGO_PROFILE}")

if(WIN32)
  set(_static "${_out}/janus_smb.lib")
  set(_shared "${_out}/janus_smb.dll")
  set(_implib "${_out}/janus_smb.dll.lib")
elseif(APPLE)
  set(_static "${_out}/libjanus_smb.a")
  set(_shared "${_out}/libjanus_smb.dylib")
else()
  set(_static "${_out}/libjanus_smb.a")
  set(_shared "${_out}/libjanus_smb.so")
endif()

# cargo is incremental: running it every build is a no-op when nothing changed.
add_custom_target(janus_cargo ALL
  COMMAND "${JANUS_CARGO}" build -p janus-smb-ffi ${_cargo_profile_flag} --target-dir "${JANUS_CARGO_DIR}"
  WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
  BYPRODUCTS "${_static}" "${_shared}"
  COMMENT "cargo build -p janus-smb-ffi (${JANUS_CARGO_PROFILE})"
  VERBATIM)

# The C header is generated from crates/janus-smb-ffi/src/lib.rs by cbindgen (not committed).
# By hand:  cargo run -p janus-smb-ffi --example gen_header -- <dir>/janus/janus.h
set(JANUS_GEN_INCLUDE "${CMAKE_BINARY_DIR}/include")
set(JANUS_HEADER "${JANUS_GEN_INCLUDE}/janus/janus.h")
add_custom_command(OUTPUT "${JANUS_HEADER}"
  COMMAND "${JANUS_CARGO}" run -q -p janus-smb-ffi ${_cargo_profile_flag} --example gen_header
          --target-dir "${JANUS_CARGO_DIR}" -- "${JANUS_HEADER}"
  WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}"
  DEPENDS crates/janus-smb-ffi/src/lib.rs crates/janus-smb-ffi/cbindgen.toml crates/janus-smb-ffi/examples/gen_header.rs
  COMMENT "cbindgen: janus.h"
  VERBATIM)
add_custom_target(janus_header ALL DEPENDS "${JANUS_HEADER}")

# System libraries the static library needs (`cargo rustc -p janus-smb-ffi --release --
# --print native-static-libs`). macOS was checked locally; Linux/Windows are the values rustc
# reports for these targets and are verified by CI.
if(APPLE)
  set(JANUS_NATIVE_LIBS iconv m)
elseif(WIN32)
  set(JANUS_NATIVE_LIBS ws2_32 userenv bcrypt ntdll advapi32 kernel32 synchronization)
else()
  set(JANUS_NATIVE_LIBS gcc_s util rt pthread m dl c)
endif()

add_library(janus_client_static INTERFACE)
add_library(janus-smb::client_static ALIAS janus_client_static)
target_include_directories(janus_client_static INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include" "${JANUS_GEN_INCLUDE}")
target_link_libraries(janus_client_static INTERFACE "${_static}" ${JANUS_NATIVE_LIBS})
target_compile_features(janus_client_static INTERFACE cxx_std_17)
add_dependencies(janus_client_static janus_cargo janus_header)

add_library(janus_client_shared INTERFACE)
add_library(janus-smb::client_shared ALIAS janus_client_shared)
target_include_directories(janus_client_shared INTERFACE "${CMAKE_CURRENT_SOURCE_DIR}/include" "${JANUS_GEN_INCLUDE}")
if(WIN32)
  target_link_libraries(janus_client_shared INTERFACE "${_implib}")
else()
  target_link_libraries(janus_client_shared INTERFACE "${_shared}")
endif()
target_compile_definitions(janus_client_shared INTERFACE JANUS_SHARED)
target_compile_features(janus_client_shared INTERFACE cxx_std_17)
add_dependencies(janus_client_shared janus_cargo janus_header)

if(APPLE)
  add_library(janus_mount_macos INTERFACE)
  add_library(janus-smb::mount_macos ALIAS janus_mount_macos)
  target_link_libraries(janus_mount_macos INTERFACE "-framework NetFS" "-framework CoreFoundation")
endif()

# ---- install --------------------------------------------------------------------------------
install(DIRECTORY include/janus DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}" FILES_MATCHING PATTERN "*.hpp")
install(FILES "${JANUS_HEADER}" DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/janus")
install(FILES "${_static}" DESTINATION "${CMAKE_INSTALL_LIBDIR}")
if(WIN32)
  install(FILES "${_shared}" DESTINATION "${CMAKE_INSTALL_BINDIR}")
  install(FILES "${_implib}" DESTINATION "${CMAKE_INSTALL_LIBDIR}")
else()
  install(FILES "${_shared}" DESTINATION "${CMAKE_INSTALL_LIBDIR}")
endif()

set(JANUS_INSTALL_CMAKEDIR "${CMAKE_INSTALL_LIBDIR}/cmake/janus-smb")
configure_package_config_file(cmake/janus-smb-config.cmake.in "${CMAKE_BINARY_DIR}/janus-smb-config.cmake"
  INSTALL_DESTINATION "${JANUS_INSTALL_CMAKEDIR}"
  PATH_VARS CMAKE_INSTALL_INCLUDEDIR CMAKE_INSTALL_LIBDIR CMAKE_INSTALL_BINDIR)
write_basic_package_version_file("${CMAKE_BINARY_DIR}/janus-smb-config-version.cmake"
  VERSION "${PROJECT_VERSION}" COMPATIBILITY SameMajorVersion ARCH_INDEPENDENT)
install(FILES "${CMAKE_BINARY_DIR}/janus-smb-config.cmake" "${CMAKE_BINARY_DIR}/janus-smb-config-version.cmake"
  DESTINATION "${JANUS_INSTALL_CMAKEDIR}")

# pkg-config: janus-smb.pc (shared) and janus-smb-static.pc (static + its system libraries)
set(_pc_libs "")
foreach(l ${JANUS_NATIVE_LIBS})
  string(APPEND _pc_libs " -l${l}")
endforeach()
set(JANUS_PC_PRIVATE_LIBS "${_pc_libs}")
if(APPLE)
  set(JANUS_PC_MOUNT_LIBS "-framework NetFS -framework CoreFoundation")
endif()
configure_file(cmake/janus-smb.pc.in "${CMAKE_BINARY_DIR}/janus-smb.pc" @ONLY)
configure_file(cmake/janus-smb-static.pc.in "${CMAKE_BINARY_DIR}/janus-smb-static.pc" @ONLY)
install(FILES "${CMAKE_BINARY_DIR}/janus-smb.pc" "${CMAKE_BINARY_DIR}/janus-smb-static.pc"
  DESTINATION "${CMAKE_INSTALL_LIBDIR}/pkgconfig")

if(JANUS_BUILD_EXAMPLES)
  add_subdirectory(examples)
endif()
