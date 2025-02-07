My expectation:

- I can use `defmt` `{debug|info|warn|...}` macros
- ..and have the output visible, using `espflash` CLI (3.3.0)

Current success:

None.

I've crafted the [source](https://github.com/lure23/vl53l5-c2rust.fork) and it *should* work. But all I get is is a `�~` blop on the log. Expecting `INFO` something...

```
$ cargo run --release --features=defmt,esp-hal-next --example basic
[...]
warning: unreachable statement
  --> examples/basic.rs:40:5
   |
38 |     panic!("abc");
   |     ------------- any code following this expression is unreachable
39 |
40 |     let peripherals = esp_hal::init(esp_hal::Config::default());
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ unreachable statement
   |
   = note: `#[warn(unreachable_code)]` on by default

warning: `vl53l5` (example "basic") generated 1 warning
    Finished `release` profile [optimized + debuginfo] target(s) in 43.81s
     Running `espflash flash --monitor /home/ubuntu/target/riscv32imc-unknown-none-elf/release/examples/basic`
basic                                                                                                                                                       100% 5178KB   3.0MB/s   00:01    
[2025-02-07T20:25:16Z INFO ] Serial port: '/dev/ttyUSB0'
[2025-02-07T20:25:16Z INFO ] Connecting...
[2025-02-07T20:25:16Z INFO ] Using flash stub
Chip type:         esp32c3 (revision v0.4)
Crystal frequency: 40 MHz
Flash size:        4MB
Features:          WiFi, BLE
MAC address:       54:32:04:44:74:c0
App/part. size:    78,848/4,128,768 bytes, 1.91%
[2025-02-07T20:25:18Z INFO ] Segment at address '0x0' has not changed, skipping write
[2025-02-07T20:25:18Z INFO ] Segment at address '0x8000' has not changed, skipping write
[2025-02-07T20:25:18Z INFO ] Segment at address '0x10000' has not changed, skipping write
[2025-02-07T20:25:18Z INFO ] Flashing has completed!
Commands:
    CTRL+R    Reset chip
    CTRL+C    Exit

ESP-ROM:esp32c3-api1-20210207
Build:Feb  7 2021
rst:0x1 (POWERON),boot:0xc (SPI_FAST_FLASH_BOOT)
SPIWP:0xee
mode:DIO, clock div:2
load:0x3fcd5820,len:0x1714
load:0x403cc710,len:0x968
load:0x403ce710,len:0x2f9c
entry 0x403cc710
I (32) boot: ESP-IDF v5.1.2-342-gbcf1645e44 2nd stage bootloader
I (32) boot: compile time Dec 12 2023 10:50:58
I (32) boot: chip revision: v0.4
I (36) boot.esp32c3: SPI Speed      : 40MHz
I (41) boot.esp32c3: SPI Mode       : DIO
I (46) boot.esp32c3: SPI Flash Size : 4MB
I (50) boot: Enabling RNG early entropy source...
I (56) boot: Partition Table:
I (59) boot: ## Label            Usage          Type ST Offset   Length
I (67) boot:  0 nvs              WiFi data        01 02 00009000 00006000
I (74) boot:  1 phy_init         RF data          01 01 0000f000 00001000
I (81) boot:  2 factory          factory app      00 00 00010000 003f0000
I (89) boot: End of partition table
I (93) esp_image: segment 0: paddr=00010020 vaddr=3c010020 size=00ca0h (  3232) map
I (102) esp_image: segment 1: paddr=00010cc8 vaddr=3fc80b18 size=00268h (   616) load
I (110) esp_image: segment 2: paddr=00010f38 vaddr=40380000 size=00b18h (  2840) load
I (119) esp_image: segment 3: paddr=00011a58 vaddr=00000000 size=0e5c0h ( 58816) 
I (140) esp_image: segment 4: paddr=00020020 vaddr=42000020 size=033b4h ( 13236) map
I (143) boot: Loaded app from partition at offset 0x10000
I (143) boot: Disabling RNG early entropy source...
�~

====================== PANIC ======================
panicked at /home/ubuntu/.cargo/registry/src/index.crates.io-6f17d22bba15001f/defmt-0.3.10/src/lib.rs:380:5:
explicit panic

Backtrace:

0x42002388
0x42002388 - defmt::default_panic::panic_cold_explicit
    at /rustc/e71f9a9a98b0faf423844bf0ba7438f29dc27d58/library/core/src/panic.rs:88
0x4200234a
0x4200234a - __defmt_default_panic
    at /home/ubuntu/.cargo/registry/src/index.crates.io-6f17d22bba15001f/defmt-0.3.10/src/lib.rs:380
0x42000166
0x42000166 - defmt::export::panic
    at /home/ubuntu/.cargo/registry/src/index.crates.io-6f17d22bba15001f/defmt-0.3.10/src/export/mod.rs:133
0x42000208
0x42000208 - hal_main
    at /home/ubuntu/.cargo/git/checkouts/esp-hal-42ec44e8c6943228/392d5cc/esp-hal/src/lib.rs:422
0x42000132
0x42000132 - _start_rust
    at /home/ubuntu/.cargo/git/checkouts/esp-hal-42ec44e8c6943228/392d5cc/esp-riscv-rt/src/lib.rs:70
```

How to have it properly decoded?

