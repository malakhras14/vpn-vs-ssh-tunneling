# VPN vs. SSH Tunneling — Lab Artifacts

Supporting artifacts for the report "VPN vs. SSH Tunneling: A Comparative
Security and Performance Analysis." All private key material and login
credentials have been removed; configuration files show structure and
flags only.

## Environment

- Client: Windows 11 Home (native host)
- Gateway/server: Ubuntu 26.04 LTS under WSL2, IP 172.27.141.49
- Host machine: ASUS Zen AIO (M5401WUA), AMD Ryzen 5 5500U (6 cores /
  12 threads, 2.1 GHz base), 16 GB RAM (15.4 GB usable)
- Tool versions: OpenSSH 10.2p1 (gateway) / native Windows 11 OpenSSH
  client, OpenVPN 2.7 (both endpoints), iperf3 3.19, Nmap 7.98,
  tshark/Wireshark 4.6

## Files

- `openvpn/server.conf`, `openvpn/client.ovpn` — OpenVPN configuration
  (static-key mode, secret file not included)
- `ssh/commands.txt` — exact SSH local port forwarding invocation
- `results/raw_results.txt` — raw iperf3, ping, Nmap, and tshark output
  referenced in the report's Evaluation and Results section

## Commands used for each condition

**Baseline (no tunnel):**
```
iperf3 -c 172.27.141.49
ping 172.27.141.49
sudo tshark -i eth0 -c 20 -f "tcp port 5201"
```

**OpenVPN:**
```
sudo openvpn --config server.conf      # gateway
# OpenVPN GUI client connect           # Windows host
iperf3 -c 10.8.0.1
ping 10.8.0.1
sudo tshark -i eth0 -c 20 -f "udp port 1194"
```

**SSH tunnel (local port forwarding):**
```
ssh -L 5202:172.27.141.49:5201 lab@172.27.141.49
iperf3 -c 127.0.0.1 -p 5202
sudo tshark -i eth0 -c 20 -f "tcp port 22"
```

**Exposed service scans:**
```
nmap -sT -Pn -sV 172.27.141.49        # from Windows client (TCP)
sudo nmap -sU -p 1194 172.27.141.49   # from inside WSL gateway (UDP)
```

See `results/raw_results.txt` for the full captured output of each command.
