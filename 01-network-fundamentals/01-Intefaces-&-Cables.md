# Cables

[Video "Interfaces and Cables | Day 2"] (https://youtu.be/ieTH5lVhNaY?si=uhNbxYzCOLqjNTSV)

RJ-45 (RJ = Registered Jack)

IEEE 802.3 staandart in 1983.

IEEE = Institute of Electrical and Electronics Engineers


## UTP Ethernet VS Fiber cables:

![UTP Ethernet VS Fiber cables](./images/01.10-UTP-Ethernet-VS-Fiber-cables.png)


## Copper Ethernet Cables (медь)

![Кабели Ethernet](./images/01.1-Ethernet_cables.png)


### Ethernet Standarts (copper)

| Speed | Common Name | IEEE Standart | Informal Name | Max Lenght |
| :---: | :---: | :---: | :---: | :---: |
| 10 Mbps | Ethernet | 802.3i | 10BASE-T | 100 m |
| 100 Mbps | Fast Ethernet | 802.3u | 100BASE-T | 100 m |
| 1 Gbps | Gigabit Ethernet | 802.3ab | 1000BASE-T | 100 m |
| 10 Gbps |  10 Gig Ethernet | 802.3an | 10GBASE-T | 100 m |

10BASE-T / 100BASE-T / 1000BASE-T / 10GBASE-T
BASE = refers to baseband signaling
T = twisted pair


### UTP Cables

UTP = Unshielded Twisted Pair (Unshielded = без метал. экранирования)
Twisted Pair protects against EMI (Electromagnetic Interference)

| 10BASE-T | 2 pairs (4 wires) |
| 100BASE-T | 2 pairs (4 wires) |
| 1000BASE-T | 4 pairs (8 wires) |
| 10GBASE-T | 4 pairs (8 wires) |


### UTP Cables (10BASE-T, 100BASE-T) - 2 pairs, 4 wires

#### Straight-through cable

Connecting PC/Router to Switch

![UTP Straight-through cable 2 pairs](./images/01.2-UTP-Straight-through-cable-2pairs-Rx-Tx.png)

Full-duplex - отправка и получение пакетов обоими девайсами происходит в одно и то же время.


#### Crossover cable

Connecting Switch to Switch or Router to Router or PC to PC

![UTP Crossover cable 2 pairs](./images/01.3-UTP-Crossover-cable-2pairs-Rx-Tx.png)


Cables (10BASE-T, 100BASE-T)

| Dev | Transmit (Tx) Pins | Receive (Rx) Pins |
| Router | 1 and 2 | 3 and 6 |
| Firewall | 1 and 2 | 3 and 6 |
| PC | 1 and 2 | 3 and 6 |
| Switch | 3 and 6 | 1 and 2 |


Auto MDI-X - свойство порта, которое автоматически определяет, какие жилы использует девайс для отправки/получения данных.


### UTP Cables (1000BASE-T, 10GBASE-T) - 4 pairs, 8 wires

![UTP Crossover cable 4 pairs](./images/01.4-UTP-Crossover-cable-4pairs-Rx-Tx.png)

----



## Fiber-Optic Cables (оптика)

SFP Transceiver (Small Form-Factor Pluggable - Компактный подключаемый модуль)


### Multimode Fiber Cable

![Fiber Optic Cable](./images/01.5-Fiber-Optic-Cable-Rx-Tx.png)

![Fiber Optic Cable](./images/01.6-Fiber-Optic-Cable.png)


There are two examples of Multimode Fiber cables:

![Multimode Fiber Cable](./images/01.7-Multimode-Fiber-cable.png)



### Single-mode Fiber Cable

![Single-mode Fiber Cable](./images/01.8-Single-mode-Fiber-cable.png)



## Fiber-Optic Cable Standarts

| Informal Name | IEEE Standart | Speed | Cable Type | Max Lenght |
| :---: | :---: | :---: | :---: | :---: |
| 1000BASE-LX | 802.3z | 1 Gbps | Multimode or Single-Mode | 550 m (MM), 5 km (SM) |
| 10GBASE-SR | 802.3ae | 10 Gbps | Multimode | 400 m |
| 10GBASE-LR | 802.3ae | 10 Gbps | Single-Mode | 10 km |
| 10GBASE-ER | 802.3ae | 10 Gbps | Single-Mode | 30 km |

