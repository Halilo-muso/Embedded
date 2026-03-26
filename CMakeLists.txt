# CMake最低版本要求
cmake_minimum_required(VERSION 3.20)

# 项目名称和语言
project(STM32G474_Test C ASM)

# C标准
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# 可执行文件后缀
set(CMAKE_EXECUTABLE_SUFFIX ".elf")

# 芯片型号定义
set(MCU_FAMILY STM32G4xx)
set(MCU_MODEL STM32G474xx)
set(CPU_PARAMETERS
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
)

# 编译器选项
add_compile_options(
    ${CPU_PARAMETERS}
    -Wall
    -Wextra
    -Wpedantic
    -Wno-unused-parameter
    $<$<COMPILE_LANGUAGE:C>:-Wno-missing-prototypes>
    $<$<CONFIG:Debug>:-Og>
    $<$<CONFIG:Debug>:-g3>
    $<$<CONFIG:Debug>:-ggdb>
    $<$<CONFIG:Release>:-O3>
    $<$<CONFIG:Release>:-g0>
)

# 宏定义
add_compile_definitions(
    ${MCU_MODEL}
    USE_HAL_DRIVER
    $<$<CONFIG:Debug>:DEBUG>
)

# 头文件路径
include_directories(
    Core/Inc
    Drivers/${MCU_FAMILY}_HAL_Driver/Inc
    Drivers/${MCU_FAMILY}_HAL_Driver/Inc/Legacy
    Drivers/CMSIS/Device/ST/${MCU_FAMILY}/Include
    Drivers/CMSIS/Include
)

# 源文件
file(GLOB_RECURSE SOURCES
    "Core/Src/*.c"
    "Drivers/${MCU_FAMILY}_HAL_Driver/Src/*.c"
)

# 启动文件
set(STARTUP_SCRIPT "Startup/startup_stm32g474xx.s")

# 链接脚本
set(LINKER_SCRIPT "${CMAKE_SOURCE_DIR}/STM32G474XX_FLASH.ld")

# 创建可执行文件
add_executable(${PROJECT_NAME} ${SOURCES} ${STARTUP_SCRIPT})

# 链接器选项
target_link_options(${PROJECT_NAME} PRIVATE
    ${CPU_PARAMETERS}
    -T${LINKER_SCRIPT}
    -specs=nano.specs
    -lc
    -lm
    -Wl,-Map=${PROJECT_NAME}.map,--cref
    -Wl,--gc-sections
    -Wl,--print-memory-usage
)

# 生成hex和bin文件
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O ihex $<TARGET_FILE:${PROJECT_NAME}> ${PROJECT_NAME}.hex
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:${PROJECT_NAME}> ${PROJECT_NAME}.bin
    COMMENT "生成HEX和BIN文件"
)

# 打印固件大小
add_custom_command(TARGET ${PROJECT_NAME} POST_BUILD
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:${PROJECT_NAME}>
    COMMENT "固件大小统计"
)
