# STM32G474 VSCode + CMake + Ninja + OpenOCD 工具链说明

## 项目文件结构

```
STM32G474_Test/
├── .vscode/
│   ├── tasks.json          # VSCode 任务配置
│   ├── launch.json         # 调试配置
│   ├── c_cpp_properties.json  # C/C++ 插件配置
│   └── settings.json       # VSCode 工作区设置
├── cmake/
│   └── arm-none-eabi-gcc.cmake  # CMake 交叉编译工具链文件
├── Core/
│   ├── Inc/                # 用户头文件
│   └── Src/                # 用户源文件
├── Drivers/
│   ├── CMSIS/              # ARM CMSIS 核心库
│   └── STM32G4xx_HAL_Driver/  # ST HAL 驱动库
├── Startup/
│   └── startup_stm32g474xx.s  # 启动文件（汇编）
├── CMakeLists.txt          # CMake 构建脚本
├── STM32G474XX_FLASH.ld    # 链接脚本
└── STM32G474_Test.ioc      # STM32CubeMX 工程文件
```

---

## 核心文件说明

### CMakeLists.txt

CMake 的构建描述文件，相当于整个项目的"构建说明书"。它告诉 CMake：

- 使用哪个 C 标准（C11）
- 目标芯片的编译参数（`-mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard`）
- 需要编译哪些源文件
- 头文件在哪里
- 宏定义（`STM32G474xx`、`USE_HAL_DRIVER`）
- 链接脚本路径
- 编译完成后自动生成 `.hex` 和 `.bin` 文件

### cmake/arm-none-eabi-gcc.cmake（工具链文件）

告诉 CMake 不要用本机的 gcc，而是用 ARM 交叉编译器。关键设置：

- `CMAKE_C_COMPILER` → `arm-none-eabi-gcc.exe`
- `CMAKE_SYSTEM_NAME = Generic` → 表示裸机环境，没有操作系统
- `CMAKE_TRY_COMPILE_TARGET_TYPE = STATIC_LIBRARY` → 防止 CMake 在检测编译器时尝试链接可执行文件（裸机环境下会失败）

**必须在 cmake configure 时通过 `-DCMAKE_TOOLCHAIN_FILE` 传入，否则 CMake 会用本机 gcc。**

### STM32G474XX_FLASH.ld（链接脚本）

告诉链接器如何把编译好的代码放进芯片的内存：

- `FLASH`：起始地址 `0x08000000`，大小 512K — 存放程序代码
- `RAM`：起始地址 `0x20000000`，大小 128K — 存放运行时数据
- 各个 section（`.text`、`.data`、`.bss`）的放置规则

### Startup/startup_stm32g474xx.s（启动文件）

芯片上电后最先执行的汇编代码：

1. 设置中断向量表
2. 初始化堆栈指针
3. 把 `.data` 段从 Flash 复制到 RAM
4. 清零 `.bss` 段
5. 跳转到 `main()`

### Core/Src/syscalls.c

为 newlib C 库提供底层系统调用 stub，例如 `_write`、`_read`、`_exit` 等。裸机环境下这些函数没有操作系统支持，所以提供空实现或简单实现，防止链接报错。

### Core/Src/sysmem.c

实现 `_sbrk()`，为 newlib 的 `malloc` 提供堆内存管理。

---

## .vscode 配置文件说明

### tasks.json

定义 VSCode 可以执行的任务，通过 `Ctrl+Shift+B` 或 `Tasks: Run Task` 触发。

| 任务 | 作用 |
|------|------|
| `CMake: Configure` | 运行 cmake 生成 Ninja 构建文件，**必须在第一次构建或修改 CMakeLists.txt 后执行** |
| `CMake: Build` | 调用 Ninja 编译项目，自动依赖 Configure |
| `CMake: Clean` | 清理编译产物 |
| `Flash` | 用 OpenOCD 烧录 `.elf` 文件到芯片，自动依赖 Build |

**关键参数：**
- `-DCMAKE_TOOLCHAIN_FILE` — 指定交叉编译工具链，缺少此参数会用本机 gcc 导致编译失败
- `-DCMAKE_BUILD_TYPE=Debug` — 指定构建类型，影响优化等级和调试信息

### launch.json

定义调试配置，按 `F5` 触发。依赖 `Cortex-Debug` 插件。

| 配置 | 适用场景 |
|------|----------|
| `Cortex Debug (ST-Link V3)` | 使用 ST-Link 调试器，通过 OpenOCD 连接 |
| `Cortex Debug (J-Link)` | 使用 J-Link 调试器 |

`"runToEntryPoint": "main"` — 烧录后自动运行到 main 函数入口暂停，方便开始调试。

### c_cpp_properties.json

给 VSCode 的 C/C++ 插件提供头文件路径和宏定义，用于代码补全和语法检查，**不影响实际编译**。

---

## 本次遇到的报错及解决方法

### 1. 编译器用了 MinGW gcc 而不是 arm-none-eabi-gcc

**报错特征：**
```
C:\mingw64\bin\gcc.exe: error: unrecognized command line option '-mthumb'
```

**原因：** `tasks.json` 的 Configure 任务缺少 `-DCMAKE_TOOLCHAIN_FILE` 参数，CMake 找不到工具链文件，默认使用了系统 PATH 里的 MinGW gcc。

**解决：** 在 Configure 任务的 args 里添加：
```
"-DCMAKE_TOOLCHAIN_FILE=${workspaceFolder}/cmake/arm-none-eabi-gcc.cmake"
```

---

### 2. 生成器表达式 `$<CONFIG:Debug>` 未被解析

**报错特征：**
```
arm-none-eabi-gcc.exe: error: $<1:-Og: Invalid argument
```

**原因：** CMakeLists.txt 里的生成器表达式包含空格：
```cmake
$<$<CONFIG:Debug>:-Og -g3 -ggdb>
```
空格导致参数被 shell 拆分，表达式无法正确解析。

**解决：** 每个选项单独一个生成器表达式：
```cmake
$<$<CONFIG:Debug>:-Og>
$<$<CONFIG:Debug>:-g3>
$<$<CONFIG:Debug>:-ggdb>
```

---

### 3. `_exit` 重复定义

**报错特征：**
```
multiple definition of `_exit'
```

**原因：** `syscalls.c` 里已经实现了 `_exit`，但链接选项里的 `-lnosys` 也提供了 `_exit`，两者冲突。

**解决：** 从 `CMakeLists.txt` 的链接选项里删除 `-lnosys`，因为 `syscalls.c` 已经提供了完整的 stub 实现。

---

### 4. 链接脚本 `READONLY` 关键字不支持

**报错特征：**
```
non constant or forward reference address expression for section .ARM.extab
```

**原因：** 链接脚本里使用了 `READONLY` 关键字，这是 GCC 11+ 才支持的语法，项目使用的是 GCC 10.3.1。

**解决：** 删除链接脚本里所有 section 定义中的 `(READONLY)` 关键字。

---

### 5. Flash 任务路径反斜杠被转义

**报错特征：**
```
Error: couldn't open C:UsershalloDesktopstm32_projectsSTM32G474_Test/build/STM32G474_Test.elf
```

**原因：** PowerShell 在处理 `-c` 参数时，`${workspaceFolder}` 展开为 Windows 反斜杠路径，反斜杠在字符串中被当作转义符吃掉。

**解决：** 改用相对路径，并通过 `options.cwd` 指定工作目录：
```json
"-c", "program build/STM32G474_Test.elf verify reset exit",
"options": { "cwd": "${workspaceFolder}" }
```

---

## 工具链版本信息

| 工具 | 版本 |
|------|------|
| arm-none-eabi-gcc | 10.3.1 (GNU Arm Embedded Toolchain 10 2021.10) |
| OpenOCD | xPack 0.12.0 |
| CMake | 3.20+ |
| Ninja | - |
| 调试器 | ST-Link V3 |
