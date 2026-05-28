# Basic Network Sniffer Using Python

## Introduction

This project is a simple Network Sniffer created using Python. It captures and analyzes live network packets travelling across a network. The project helps understand how network communication works and how data is transferred between devices.

## Features

* Capture live network packets
* Show source and destination IP addresses
* Detect protocols such as TCP, UDP, and ICMP
* Display port numbers and packet data
* Save captured packets for Wireshark analysis

## Tools and Technologies

* Python 3
* Scapy Library
* Socket Library
* Linux (Kali Linux / Ubuntu)

## Requirements

Install the following before running the project:

```bash
sudo apt update
sudo apt install python3-pip -y
pip3 install scapy
```

## How to Run

### Run Socket Sniffer

```bash
sudo python3 socket_sniffer.py
```

### Run Scapy Sniffer

```bash
sudo python3 scapy_sniffer.py
```

### Capture ICMP Traffic

```bash
ping google.com -c 5
```

### Save Packets

```bash
sudo python3 save_packets.py
```

## Open Capture File in Wireshark

```bash
wireshark my_capture.pcap
```

## Conclusion

This project provides basic knowledge of packet capturing and network traffic analysis. It is useful for learning network security, penetration testing, and traffic monitoring.

## Note

Use this project only on networks where you have permission. Unauthorized packet sniffing may be illegal.
