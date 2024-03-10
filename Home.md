# Welcome to the Project-Solis2MQTT wiki!

## Components:
<table>
  <tr>
    <td>Raspberry Pi Zero 2 W</td>
    <td><img src="https://raw.githubusercontent.com/siether/Project-Solis2MQTT/main/img/zero2-hero.webp" width="200"></td>
  </tr>
  <tr>
    <td>RS485 to USB adapter</td>
    <td><img src="https://raw.githubusercontent.com/siether/Project-Solis2MQTT/main/img/rs485.webp" width="150"></td>
  </tr>
  <tr>
    <td>3D printed case (Optional)</td>
    <td><img src="https://github.com/siether/Project-Solis2MQTT/blob/main/img/case.jpg" width="150"></td>
  </tr>
</table>

## Work to do
### 1. Preparing the hardware
I've removed the USB-A and the RS485 A/B terminal from the RS485 adapter

<img src="https://github.com/siether/Project-Solis2MQTT/blob/main/img/RS485pre.webp" width="150"> ------>
<img src="https://github.com/siether/Project-Solis2MQTT/blob/main/img/sticknoshell.jpg" width="150">


Soldering:
I've made a connection to the Raspberry Pi exposed contacts (4 wires)

<img src="https://github.com/siether/Project-Solis2MQTT/blob/main/img/connections.jpg" width="200">

<table>
  <tr>
    <td>Red bigger wire</td>
    <td>Solis 5V to RPI 5V GPIO pin</td>
  </tr>
  <tr>
    <td>Blue bigger wire</td>
    <td>Solis GND to RPI 5V GPIO pin</td>
  </tr>
  <tr>
    <td>White bigger wire</td>
    <td>Solis RS485 B to RS485 board B terminal</td>
  </tr>
  <tr>
    <td>Yellow bigger wire</td>
    <td>Solis RS485 A to RS485 board A terminal</td>
  </tr>
  <tr>
    <td>Fine blue wire</td>
    <td>USB Gnd connection between RS485 adapter and RPI</td>
  </tr>
  <tr>
    <td>Fine red wire</td>
    <td>USB 5V+ connection between RS485 adapter and RPI</td>
  </tr>
  <tr>
    <td>Fine green wire</td>
    <td>USB DP connection between RS485 adapter and RPI</td>
  </tr>
  <tr>
    <td>Fine black wire</td>
    <td>USB DM connection between RS485 adapter and RPI</td>
  </tr>
</table>


