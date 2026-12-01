
# VPN vs. SSH Tunneling — Lab Artifacts

Supporting artifacts for the report "VPN vs. SSH Tunneling: A Comparative Security and Performance Analysis."

UCF CAP5150 Final Project — Fall 2026.

Configuration files are provided for reproducibility. Private keys and login credentials are not intended for distribution.

## Environment

- Client: Windows 11 Home (native host)
- Gateway/server: Ubuntu 26.04 LTS under WSL2, IP 172.27.141.49
- Host machine: ASUS Zen AIO (M5401WUA)
- Processor: AMD Ryzen 5 5500U (6 cores / 12 threads, 2.1 GHz base)
- Memory: 16 GB RAM (15.4 GB usable)
- OpenSSH: 10.2p1 (gateway) / native Windows 11 OpenSSH client
- OpenVPN: 2.7
- iperf3: 3.19
- Nmap: 7.98
- tshark/Wireshark: 4.6

## Files

- `server.conf` — OpenVPN server configuration (static-key mode).
- `client.ovpn` — OpenVPN client configuration.
- `commands.txt` — SSH local port forwarding commands.
- `raw_results.txt` — Summary of experimental measurements and observations.
- `README.md` — Project documentation and experimental methodology.

## Commands Used for Each Condition

### Baseline (No Tunnel)

```bash
iperf3 -c 172.27.141.49
ping 172.27.141.49
sudo tshark -i eth0 -c 20 -f "tcp port 5201"
```

### OpenVPN

```bash
sudo openvpn --config server.conf
# Connect using OpenVPN GUI on Windows
iperf3 -c 10.8.0.1
ping 10.8.0.1
sudo tshark -i eth0 -c 20 -f "udp port 1194"
```

### SSH Tunnel (Local Port Forwarding)

```bash
ssh -L 5202:172.27.141.49:5201 lab@172.27.141.49
iperf3 -c 127.0.0.1 -p 5202
sudo tshark -i eth0 -c 20 -f "tcp port 22"
```

### Exposed Service Scans

```bash
# TCP scan from Windows client
nmap -sT -Pn -sV 172.27.141.49

# UDP scan from inside WSL gateway
sudo nmap -sU -p 1194 172.27.141.49
```

## Experimental Results

| Metric | Baseline | OpenVPN | SSH Tunnel |
|---|---:|---:|---:|
| Throughput (Mbps) | 9565 | 213.5 | 667 |
| Throughput overhead | N/A | 97.8% | 93.0% |
| ICMP latency (ms) | <1 | <1 | N/A |
| Payload visibility | Readable | Opaque | Opaque |
| Number of throughput runs | 2 | 2 | 1 |

The baseline throughput is the average of two runs (9750 and 9380 Mbps). OpenVPN throughput is the average of two runs (217 and 210 Mbps). SSH throughput is based on one measured run.

SSH local port forwarding achieved approximately 3.12 times the throughput of the tested OpenVPN configuration.

## Security Observations

- Baseline application traffic was readable in packet captures.
- OpenVPN and SSH tunneled payloads were not readable in the observed captures.
- TCP port 22 was confirmed open.
- UDP port 1194 was reported as open|filtered, not confirmed open.
- TCP and UDP scans were performed from different observation points.

## Limitations

- Both endpoints operated on the same physical machine using WSL2 virtual networking.
- The baseline throughput is not representative of a typical production WAN connection.
- SSH local port forwarding does not carry ICMP traffic, so comparable ping latency was not measured.
- OpenVPN was tested using static-key mode without redirect-gateway.
- The limited number of experimental runs prevents broad statistical conclusions.
- Results apply to the specific laboratory configurations tested and should not be interpreted as universal protocol performance rankings.

## Security Notice

The OpenVPN static-key configuration is provided for educational and laboratory purposes only. Certificate-based TLS authentication is recommended for production deployments.

Do not publish private keys, passwords, or other sensitive credentials.

## Supporting Results

See `raw_results.txt` for the available experimental measurements and observations supporting the report.
