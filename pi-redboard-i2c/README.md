# Raspberry Pi ↔ SparkFun RedBoard I2C Communication

Embedded hardware examples demonstrating **I2C bus communication** between a **Raspberry Pi 3B+** (controller) and a **SparkFun RedBoard / Arduino** (peripheral), including DC motor control over I2C.

## Architecture & Layout

```text
Pi-RedBoard-i2c/
├── basicI2C/      # Minimal Pi ↔ RedBoard I2C handshake examples
└── DCMotorI2C/    # Sending DC motor commands from Pi to RedBoard over I2C
```

## Hardware

- Raspberry Pi 3B+ (I2C enabled via `raspi-config`)
- SparkFun RedBoard (Arduino-compatible)

## License

MIT — see [LICENSE](../LICENSE).
