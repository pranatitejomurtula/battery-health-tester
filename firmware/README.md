# Firmware

Split into two layers so the logic runs without the board:

- `core/` — portable C: test routines, safety cutoffs, health calculations. No HAL calls.
- `hal/` — STM32-specific code: ADC reads, DAC/PWM output, UART/USB.
- `tests/` — PC build of `core/` against a simulated cell, run with `make test`.

The STM32CubeIDE project will live in `stm32/` once the chip is chosen.
