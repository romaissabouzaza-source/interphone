esp32-sip-interphone
An IoT-based interphone system using ESP32-WROOM-32 and Asterisk PBX.

## How it works

- Press button **once** → calls Zoiper user 1000

- Press button **twice** → calls Zoiper user 2000

## Hardware

| Component | Pin |

|---|---|

| Touch button | GPIO 25 |

| LM358 microphone | GPIO 34 |

## Software

- Arduino IDE (ESP32 firmware)

- Asterisk PBX 20.6 on Ubuntu

- Zoiper (softphone)

## Network

| Device | IP |

|---|---|

| Asterisk server | 192.168.43.16 |

| ESP32 | 192.168.43.215 |

## SIP Users

| User | Password | Role |

|---|---|---|

| 1000 | 123 | Zoiper user 1 |

| 2000 | 456 | Zoiper user 2 |

| 3000 | 789 | ESP32 door panel |

## Setup

### 1. Asterisk on Ubuntu

sudo apt install asterisk

sudo nano /etc/asterisk/sip.conf

sudo nano /etc/asterisk/extensions.conf

sudo asterisk -rx "sip reload"

sudo asterisk -rx "dialplan reload"

