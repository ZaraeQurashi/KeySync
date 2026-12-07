# KeySync — Custom MIDI Controller

KeySync is a custom MIDI controller inspired by UNDERTALE, featuring seven heart-shaped capacitive touch keys, two mechanical pushbuttons, and a rotary encoder.

This project combines custom PCB design, programming, and game inspired aesthetics to create a unique musical device with a unique and functional design.

<img width="396" height="418" alt="image" src="https://github.com/user-attachments/assets/349983c1-e04f-49aa-9521-d57348450333" />


---

## Table of Contents

- [Project Overview](#project-overview)
- [Hardware](#hardware)
- [PCB Design](#pcb-design)
- [Controls and Key Mapping](#controls-and-key-mapping)
- [Firmware](#firmware)
  
---


## Project Overview

When I started, I wanted to make a MIDI controller with a different layout from a regular keyboard. KeySync uses seven touch keys for musical notes, two pushbuttons for percussion, and a rotary encoder for system volume.

The project involved designing the circuit in KiCad, arranging components on a custom PCB, creating heart-shaped copper electrodes for the touch keys, routing the board, developing the firmware, and documenting the parts required to build it.

### Project Details

| Category | Details |
|---|---|
| Project name | KeySync |
| Project type | Custom MIDI controller |
| Microcontroller | Seeed Studio XIAO ESP32-S3 |
| PCB design software | KiCad |
| Firmware language | Python |
| Firmware environment | CircuitPython |
| Keyboard framework | KMK |
| Main inputs | 7 capacitive touch pads |
| Additional inputs | 2 mechanical pushbuttons |
| Encoder | 1 rotary encoder |
| Design inspiration | UNDERTALE |


## Hardware

KeySync uses a Seeed Studio XIAO ESP32-S3 as its main microcontroller. The board handles all the inputs and runs the firmware.

The hardware consists of three main input groups.

### 1. Capacitive Touch Keys

The seven heart-shaped pads are the main inputs. Each one corresponds to a note in the C-major scale.

They detect changes in capacitance when touched, rather than relying on physical switches.

<img width="470" height="284" alt="image" src="https://github.com/user-attachments/assets/d752bc4e-3b55-4c2d-ad83-705d44679a83" />


### 2. Mechanical Pushbuttons

I added two low-profile mechanical pushbuttons for extra inputs. Each is assigned a different drum note and uses a GPIO pin with an internal pull-up resistor.

<img width="350" height="200" alt="image" src="https://github.com/user-attachments/assets/a316d7fd-2385-4af0-abef-f1ad75c18c48" />


### 3. Rotary Encoder

The rotary encoder can be turned in either direction to adjust the computer's system volume.

<img width="150" height="170" alt="image" src="https://github.com/user-attachments/assets/5af9144e-3306-41da-b398-14af75fc230e" />

---

## PCB Design

I designed the PCB in KiCad, starting with the schematic before moving on to component placement and routing.

### Schematic and Component Placement

After connecting the components in the schematic, I moved everything into the PCB editor and arranged them to fit the board.

I ran into a few footprint sizing issues and had to fix some pad numbers and connections before moving on.


<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/233f5fed-5439-491b-89de-4259ab9ecb95" />


### Routing

I routed the board using both copper layers to fit all the connections.

  F.Cu — Front copper: Capacitive touch key connections.

  B.Cu — Back copper: Mechanical switch connections.



## Controls and Key Mapping

The touch keys are mapped to a C-major scale, while the pushbuttons trigger percussion notes.

### Capacitive Touch Keys

| Touch key | MIDI note number | Intended note |
|---|---:|---|
| Heart 1 | 60 | C4 |
| Heart 2 | 62 | D4 |
| Heart 3 | 64 | E4 |
| Heart 4 | 65 | F4 |
| Heart 5 | 67 | G4 |
| Heart 6 | 69 | A4 |
| Heart 7 | 71 | B4 |


### Mechanical Pushbuttons

| Button | MIDI note number | Intended use |
|---|---:|---|
| Button 1 | 36 | Drum/percussion trigger |
| Button 2 | 38 | Drum/percussion trigger |

### Rotary Encoder

| Control | Function |
|---|---|
| Rotary encoder | Increase or decrease computer system volume |
| Communication method | Media-key commands in the current firmware design |

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/20ee327a-0d12-4e51-a01d-7f2ac76a2792" />



---

## Firmware

I used Python, CircuitPython, and KMK to handle the controller's inputs and assign them their respective functions.

### Firmware Structure

The code is split into four main parts:

- Touch sensing: Detects when the seven touch pads are pressed or released.

- Button scanning: Reads the two mechanical pushbuttons.

- Key mapping: Assigns each input its corresponding MIDI note.

- Encoder controls: Handles volume adjustments.


### GPIO Pin Mapping

The following GPIO assignments are from the current firmware configuration.

| Control | GPIO pin |
|---|---|
| Capacitive touch key 1 | GPIO3 |
| Capacitive touch key 2 | GPIO4 |
| Capacitive touch key 3 | GPIO5 |
| Capacitive touch key 4 | GPIO6 |
| Capacitive touch key 5 | GPIO7 |
| Capacitive touch key 6 | GPIO8 |
| Capacitive touch key 7 | GPIO9 |
| Mechanical pushbutton 1 | GPIO43 |
| Mechanical pushbutton 2 | GPIO44 |
| Rotary encoder signal A | GPIO1 |
| Rotary encoder signal B | GPIO2 |

### MIDI Behaviour

Each touch key sends a MIDI Note On event when pressed and a matching Note Off event when released. The two mechanical buttons are assigned to notes 36 and 38 for percussion.

---

## Challenges and Lessons Learned

One challenge was fitting all the components and custom heart-shaped electrodes onto the PCB. I had to resize an oversized footprint, fix pad numbers, and adjust some connections before routing.

This gave me more experience with KiCad and taught me to double-check footprints and connections before starting the PCB layout.


<img width="254" height="243" alt="image" src="https://github.com/user-attachments/assets/3cbb13bb-78e8-4827-9e64-04769b5e8284" />


## Final Summary

KeySync brought together my interests in electronics, programming and gaming into one custom MIDI controllre. From designing the PCB in KiCad to developing the CircuitPython/KMK firmware and documenting everything on GitHub, I was gained hands-on experience with both hardware and software. 

<img width="492" height="361" alt="image" src="https://github.com/user-attachments/assets/fbe6e974-0b6a-4398-bcfb-69ec2154f24f" />
