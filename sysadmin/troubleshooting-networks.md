# Troubleshooting Networks

## Topics to Cover

- nmap
- ncat
- tcpdump
- wireshark

## nmap

> Nmap (“Network Mapper”) is an open source tool for network exploration and security auditing.

### Network Discovery and Port Scanning

nmap can be used to check which ports are open on device's. This is useful when, for example, I know my Proxmox server should be exposing a UI service over a known port but I can't remember on which IP.

I can run a scan for host discovery using a basic list scan

```shell
nmap -sL 192.168.0.0/24


Nmap scan report for 192.168.0.49
Nmap scan report for 192.168.0.50
Nmap scan report for Mac.MG8702 (192.168.0.51)
Nmap scan report for 192.168.0.52
Nmap scan report for 192.168.0.53
Nmap scan report for 192.168.0.54
Nmap scan report for 192.168.0.55
Nmap scan report for 192.168.0.56
Nmap scan report for 192.168.0.57
Nmap scan report for 192.168.0.58
Nmap scan report for 192.168.0.59
Nmap scan report for 192.168.0.60
Nmap scan report for proxmox.MG8702 (192.168.0.61) # found it :)
Nmap scan report for 192.168.0.62
Nmap scan report for 192.168.0.63
Nmap scan report for 192.168.0.64
```

### References

- https://nmap.org/book/man.html#man-description
- https://nmap.org/book/man-host-discovery.html
