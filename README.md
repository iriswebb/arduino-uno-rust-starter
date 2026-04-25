A starter template for the Arduino Uno that actually works
=========

The other two template projects I have found do not work on modern versions of rust.

This is forked from https://github.com/wuhanstudio/arduino-uno-rust-avr-hal but uses a more recent version of `avr-hal`

## Build Instructions
1. Install `avr-gcc`, `avr-libc`, `avrdude`, and `ravedude`.

2. Make sure your Arduino Uno is mounted at `/dev/ttyACM0`

3. Build the code with `cargo build`

4. Either manually flash the board with `ravedude` or automatically do it with `cargo run`.

## Extra Resources

[`avr-hal` README]: https://github.com/Rahix/avr-hal#readme
[`ravedude`]: https://crates.io/crates/ravedude

## License
Licensed under either of

 - Apache License, Version 2.0
   ([LICENSE-APACHE](LICENSE-APACHE) or <http://www.apache.org/licenses/LICENSE-2.0>)
 - MIT license
   ([LICENSE-MIT](LICENSE-MIT) or <http://opensource.org/licenses/MIT>)

at your option.

## Contribution
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in the work by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.
