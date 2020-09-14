## Analog and Binary Signals

- Binary means "two states" ; on and off (or 1 and 0)
- A bit is a single "on/off" value
- 4 advantages of using binary
>   - Simple and easy to build.
>   - Unambiguous signals (hence noise immunity)
>   - Flawless copies can be made
>   - Anything that can be represented with some sort of pattern can be represented with patterns of bits
- if signal is changing from on to off at a certain point, how can we represent the signal state at the point ?
is it on or off ? A. we cannot represent either on or off
- how can we solve this problem ? A. clock
- The system is built so that the signal is tested only at particular times, and that changes in the signal occur between these times
- Processor chips (and the computers that contain them) are often described in terms of their clock speed
- Clock speed is measured in Hertz, where one Hertz is n of clock ticks per second
- The symbol MHz means mega Hertz, a million clock ticks per second
- The symbol GHz means giga Hertz, a billion clock ticks per second
- A 700 MHz processor checks binary values 700 million times in each second
- In between these times values are allowed to change and settle down
- The faster a processor chip is, the more times per second values can be tested
- and the more decisions per second can be made
- Anything that can be represented with patterns can be represented with patterns of bits.
- ASCII :  English characters are represented as 8-bit patterns
- Unicode : represent characters using 16 bits