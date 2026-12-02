**SOC_CAR: robotwagen op een PYNQ-Z2**

Een robotwagen (Joy-it Robot Car Kit 01) die niet door een Arduino wordt aangestuurd, maar door een **PYNQ-Z2 (Xilinx Zynq-7020)**.
De sensoren en motoren hangen aan eigen IP-blokken in de FPGA (PL), en de software op de ARM-processor (PS) stuurt alles aan.

**Wat zit erin**

Elk onderdeel werd eerst apart gebouwd en getest, daarna samengevoegd in `Final_Car`.

- `CAR/MotorControl`: Aansturing van de motoren
- `CAR/MotorcontrolSpeedsensor`: Motoren met terugkoppeling van de snelheidssensoren
- `CAR/eval_speedsensor_ip`: Eigen AXI-IP voor de snelheidssensoren (LM393) + Vitis-driver
- `CAR/HC_SR04`: Ultrasone afstandssensor
- `CAR/IMU`: Inertiële sensor (IMU)
- `CAR/eval_soc_car`: Test van de aansturing van de 4 motoren
- `CAR/ip_repo`: Eigen IP-blokken
- `CAR/Final_Car`: Volledig blokdiagram + `.xsa` van de afgewerkte wagen

In de meeste mappen staat een **PDF van het blokdiagram** en vaak een **testvideo**.

**Gebruikte tools**

- Vivado (blokdiagram, eigen IP, bitstream)
- Vitis (C-software op de Zynq-processor)
- PYNQ-Z2

**Openen**

Open het `.xpr`-bestand van een map in Vivado. De hardware-export (`.xsa`) kan je in Vitis gebruiken om de software te bouwen.
# SOC_CAR – robotwagen op een PYNQ-Z2

Een robotwagen (Joy-it Robot Car Kit 01) die niet door een Arduino wordt aangestuurd, maar door een **PYNQ-Z2 (Xilinx Zynq-7020)**.
De sensoren en motoren hangen aan eigen IP-blokken in de FPGA (PL), en de software op de ARM-processor (PS) stuurt alles aan.

## Wat zit erin

Elk onderdeel werd eerst apart gebouwd en getest, daarna samengevoegd in `Final_Car`.

| Map | Inhoud |
| --- | --- |
| `CAR/MotorControl` | Aansturing van de motoren |
| `CAR/MotorcontrolSpeedsensor` | Motoren met terugkoppeling van de snelheidssensoren |
| `CAR/eval_speedsensor_ip` | Eigen AXI-IP voor de snelheidssensoren (LM393) + Vitis-driver |
| `CAR/HC_SR04` | Ultrasone afstandssensor |
| `CAR/IMU` | Inertiële sensor (IMU) |
| `CAR/eval_soc_car` | Test van de aansturing van de 4 motoren |
| `CAR/ip_repo` | Eigen IP-blokken |
| `CAR/Final_Car` | Volledig blokdiagram + `.xsa` van de afgewerkte wagen |

In de meeste mappen staat een **PDF van het blokdiagram** en vaak een **testvideo**.

## Gebruikte tools

- Vivado (blokdiagram, eigen IP, bitstream)
- Vitis (C-software op de Zynq-processor)
- PYNQ-Z2

## Openen

Open het `.xpr`-bestand van een map in Vivado. De hardware-export (`.xsa`) kan je in Vitis gebruiken om de software te bouwen.
