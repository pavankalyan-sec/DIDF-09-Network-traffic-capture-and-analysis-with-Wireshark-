# Network-traffic-capture-and-analysis-with-Wireshark

# Name: Pavan Kalyan P
# Reg No: 212225240104
## AIM:
To capture and analyze network traffic using Wireshark in order to observe protocols, packets, and potential anomalies.
## Requirements:
- **Hardware:**
    - Computer with internet access
    - Network adapter (Ethernet/Wi-Fi)
- **Software:**
    - Wireshark (latest stable version)
    - Sample PCAP files (optional for offline analysis)
## Architecture:
```mermaid
flowchart TD
    A[Network Interface Card] --> B[Wireshark Packet Capture Engine]
    B --> C[Packet Decoder & Protocol Analyzer]
    C --> D[Packet Display & Filtering Interface]
    D --> E[Investigator Analyzes Network Data]
    E --> F[Findings: IPs, Ports, Protocols, Anomalies]
```
## DESIGN STEPS:
### Step 1:
Install Wireshark on the system.

### Step 2:
Launch Wireshark and select the network interface (Ethernet/Wi-Fi).

### Step 3:
Start the capture, apply filters (like http, tcp, ip.addr == x.x.x.x) to analyze specific traffic, and stop the capture after observing relevant data.
### Step 4:
**Analyze traffic to identify:**
  - Source & Destination IP addresses
  - Protocols (HTTP, DNS, TCP, UDP, etc.)
  - Suspicious activities (e.g., unusual ports, repeated requests).
## PROGRAM:
# 1. Wireshark Packet Capture and Filter Usage

<img width="1050" height="556" alt="image" src="https://github.com/user-attachments/assets/717275fd-5da9-4a55-a483-b6c6ed86be26" />

# 2. Start Capturing Packets

<img width="1041" height="400" alt="image" src="https://github.com/user-attachments/assets/fea6b7b3-897d-4783-b58a-d826e2cda545" />




# 3. Apply Filters to Focus on Specific Traffic




# 4. Analyze Packet Details

<img width="1007" height="415" alt="image" src="https://github.com/user-attachments/assets/bc803cba-cde0-408e-8e8a-68392f6975a6" />


# 5.Analyse ip==10.82.65.160

<img width="1047" height="372" alt="image" src="https://github.com/user-attachments/assets/6d3f5924-99f5-43d3-91ca-2543428becb5" />


# 6.Analyse frames

<img width="1042" height="382" alt="image" src="https://github.com/user-attachments/assets/c3e2e9a1-c41c-49af-960e-6f82cb69fcd9" />


# 7.Analyse tcp ports

<img width="1050" height="555" alt="image" src="https://github.com/user-attachments/assets/e4d7d135-ae53-4d49-a374-3be4743a2bac" />



# 8. Export or Save the Capture

<img width="1036" height="422" alt="image" src="https://github.com/user-attachments/assets/727f1e7b-49a3-4df9-8dea-d2220f411a7d" />



## OUTPUT:
Captured Packets with Protocol Analysis and Detailed Packet Info

## RESULT:
Network traffic was successfully captured and analyzed using Wireshark.
