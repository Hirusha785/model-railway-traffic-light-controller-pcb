# 🚦 Model Railway Traffic Light Controller PCB

A professional PCB design project for a **Model Railway Traffic Light Controller** designed using **KiCad**. The circuit is based on an **ATmega328P microcontroller** and controls three railway signal LEDs: **red, amber, and green**.

This repository includes the complete KiCad project files, schematic design, PCB layout, routed board, and 3D PCB preview.

---

## 📌 Project Overview

This project demonstrates the design of a microcontroller-based railway signal controller PCB.  
The board is designed to operate using a **5V DC power input** and uses an **ATmega328P** to control LED signal outputs.

The PCB includes:

- Power input section
- ATmega328P microcontroller circuit
- Crystal oscillator circuit
- Reset circuit
- Serial programming header
- Red, amber, and green LED outputs
- Complete PCB routing
- 3D board visualization

---

## 🧰 Tools Used

- KiCad
- KiCad Schematic Editor
- KiCad PCB Editor
- KiCad 3D Viewer

---

## ⚙️ Main Components

| Component | Description |
|---|---|
| ATmega328P-PU | Main microcontroller |
| Red LED | Red railway signal output |
| Amber LED | Amber railway signal output |
| Green LED | Green railway signal output |
| Crystal Oscillator | Clock source for the microcontroller |
| Resistors | LED current limiting and circuit support |
| Capacitors | Filtering and oscillator support |
| 1N4007 Diode | Power protection |
| Screw Terminal | 5V DC power input |
| Pin Header | Serial/programming connection |

---

## 🖼️ Project Images

### Schematic Design

<img width="1390" height="732" alt="Screenshot 2026-05-14 181206" src="https://github.com/user-attachments/assets/db75b94f-028f-4c9d-a61b-3195f4207a4b" />


**Figure 1:** Schematic design of the Model Railway Traffic Light Controller.

---

### PCB Layout and Routing

<img width="1152" height="755" alt="Screenshot 2026-05-14 181310" src="https://github.com/user-attachments/assets/0f5cdb21-0508-4eaf-ba52-029673560366" />
<img width="1167" height="759" alt="Screenshot 2026-05-14 210840" src="https://github.com/user-attachments/assets/d17a9aec-d5b1-43c7-999f-8cb72a418050" />


**Figure 2:** PCB layout showing component placement and routed tracks.

---

### 3D PCB Preview

<img width="1328" height="813" alt="Screenshot 2026-05-14 181333" src="https://github.com/user-attachments/assets/143441df-d12b-4b6a-b255-40b311ea2094" />
<img width="1206" height="680" alt="Screenshot 2026-05-14 181415" src="https://github.com/user-attachments/assets/7edf9bce-a8d9-4ca0-9276-d5ef6a5bba8f" />
<img width="1086" height="633" alt="Screenshot 2026-05-14 181454" src="https://github.com/user-attachments/assets/5bf67f00-198c-447e-bc1d-11a7e3c04afa" />
<img width="933" height="616" alt="Screenshot 2026-05-14 181521" src="https://github.com/user-attachments/assets/62a2cd27-84c7-45b6-bb37-63d32fbaed31" />


**Figure 3:** 3D visualization of the completed PCB.

---

## 🔌 How It Works

The circuit uses an **ATmega328P microcontroller** to control three LED outputs representing railway traffic signals:

- 🟢 Green
- 🟠 Amber
- 🔴 Red

The board receives power through a **5V DC screw terminal input**.  
The crystal oscillator provides the clock signal for the microcontroller, while the programming header provides access to **GND, +5V, TX, RX, and DTR** pins for serial programming and communication.

---

