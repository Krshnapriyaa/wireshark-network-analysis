# Network Traffic Capture and Analysis

## 📌 Objective
To capture live network traffic using Wireshark, analyze different protocols, and understand how data flows through a network.  
Additionally, to verify connectivity to external servers using the `ping` command.

---

## 🖥️ Ping Test (Connectivity Check)
A ping test was performed to `google.com` using the Windows command prompt.

**Results:**
- Target: `google.com` → Resolved to IPv6 address `2404:6800:4007:800::200e`
- Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
- Round-trip times:
  - Minimum = 58ms
  - Maximum = 241ms
  - Average = 137ms

**Observation:**
- The system successfully communicated with Google servers via **ICMP (Internet Control Message Protocol)**.
- No packet loss was observed, indicating stable connectivity.
- The average latency of ~137ms suggests a healthy internet connection with some fluctuations.

---

## 📂 Captured Packet Files

The following `.pcapng` files were generated using Wireshark:

1. **tcp.pcapng** → Contains TCP handshake and transport-level communication.
2. **dns.pcapng** → Contains DNS query/response packets (domain name resolution).
3. **http.pcapng** → Contains HTTP request/response traffic.
4. **network_capture.pcapng** → Full capture including multiple protocols.

---

## 📡 Protocols Identified

### 1. **ICMP**
- Captured during the `ping google.com` test.
- Used for network diagnostics and connectivity checks.

### 2. **DNS**
- Queries and responses for domain name lookups.
- Example: Resolving `google.com` to IPv6 address `2404:6800:4007:800::200e`.

### 3. **TCP**
- Transport protocol establishing reliable communication.
- Includes 3-way handshake (SYN, SYN-ACK, ACK).

### 4. **HTTP**
- Application-layer traffic.
- Example: GET requests to websites with responses showing server communication.

### 5. **TLS/HTTPS (Observed in network_capture.pcapng)**
- Encrypted communication when accessing secure websites.

---

## 🔍 Key Findings
- The **ping test** confirmed successful ICMP communication with no packet loss.  
- **DNS resolution** worked properly, mapping domain names to IP addresses.  
- **TCP and HTTP traffic** showed typical client-server communication.  
- **TLS traffic** demonstrated secure encrypted browsing sessions.  

---

## ✅ Outcome
This activity provided hands-on practice with:
- Capturing live network packets using Wireshark.  
- Filtering and analyzing different protocols.  
- Understanding how ICMP, DNS, TCP, HTTP, and TLS work together in real network communication.

---

## 📑 Deliverables
- Packet capture files (`.pcapng`):  
  - `tcp.pcapng`  
  - `dns.pcapng`  
  - `http.pcapng`  
  - `network_capture.pcapng`  
- This README file documenting analysis and findings.

