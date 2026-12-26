# Two 7-Segment Countdown Timer

A two-digit counter on two 7-segment displays, driven by four push buttons. The
buttons count the digits up; a fourth button starts a countdown from the current
value, and both displays flash when the countdown reaches 00.

## Hardware

| Signal | Pin |
| --- | --- |
| Ones digit, 7-segment segments a-g | PORTA (active low) |
| Tens digit, 7-segment segments a-g | PORTC (active low) |
| Buttons | PB0-PB3, internal pull-ups (active low) |

Button use: PB0/PB1 increment the tens and ones digits, PB2 does both, PB3 starts
the countdown.

## Structure

- `Main.c` — everything: digit encodings, `TimerUp()` reads the buttons and
  displays the digits, `CountDown()` counts down to 00, `flash()` blinks both
  displays at zero.
- `STD_Types.h` — fixed-width typedefs (`u8`, `u16`, ...).
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `Test.mp4` — demo video.

## Build and run

Target is an AVR ATmega32 running at 8 MHz (the code uses `_delay_ms`, so the
clock has to match).

With Microchip Studio 7 or AVR Eclipse, open the folder as an existing project
and build. With a plain toolchain:

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -o main.elf Main.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
