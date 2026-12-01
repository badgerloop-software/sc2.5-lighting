# SC2.5 Lighting

Arduino firmware for STM32F042 lighting boards. It reads CAN messages and controls seven LED outputs on PA0-PA6.

## Build

The project uses PlatformIO with the `stm32f042k6t6` environment, the Arduino framework, and the local `STM32_CAN` library.

```sh
pio run -e stm32f042k6t6
```

To upload using the upload method configured for your board:

```sh
pio run -e stm32f042k6t6 -t upload
```

Select the board mapping by changing `BOARD` in [`include/lightingCAN.h`](include/lightingCAN.h):

| Value | Mapping |
|-------|---------|
| `FRONT_BOARD` (`1`) | Front lighting |
| `BACK_BOARD` (`2`) | Rear lighting |

`BOARD` currently defaults to `BACK_BOARD`. The code defines no mappings for other values.

## CAN and outputs

The CAN controller runs at 250 kbps. Each received message uses byte 0 as a bit field to set the corresponding output; `0` turns it off and `1` turns it on.

| Output | Pin | Front mapping (`BOARD=1`) | Rear mapping (`BOARD=2`) |
|--------|-----|---------------------------|--------------------------|
| LED 0 | PA0 | `0x300`, bit 1 | `0x300`, bit 1 |
| LED 1 | PA1 | `0x300`, bit 1 | `0x207`, bit 0 |
| LED 2 | PA2 | `0x300`, bit 0 | `0x207`, bit 5 |
| LED 3 | PA3 | `0x207`, bit 5 | Always on |
| LED 4 | PA4 | `0x300`, bit 0 | `0x207`, bit 5 |
| LED 5 | PA5 | `0x300`, bit 2 | `0x207`, bit 0 |
| LED 6 | PA6 | `0x300`, bit 2 | `0x300`, bit 2 |

On the rear mapping, PA3 is set high during setup and its CAN input is ignored. The firmware currently does not enable local blinking: the LED states are initialized with blinking disabled, and the received CAN bits directly set the outputs.

The main loop processes queued CAN messages for up to 50 ms, then refreshes output states. `LightingCAN::send()` can send a one-byte `0x01` payload on `0x799` for the front mapping or `0x798` for the rear mapping, but the main loop does not call it.
