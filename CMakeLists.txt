# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NEVER EDIT THE NEXT LINES for Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
   set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
if(NOT DEFINED PICO_SDK_PATH AND NOT DEFINED ENV{PICO_SDK_PATH})
    set(PICO_SDK_PATH ${USERHOME}/.pico-sdk/sdk/2.0.0)
endif()
if(NOT DEFINED PICO_TOOLCHAIN_PATH AND NOT DEFINED ENV{PICO_TOOLCHAIN_PATH})
    set(_default_pico_toolchain_path ${USERHOME}/.pico-sdk/toolchain/13_2_Rel1)
    if(EXISTS "${_default_pico_toolchain_path}")
        set(PICO_TOOLCHAIN_PATH ${_default_pico_toolchain_path})
    endif()
endif()
if(NOT DEFINED pioasm_HINT)
    set(pioasm_HINT ${USERHOME}/.pico-sdk/tools/2.0.0/pioasm)
endif()
if(EXISTS "${pioasm_HINT}")
    set(pioasm_DIR ${pioasm_HINT})
endif()
if(NOT DEFINED picotool_HINT)
    set(picotool_HINT ${USERHOME}/.pico-sdk/picotool/2.0.0/picotool)
endif()
if(EXISTS "${picotool_HINT}")
    set(picotool_DIR ${picotool_HINT})
endif()
if(PICO_TOOLCHAIN_PATH MATCHES "RISCV")
    set(PICO_PLATFORM rp2350-riscv CACHE STRING "Pico Platform")
    if(PICO_TOOLCHAIN_PATH MATCHES "COREV")
        set(PICO_COMPILER pico_riscv_gcc_zcb_zcmp)
    endif()
endif()
# ====================================================================================
set(PICO_BOARD pico2 CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

if (PICO_SDK_VERSION_STRING VERSION_LESS "1.4.0")
  message(FATAL_ERROR "Raspberry Pi Pico SDK version 1.4.0 (or later) required. Your version is ${PICO_SDK_VERSION_STRING}")
endif()

project(fastboot_rebooter C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# Add executable. Default name is the project name, version 0.1

add_executable(fastboot_rebooter fastboot_rebooter.c )

pico_generate_pio_header(fastboot_rebooter ${CMAKE_CURRENT_LIST_DIR}/ws2812.pio OUTPUT_DIR ${CMAKE_CURRENT_LIST_DIR}/generated)

pico_set_program_name(fastboot_rebooter "fastboot_rebooter")
pico_set_program_version(fastboot_rebooter "0.1")

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(fastboot_rebooter 1)
pico_enable_stdio_usb(fastboot_rebooter 0)

# Add the standard library to the build
target_link_libraries(fastboot_rebooter
        pico_stdlib
        tinyusb_host)
# Add any user requested libraries
target_link_libraries(fastboot_rebooter
        hardware_pio
        )

# Add the standard include files to the build
target_include_directories(fastboot_rebooter PRIVATE
  ${PICO_SDK_PATH}/lib/tinyusb/src # Include TinyUSB include directories
  ${CMAKE_CURRENT_LIST_DIR}
  ${CMAKE_CURRENT_LIST_DIR}/.. # for our common lwipopts or any other standard includes, if required
)

pico_add_extra_outputs(fastboot_rebooter)

