# wk2-bridge

ESPHome firmware bridging a 2015 Jeep Grand Cherokee (WK2) CAN bus to Home Assistant.

Hardware: **M5Stack PowerHub** (C148/K148) — ESP32-S3-WROOM-1U-N16R8 + STM32G031
power coprocessor, 2S NP-F battery, DC 9–20V in, CAN on an XT30 port.

**Status: baseline bring-up.** The board is on the bench, not in the vehicle.

## Layout

| Path | |
|---|---|
| `devices/wk2-bridge.yaml` | Baseline config: Wi-Fi, OTA, power telemetry, CAN stack in listen-only |
| `devices/secrets.yaml` | Local only, git-ignored. Copy from `secrets.yaml.example` |

## Flashing

First flash over USB (bottom USB-C port, which is the input/programming port):

```bash
esphome run devices/wk2-bridge.yaml
```

Afterwards updates go over the network (OTA). Validate without flashing:

```bash
esphome config devices/wk2-bridge.yaml
```

## Design notes that shape this config

- **Listen-only, always.** `mode: LISTENONLY` puts the ESP32's CAN controller in a
  state where it cannot transmit and does not ACK. Nothing this firmware does can
  put a frame on the Jeep's bus.
- **Power telemetry comes from the STM32.** Every INA226, the charger and the RTC
  sit on the coprocessor's private I²C bus, so readings come through M5Stack's
  `powerhub` external component over G45/G48 — not from ESPHome I²C sensors.
- **No power output controls.** The `rs485_can_direction` switch and the output
  voltage/current-limit numbers are deliberately left out of the config: they push
  power out of the CAN port, which must never happen while it is wired to a vehicle.
- **External antenna required.** The WROOM-1U module has no PCB antenna.

## Bench checklist

1. Flash over USB, confirm it joins Wi-Fi and appears in Home Assistant.
2. Check **Battery voltage / level** and **Charge status** report sensibly with the
   NP-F550 fitted (the *Measurement power* switch must be on).
3. Confirm OTA works — flash a trivial change over the network.
4. **CAN frames received** stays at 0 until the bus is wired. That's expected.
5. Later, on the vehicle: watch **CAN frame rate**. If it stays 0, try turning on
   *RS485/CAN interface power* to see whether the transceiver needs that channel.

## Related

- [`chrisuthe/wk2-climate`](https://github.com/chrisuthe/wk2-climate) — climate UI
  for the same Jeep's head unit.
