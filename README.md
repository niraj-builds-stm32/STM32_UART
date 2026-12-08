# STM32 UART LED Control (Interrupt Mode)

Control the onboard LED of an STM32 Nucleo F446RE board by typing commands on your keyboard. Characters arrive over UART using receive interrupts, and the command is processed in the main loop.

**Demo video:** [https://lnkd.in/p/e-HFaji4]

## Features
- Type `on` or `off` in a serial terminal and press Enter to switch the onboard LED (PA5)
- Every typed character is echoed back to the terminal
- Unknown commands are detected and reported as `Unknown command`
- Interrupt-driven receive: no polling, the CPU is free between key presses

## Hardware
- STM32 Nucleo F446RE (onboard LED on PA5)
- USB cable (ST-Link virtual COM port, no extra USB-to-serial adapter needed)

## Software
- STM32CubeIDE and STM32CubeMX
- Serial terminal (PuTTY or Tera Term)

## UART Settings
- Peripheral: USART2 (PA2 TX, PA3 RX)
- Baud rate: 115200
- Word length: 8 bits, parity: none, stop bits: 1
- USART2 global interrupt enabled in the NVIC

## How It Works
1. `HAL_UART_Receive_IT` is started for one byte at a time.
2. When a byte arrives, the receive interrupt fires and the callback runs.
3. The callback echoes the character back to the terminal and stores it in a buffer.
4. The callback re-arms the receive interrupt for the next byte.
5. When Enter is pressed, the string is terminated and the callback sets a flag.
6. The main loop sees the flag, so the heavy work stays out of the interrupt. It compares the string with `on` and `off`.
7. The LED is switched accordingly, or `Unknown command` is printed.
8. The flag and the buffer are cleared, ready for the next command.

## Usage
1. Flash the program to the board.
2. Open the serial terminal on the ST-Link COM port at 115200 baud.
3. Type `on` and press Enter: LED turns on.
4. Type `off` and press Enter: LED turns off.
5. Type anything else: `Unknown command`.

## Project Structure
- `Core/Src/main.c` - main loop and UART callback
- `Core/Inc/` - headers
- `Drivers/` - STM32 HAL drivers
- `*.ioc` - CubeMX configuration

## What I Learned
- UART reception in interrupt mode and re-arming the receive
- Keeping the ISR short and doing the processing in the main loop
- Buffering characters and detecting end of command

## Next
Combining this with my button debouncer in an STM32 reaction timer project using EXTI.

## Author
Niraj - Electrical Engineering student, learning embedded systems.
