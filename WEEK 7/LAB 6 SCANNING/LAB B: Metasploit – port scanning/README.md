# Lab B – Metasploit Port Scanning

## 1. Introduction
This lab demonstrates how to perform TCP SYN port scanning using the Metasploit Framework. The purpose is to identify open ports on a target machine and compare the results with Nmap scanning from Lab A.

## 2. Lab Environment
- **Operating System:** Kali Linux
- **Tool:** Metasploit Framework
- **Module:** `auxiliary/scanner/portscan/syn`
- **Target IP:** `127.0.0.1`
- **Target Port:** `8000`
- **Threads:** `20`

## 3. Methodology

### Step 1: Launch Metasploit
Launch the Metasploit Framework using:

```bash
sudo msfconsole
```

### Step 2: Search for Port Scanning Modules
Search for available port scanning modules:

```text
search portscan
```

### Step 3: Select the SYN Port Scanner
Select the TCP SYN port scanning module:

```text
use auxiliary/scanner/portscan/syn
```

Display the available module options:

```text
show options
```

### Step 4: Configure the Scanner
Configure the target IP address, port and number of threads:

```text
set RHOSTS 127.0.0.1
set PORTS 8000
set THREADS 20
```

Verify the configuration using:

```text
show options
```

### Step 5: Execute the Scan
Start the SYN port scan:

```text
run
```

The module completed its execution and displayed:

```text
[*] Scanned 1 of 1 hosts (100% complete)
[*] Auxiliary module execution completed
```

## 4. Findings and Evidence

The Metasploit SYN scanner successfully completed scanning the target host.

Additional verification was performed using `tcpdump` and `curl`.

- The Python HTTP server was listening on port 8000.
- A successful HTTP response was received from `127.0.0.1:8000`.
- Packet capture showed TCP SYN packets and successful TCP handshakes from separate HTTP connection tests.

### Screenshots

| Screenshot | Description |
|---|---|
| `01_Metasploit_Launch.png` | Metasploit Framework launch screen |
| `02_Portscan_Module_Search.png` | Search results for available port scanning modules |
| `03_SYN_Module_Selection.png` | Selected SYN scanner module and initial options |
| `04_SYN_Module_Configuration.png` | Configured target IP, port and threads |
| `05_SYN_Port_Scan_Result.png` | Completed Metasploit SYN scan output |

## 5. Analysis and Discussion

The Metasploit SYN scanner was used to scan port 8000 on the local machine. The Python HTTP server created in Lab A was used as the scanning target.

Although the module completed scanning, it did not report the port as open. Independent testing with Nmap and curl confirmed that the HTTP service was accessible on port 8000.

This demonstrates that completing a scan does not necessarily mean that the scanner successfully identified an open port. Differences in packet capture and raw packet handling on the loopback interface may affect SYN scanning results.

## 6. Conclusion

This lab provided practical experience using the Metasploit Framework to perform TCP SYN port scanning. The exercise covered searching for modules, selecting the appropriate scanner, configuring scan options and executing the scan.

The results also demonstrated the importance of comparing scanning tools and verifying findings with additional network diagnostic tools.
