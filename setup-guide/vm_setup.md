# Virtual Machine Setup

Two virtual machines are required.

## Attacker Machine

Operating System: Kali Linux

Tools:

* Hydra
* Nmap

## Target Machine

Operating System: Ubuntu Server

Services:

* OpenSSH Server
* Splunk Enterprise

## Network Configuration

Both virtual machines must be able to communicate with each other.

In this lab environment two network adapters are used for each VM.

### Adapter 1 – Internet Access

Adapter Type: **NAT**

Purpose:
Provides internet connectivity so that the machines can download packages, updates, and tools such as Splunk, Hydra, or Nmap.

### Adapter 2 – Lab Communication

Adapter Type: **Internal Network**

Purpose:
Used for communication **only between the virtual machines** inside the lab environment. This keeps attack traffic isolated from the external network.

Both Kali and Ubuntu machines must use the **same internal network name** (for example `labnet`) so they can communicate.

Example internal IP addresses:

Kali Linux

```
192.168.50.5
```

Ubuntu Server

```
192.168.50.10
```

## Verify Connectivity

Run the following command from the Kali machine to verify communication with the Ubuntu server.

```
ping 192.168.50.10
```

If packets are received successfully, the internal network is configured correctly.
