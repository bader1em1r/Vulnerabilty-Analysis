# Question 1: Analyse packet1.pcap and Find the Flag

## 1. Objective

The objective of this task is to analyse the provided `packet1.pcap` network capture file using Wireshark, identify suspicious ICMP traffic, and retrieve the hidden flag from the packet payload.

## 2. Tools Used

- **Kali Linux** – Operating system used for the analysis.
- **Wireshark 4.6.6** – Network protocol analyser used to inspect captured packets.
- **Linux Terminal** – Used to decode the hexadecimal and Base64-encoded payload.

## 3. Methodology

### Step 1: Open the Packet Capture

Opened `packet1.pcap` in Wireshark to inspect the captured network traffic.

### Step 2: Filter ICMP Traffic

Applied the following display filter to isolate ICMP packets:

```text
icmp
```

This helped identify ICMP Echo Request and Echo Reply packets.

### Step 3: Identify the Suspicious Packet

After examining the packet list, Frame 37 was identified as suspicious because its characteristics differed from the regular ICMP traffic.

| Attribute | Value |
|---|---|
| Frame Number | 37 |
| Source IP | 172.24.20.31 |
| Destination IP | 171.64.20.62 |
| Protocol | ICMP |
| Packet Length | 70 bytes |
| ICMP Type | Echo Reply |
| Identifier | 0x0001 |
| Sequence Number | 0 |

Unlike the regular ICMP packets, Frame 37 had a different packet length, identifier and sequence number.

### Step 4: Extract the Hidden Payload

Expanded the following sections in Wireshark:

1. Internet Protocol Version 4
2. Internet Control Message Protocol
3. Data

The ICMP Data field contained the following 28-byte hexadecimal payload:

```text
55315644564559794d44497a6532467058326c7a58324e7662327839
```

### Step 5: Decode the Payload

The payload was encoded using two layers:

**First Layer – Hexadecimal Decoding**

Converted the hexadecimal data into ASCII characters using `xxd`.

**Second Layer – Base64 Decoding**

The resulting ASCII text was further decoded using Base64.

Executed the following command in the Kali Linux terminal:

```bash
echo -n '55315644564559794d44497a6532467058326c7a58324e7662327839' | xxd -r -p | base64 -d
```

The decoded output revealed the hidden flag.

## 4. Findings

The investigation revealed that Frame 37 contained hidden information inside its ICMP payload.

The payload was encoded using hexadecimal and Base64 encoding. After decoding both layers, the flag was successfully recovered.

**Flag:**

```text
SUCTF2023{ai_is_cool}
```

## 5. Screenshots / Evidence

| Screenshot | Description |
|---|---|
| `01_Q1_Suspicious_ICMP_Packet.png` | Shows the suspicious ICMP packet (Frame 37) in Wireshark. |
| `02_Q1_ICMP_Payload.png` | Shows the expanded ICMP Data field containing the hexadecimal payload. |
| `03_Q1_Flag_Decoded.png` | Shows the terminal command and successfully decoded flag. |

## 6. Conclusion

This task demonstrated how Wireshark can be used to analyse network traffic and identify suspicious ICMP packets.

By examining packet characteristics and extracting the ICMP payload, hidden information was discovered. The hexadecimal data was converted into ASCII and subsequently decoded using Base64, successfully revealing the flag.

This exercise highlights the importance of inspecting packet payloads during network traffic analysis, as ICMP traffic may contain information beyond ordinary ping communication.
