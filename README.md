# STM32F103 uC/OS-II Proteus Project

This project is a complete STM32F103 embedded system project with uC/OS-II real-time operating system, designed for simulation in Proteus.

## Project Structure

```
├── Project_Proteus.uvprojx     # Keil MDK project file
├── App/                         # Application layer
│   ├── main.c                  # Main entry point
│   ├── app_cfg.c               # Application configuration
│   ├── app_task.c              # Application tasks
│   ├── app_task.h              # Task declarations
│   └── stm32f10x_it.c          # Interrupt handlers
├── Bsp/                         # Board support package
│   ├── bsp.c                   # BSP implementation
│   └── bsp.h                   # BSP header
├── Libraries/                   # Standard libraries
│   ├── CMSIS/                  # ARM Cortex Microcontroller Software Interface Standard
│   └── STM32F10x_StdPeriph_Driver/  # STM32F1xx peripheral drivers
├── uCOS-II/                     # Real-time operating system
│   ├── Source/                 # uC/OS-II kernel source
│   └── Ports/                  # CPU-specific ports
└── Doc/                         # Documentation

## Features

- **Microcontroller**: STM32F103R6 (64KB Flash, 10KB RAM)
- **OS**: uC/OS-II real-time operating system
- **Compiler**: ARM ADS (RVCT v5.06)
- **Target**: Proteus simulation environment
- **Multiple concurrent tasks** with preemptive scheduling
- **Inter-task communication** using semaphores, mailboxes, and message queues
- **Timer-based task scheduling**

## Building the Project

1. Open `Project_Proteus.uvprojx` in Keil MDK
2. Select the target: "STM32F103_Proteus"
3. Click "Build" (F7) to compile
4. The output files will be generated in `./Objects/` directory

## Simulation in Proteus

1. Open Proteus Design Suite
2. Create a circuit with STM32F103 microcontroller
3. Load the generated `.hex` file into the MCU properties
4. Run the simulation

## Configuration

### Memory Configuration
- **IRAM (Internal RAM)**: 0x20000000 - 0x20002800 (10KB)
- **IROM (Internal ROM)**: 0x08000000 - 0x08008000 (32KB)

### uC/OS-II Configuration
- Located in `App/os_cfg.h`
- Configure maximum number of tasks, message queues, etc.

## Include Paths

- `./App`
- `./Bsp`
- `./Libraries/CMSIS/CoreSupport`
- `./Libraries/CMSIS/DeviceSupport`
- `./Libraries/CMSIS/DeviceSupport/startup`
- `./Libraries/STM32F10x_StdPeriph_Driver/inc`
- `./Libraries/STM32F10x_StdPeriph_Driver/src`
- `./uCOS-II/Ports`
- `./uCOS-II/Source`

## Compiler Defines

```
STM32F10X_LD
USE_STDPERIPH_DRIVER
```

## License

This project template is provided as-is for educational and development purposes.
