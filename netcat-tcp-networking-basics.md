# TCP Communication on a LAN Using Netcat (ncat)

## Overview

Netcat is a networking utility that can create TCP connections and send/receive data between devices. It is commonly used for learning networking, testing connectivity, debugging services, and understanding socket communication.

This guide demonstrates basic TCP communication between two devices connected to the same Local Area Network (LAN) using Netcat (`nc`) / Ncat (`ncat`).

---

## Network Setup

```mermaid
flowchart LR
    A["Android Phone<br/>Server<br/>192.168.0.104"]
    B["Windows Laptop<br/>Client<br/>192.168.0.101"]

    A <-->|TCP :8080| B
```

Example:

| Device         | Role   | IP Address    |
| -------------- | ------ | ------------- |
| Android Phone  | Server | 192.168.0.104 |
| Windows Laptop | Client | 192.168.0.101 |

---

# Step 1: Verify Netcat Availability

Before starting, ensure Netcat (or Ncat) is installed on the devices you intend to use.

## Windows

Windows does not include Netcat by default.

Check if Ncat is available:

```cmd
ncat --version
```

If not installed, install **Nmap**, which includes Ncat.

After installation:

```cmd
ncat --version
```

---

## Linux

Check availability:

```bash
nc --version
```

or

```bash
ncat --version
```

Install if necessary:

```bash
sudo apt install netcat-openbsd
```

or

```bash
sudo apt install nmap
```

---

## Android (Termux)

Install:

```bash
pkg install nmap
```

Verify:

```bash
ncat --version
```

---

# Step 2: Identify Device IP Addresses

Both devices must be connected to the same network.

Example network:

```text
Android Phone (Server)
192.168.0.104

Windows Laptop (Client)
192.168.0.101
```

## Windows

```cmd
ipconfig
```

Example output:

```text
IPv4 Address . . . . . . . : 192.168.0.101
```

---

## Linux

```bash
ip addr
```

or

```bash
ifconfig
```

Example output:

```text
inet 192.168.0.101
```

---

## Android (Termux)

```bash
ifconfig
```

Example output:

```text
wlan0
inet 192.168.0.104
```

---

# Step 3: Verify Network Connectivity

Before creating TCP connections, verify that the devices can reach each other across the network.

From the client device, ping the server:

```cmd
ping 192.168.0.104
```

Expected output:

```text
Reply from 192.168.0.104
```

You can also ping in the opposite direction if desired.

If the ping fails:

* Verify both devices are connected to the same network.
* Confirm that the IP addresses are correct.
* Check firewall settings.
* Ensure the router is not using client/AP isolation.

Once connectivity is confirmed, continue with the TCP server setup.

---

# Step 4: Start a TCP Server

On the server device (Android in this example), start a listener that waits for incoming TCP connections.

## Listen for a Single Connection

```bash
ncat -l 8080
```

Meaning:

```text
-l  Listen for incoming connections
```

Behavior:

```text
Client connects
↓
Messages exchanged
↓
Connection closes
↓
Server exits
```

---

## Keep Listening for Multiple Connections

```bash
ncat -lk 8080
```

Meaning:

```text
-l  Listen
-k  Keep listening after clients disconnect
```

Behavior:

```text
Client #1 connects
↓
Disconnects
↓
Client #2 connects
↓
Disconnects
↓
Server continues running
```

Recommended for experimentation and repeated testing.

---

# Step 5: Connect from the Client Device

On the Windows laptop (client), connect to the server using its IP address and listening port.

```cmd
ncat 192.168.0.104 8080
```

Where:

```text
192.168.0.104 = Server IP
8080          = Listening Port
```

Connection:

```text
Windows Laptop
        │
        │ TCP Connection
        ▼
Android Phone
```

Once the connection is established, both devices can exchange data over the TCP session.

---

# Step 6: Exchange Messages

After the connection is established, anything typed on one device is transmitted to the other.

Client:

```text
Hello Server
```

Server receives:

```text
Hello Server
```

Server replies:

```text
Hello Client
```

Client receives:

```text
Hello Client
```

This demonstrates a basic TCP communication channel where both devices can send and receive data.

---

# Step 7: Observe an HTTP Request Using Curl

HTTP is an application-layer protocol that operates on top of TCP. We can observe a raw HTTP request using Ncat.

Start a listener on the server:

```bash
ncat -lk 8080
```

From another device:

```bash
curl http://192.168.0.104:8080
```

The server terminal displays:

```http
GET / HTTP/1.1
Host: 192.168.0.104:8080
User-Agent: curl/8.x
Accept: */*
```

### Header Breakdown

| Header       | Purpose                |
| ------------ | ---------------------- |
| `GET`        | HTTP Method            |
| `/`          | Requested Resource     |
| `Host`       | Destination Server     |
| `User-Agent` | Client Information     |
| `Accept`     | Accepted Content Types |

This demonstrates that HTTP requests are simply structured text transmitted over a TCP connection.

---

# Step 8: Send a Manual HTTP Request

To see how web browsers communicate with servers, connect directly to a web server using Ncat.

```bash
ncat google.com 80
```

After connecting, send:

```http
GET / HTTP/1.0
Host: google.com

```

Press **Enter twice** after the `Host` header to send the request.

Example response:

```http
HTTP/1.0 301 Moved Permanently
Location: http://www.google.com/
```

This demonstrates that browsers are fundamentally TCP clients that send HTTP requests and display HTTP responses.

---

# Key Concepts Demonstrated

* IP Addressing
* LAN Communication
* Network Connectivity Testing
* TCP Connections
* Client-Server Architecture
* Ports
* Sending and Receiving Data
* HTTP over TCP

---
