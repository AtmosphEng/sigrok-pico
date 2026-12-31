# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.1.0)
set(toolchainVersion 13_3_Rel1)
set(picotoolVersion 2.1.0)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
set(PICO_BOARD pico CACHE STRING "Board type")

cmake_minimum_required(VERSION 3.13)

include(pico_sdk_import.cmake)

project(pico_sdk_sigrok C CXX ASM)
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(SIGROK_ADC_BITS 7 CACHE STRING "Analogue sample resolution: 7 or 12 bits")
set_property(CACHE SIGROK_ADC_BITS PROPERTY STRINGS 7 12)
if(NOT SIGROK_ADC_BITS MATCHES "^(7|12)$")
    message(FATAL_ERROR "SIGROK_ADC_BITS must be 7 or 12")
endif()
set(SIGROK_PICO_MODE 2 CACHE STRING "Pin mode: 0 baseline, 1 digital26, 2 digital32")
set_property(CACHE SIGROK_PICO_MODE PROPERTY STRINGS 0 1 2)
if(NOT SIGROK_PICO_MODE MATCHES "^[012]$")
    message(FATAL_ERROR "SIGROK_PICO_MODE must be 0, 1 or 2")
endif()
#See https://github.com/pico-coder/sigrok-pico/pull/63/  
#setting this allows the DTR to be ignored.  In addition to this, the use of 
#tud_cdc_connected should be replaced with tud_ready.
add_definitions(-DPICO_STDIO_USB_CONNECTION_WITHOUT_DTR=1)
pico_sdk_init()

add_executable(pico_sdk_sigrok
  pico_sdk_sigrok.c
  sr_device.c
)
target_compile_definitions(pico_sdk_sigrok PRIVATE
    SIGROK_ADC_BITS=${SIGROK_ADC_BITS}
    PICO_MODE=${SIGROK_PICO_MODE}
)

pico_enable_stdio_usb(pico_sdk_sigrok 1)
pico_enable_stdio_uart(pico_sdk_sigrok 0)

pico_add_extra_outputs(pico_sdk_sigrok)

target_link_libraries(
    pico_sdk_sigrok 
    pico_stdlib
    hardware_adc
    hardware_dma
    hardware_pio
    hardware_sync
#    hardware_sio
#    hardware_gpio
#    hardware_timer
    pico_multicore
    pico_stdio_usb
)
