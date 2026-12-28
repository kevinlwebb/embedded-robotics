# Raspberry Pi DC Motor Control (`Pi-Test-DCMotor`)

Controlling a DC motor from a **Raspberry Pi 3B+** through an **H-Bridge driver** (L293D / L298N), implemented in both **C** and **Python**.

## Hardware

- Raspberry Pi 3B+
- [L293D / L298N H-Bridge Motor Driver](https://www.adafruit.com/product/807)
- [DC Toy / Hobby Motor](https://www.adafruit.com/product/3777)

## Architecture & Layout

```text
Pi-Test-DCMotor/
├── motor.py    # Python GPIO motor control script
├── motor.c     # C implementation for GPIO motor control
└── motor       # Compiled C binary (ARM / Raspberry Pi)
```

## References

- [Adafruit Raspberry Pi Lesson 9: Controlling a DC Motor](https://learn.adafruit.com/adafruit-raspberry-pi-lesson-9-controlling-a-dc-motor/lm293d)
- [Raspberry Pi L298N Dual H-Bridge Guide](https://www.instructables.com/id/Raspberry-PI-L298N-Dual-H-Bridge-DC-Motor/)

## License

MIT — see [LICENSE](../LICENSE).
