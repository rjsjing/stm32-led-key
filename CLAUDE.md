# CLAUDE.md — STM32F103C8T6 LED按键控制

## 技术栈

- **MCU**: STM32F103C8T6（Cortex-M3, 64KB Flash, 20KB SRAM, 72MHz）
- **库**: ST 标准外设库 v3.5.0
- **构建工具**: Keil MDK uVision5 + EIDE (VSCode 插件 `cl.eide`)
- **调试器**: ST-Link (SWD)

## 目录结构

```
├── Start/           CMSIS 启动 + system_stm32f10x
├── Library/         ST 标准外设库 v3.5.0
├── System/          Delay.c/h — SysTick 延时
├── Hardware/        自定义硬件驱动
│   ├── LED.c/h      ← LED1 (PA1), LED2 (PA2) 驱动
│   └── KEY.c/h      ← 按键 (PB1, PB11) 驱动
├── User/            main.c, stm32f10x_conf.h, stm32f10x_it.c/h
├── build/           EIDE 构建输出
├── Objects/         Keil 编译产物
└── Listings/        编译清单 (.map)
```

## 硬件引脚映射

| 引脚 | 功能 | 连接目标 |
|------|------|----------|
| PA1 | GPIO Out PP | LED1 (低电平点亮) |
| PA2 | GPIO Out PP | LED2 (低电平点亮) |
| PB1 | GPIO In IPU | 按键1 (按下低电平) |
| PB11 | GPIO In IPU | 按键2 (按下低电平) |

## 驱动模块

### LED (Hardware/LED.c/h)
- `LED_Init()` — 初始化 PA1/PA2 推挽输出，默认高电平(灭)
- `LED1_ON/OFF/Turn()` — LED1 控制
- `LED2_ON/OFF/Turn()` — LED2 控制

### KEY (Hardware/KEY.c/h)
- `Key_Init()` — 初始化 PB1/PB11 上拉输入
- `Key_GetNum()` — 返回按键号 (1/2)，含消抖+松手检测

## 功能说明

按键1 (PB1) 切换 LED1 (PA1) 状态，按键2 (PB11) 切换 LED2 (PA2) 状态。按下后松手才触发一次翻转。

## 编码规范

- 函数命名: `模块名_操作()`，如 `LED_Init()`, `Key_GetNum()`
- GPIO 引脚用 `#define` 宏或标准库定义
- 编码: UTF-8，注释用中文

## Git 规范

```
main              ← 稳定分支
提交: feat:/fix:/docs: 格式
```

## 构建命令

```
Keil:  打开 Project.uvprojx → F7 编译 → F8 烧录
EIDE:  Ctrl+Shift+P → "EIDE: Build"
清理:  keilkill.bat
```

## 注意事项

- `USE_STDPERIPH_DRIVER` 和 `STM32F10X_MD` 编译选项必须定义
- 启动文件 `startup_stm32f10x_md.s`
