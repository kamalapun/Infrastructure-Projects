# Infrastructure Projects

## Overview

This repository contains practical infrastructure, networking, security, cloud, firewall, and database documentation. The notes are organized by technology area and include commands, configuration examples, verification steps, and troubleshooting information.

## Repository Structure

| Folder or file | Purpose |
|---|---|
| `Network_Management/` | Documents the configuration and troubleshooting of networks, routers, switches, firewalls, and cloud networking components. |
| `Network_Management/Network.md` | Contains network troubleshooting and configuration examples, including Ping, IP configuration, NAT, static routing, GRE tunnels, and switch setup. |
| `Network_Management/CloudComputing/` | Contains documentation for cloud and virtual network environments. |
| `Network_Management/CloudComputing/ACL.md` | Explains how to create, apply, and verify access control lists through Cisco CLI. |
| `Network_Management/CloudComputing/NAT Virtual Network.md` | Covers Hyper-V NAT networks, Windows network and TCP/UDP commands, VLAN and BPDU Guard configuration, and SSH setup. |
| `Network_Management/Fortigate_Firewall/` | Contains FortiGate firewall configuration and administration notes. |
| `Network_Management/Fortigate_Firewall/Basic_Config.md` | Provides basic FortiGate setup documentation. |
| `Network_Management/cybersecurity/` | Contains cybersecurity, system administration, Linux, and Windows operational notes. |
| `Network_Management/cybersecurity/lab.md` | Contains Windows, Linux, system-file, disk, networking, and command-line administration information. |
| `Network_Management/cybersecurity/lab2.md` | Covers commonly used Linux commands for files, users, packages, networking, text processing, archiving, and command-line navigation. |
| `Network_Management/cybersecurity/windows.md` | Reserved for Windows security and system administration documentation. |
| `Oracle_DB/` | Contains Oracle Database concepts, installation, administration, SQL, and troubleshooting notes. |
| `Oracle_DB/sql.md` | Reserved for Oracle SQL commands and database examples. |

## Main Topics

### Network Management

The `Network_Management` section focuses on network devices and connectivity. It includes Cisco router and switch commands, static routing, NAT, tunnel configuration, VLANs, interface management, and network troubleshooting.

### Cloud Computing

The `CloudComputing` section explains virtual and cloud networking concepts. It covers Hyper-V virtual switches, NAT networks, ACLs, DNS and TCP/UDP inspection, VLAN assignment, BPDU Guard, and SSH access.

### FortiGate Firewall

The `Fortigate_Firewall` section is for FortiGate administrative tasks and security configuration. It helps document firewall setup, network protection, and device management procedures.

### Cybersecurity

The `cybersecurity` section provides defensive and administrative knowledge, including rootkit detection, Windows system tools, Linux commands, file permissions, package management, DNS, disk utilities, and security-focused troubleshooting.

### Oracle Database

The `Oracle_DB` section is intended for Oracle database administration and SQL practice. Topics may include SQL queries, user and privilege management, schema configuration, backups, and database troubleshooting.

## Recommended Usage

1. Open the folder matching the technology you are working with.
2. Review the command or configuration steps before applying them to a real device.
3. Verify changes using the provided `show`, `ping`, `ipconfig`, `netstat`, or equivalent commands.
4. Save important device configurations after completing changes.
5. Replace example addresses, usernames, passwords, interfaces, and hostnames with values appropriate for your environment.

## Safety Note

Some commands modify system files, device settings, partitions, firewall rules, passwords, or network behavior. Use test devices or labs when possible and back up configurations before making changes in a production environment.