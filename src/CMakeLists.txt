# CMakeLists.txt for sloader

CMAKE_MINIMUM_REQUIRED(VERSION 3.14)
set(PRJNAME sloader)
project(${PRJNAME} C ASM)

set(ELF ${PRJNAME}.elf)
set(UF2 ${PRJNAME}.uf2)
set(MAP ${PRJNAME}.map)

add_compile_options(
    -Wall
    -march=armv6-m
    -mthumb
    -ffreestanding
    -g3
    -O0
)

include_directories(
    ${CMAKE_SOURCE_DIR}/include
)

file(GLOB SOURCES
    ${CMAKE_SOURCE_DIR}/*.c
    ${CMAKE_SOURCE_DIR}/boot/*.c
)

message(STATUS "sources=${SOURCES}")

add_executable(sloader.elf ${SOURCES})

target_link_options(${ELF} PRIVATE
    -nostartfiles
    -nostdlib
    -Wl,-Map=${MAP},--gc-sections
    -T${CMAKE_SOURCE_DIR}/linker/${BOARD_NAME}_memmap.ld
)

target_link_libraries(${ELF} gcc)

add_custom_command(
    TARGET ${ELF} POST_BUILD
    COMMAND ${CMAKE_SIZE} ${ELF}
    COMMENT "Calculating size..."
)

if (EXISTS ${PICOTOOL})
    add_custom_command(
        TARGET ${ELF} POST_BUILD
        COMMAND ${PICOTOOL} uf2 convert ${ELF} ${UF2}
        COMMENT "Converting ELF to UF2..."
    )
else()
    message(WARNING "picotool not found - skipping US2 conversion.")
endif()
