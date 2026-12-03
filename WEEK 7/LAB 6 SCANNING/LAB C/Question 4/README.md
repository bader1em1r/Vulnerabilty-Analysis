# QUESTION 4: IDENTIFY THE OS (OS FINGERPRINTING) - TTL

## Image 1

**Observed TTL: 64**

**Answer: Linux / Unix-based Operating System**

The TTL value of 64 is commonly associated with Linux and Unix-based operating systems. Therefore, the operating system is most likely Linux.

## Image 2

**Observed TTL: 255**

**Answer: Network Device (e.g., Cisco Router) / Some Unix-based Systems**

The TTL value of 255 is commonly associated with network devices such as Cisco routers and some Unix-based systems.

Therefore, the device may be a network device or a Unix-based operating system.

## Image 3

**Observed TTL: 128**

**Answer: Windows Operating System**

The TTL value of 128 is commonly associated with Microsoft Windows operating systems. Therefore, the operating system is most likely Windows.

## TTL Reference Table

| Initial TTL Value | Possible Operating System |
|---|---|
| 64 | Linux / Unix |
| 128 | Windows |
| 255 | Network Devices / Some Unix-based Systems |

## Conclusion

TTL (Time To Live) is a field in an IP packet that determines how many network hops a packet can pass through before being discarded.

TTL values can help identify the possible operating system of a target device through OS fingerprinting.

However, TTL values are not always conclusive because they can be modified, and different operating systems or network devices may use similar initial TTL values.
