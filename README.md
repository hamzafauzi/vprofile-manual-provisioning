# VProfile – Manual Provisioning on macOS (Apple Silicon M1)

A hands-on infrastructure and system administration project deploying the VProfile multi-tier application using **Vagrant and VMware Fusion** on an Apple Silicon Mac.

The objective was to build a multi-VM Linux environment, manually install and configure the required services, establish communication between application components, and verify application accessibility from the host machine.

## Architecture

The environment consists of five virtual machines connected through a private network.

| Virtual Machine | Private IP | Operating System | Role / Service |
|---|---|---|---|
| web01 | 192.168.56.21 | Ubuntu ARM | Nginx – Web Server |
| app01 | 192.168.56.22 | CentOS Stream 9 ARM | Apache Tomcat – Application Server |
| rmq01 | 192.168.56.23 | CentOS Stream 9 ARM | RabbitMQ – Message Broker |
| mc01 | 192.168.56.24 | CentOS Stream 9 ARM | Memcached – Caching |
| db01 | 192.168.56.25 | CentOS Stream 9 ARM | MariaDB – Database |

## Technologies Used

- **Virtualization:** VMware Fusion
- **Infrastructure Management:** Vagrant
- **Operating Systems:** Ubuntu ARM and CentOS Stream 9 ARM
- **Web Server:** Nginx
- **Application Server:** Apache Tomcat
- **Database:** MariaDB
- **Message Broker:** RabbitMQ
- **Caching:** Memcached
- **Networking:** Private networking, static IP addressing, hostname resolution
- **Administration:** Linux CLI, systemd, firewall configuration

## Implementation

### 1. Virtual Machine Setup

Created five virtual machines using Vagrant and VMware Fusion.

Configured:
- VM hostnames
- Static private IP addresses
- Virtual machine providers
- Hostname management using Vagrant Hostmanager

### 2. Manual Service Provisioning

Installed and configured the required services individually inside their respective virtual machines.

The environment was manually provisioned rather than using automated configuration-management tools.

### 3. Web and Application Server Integration

Configured Nginx on `web01` as a reverse proxy to forward incoming HTTP requests to Apache Tomcat on `app01`.

Request flow:

```text
Mac Host
   |
   | HTTP Request
   v
web01 (Nginx)
   |
   | Reverse Proxy
   v
app01 (Tomcat :8080)
   |
   v
VProfile Application
```

### 4. Backend Connectivity

Configured the application to communicate with its backend services:

- MariaDB on `db01`
- Memcached on `mc01`
- RabbitMQ on `rmq01`

Configured the required application connection properties and firewall access.

## Verification and Testing

Verified the deployment using Linux service checks, network connectivity tests, and HTTP requests.

**Nginx service status:**

```bash
sudo systemctl is-active nginx
```

Result: `active`

**Application server response from web01:**

```bash
curl -I http://app01:8080
```

Result: `HTTP/1.1 200`

**Nginx local response:**

```bash
curl -I http://localhost
```

Result: `HTTP/1.1 200`

**Application access from the Mac host:**

```bash
curl -I http://192.168.56.21
```

Result: `HTTP/1.1 200`

These tests confirmed that Nginx was running, the application server was responding, and the application was accessible from the Mac host.

## Screenshots

The repository includes screenshots documenting:

1. All five virtual machines running under Vagrant.
2. Nginx service status and successful HTTP responses.
3. Successful application access from the Mac host.

## Key Learnings

Through this project, I gained practical experience in:

- Linux system administration
- Virtual machine lifecycle management
- Manual installation and configuration of infrastructure services
- Private networking and static IP configuration
- Reverse proxy configuration with Nginx
- Application server and database connectivity
- Linux firewall and service management
- Troubleshooting communication between distributed application components

## Project Status

**Deployment and verification completed.**

The virtual machines were destroyed after testing to release system resources. They can be recreated using:

```bash
vagrant up
```

To check VM status:

```bash
vagrant status
```

To remove the Vagrant-managed virtual machines:

```bash
vagrant destroy -f
```

## Acknowledgements

This project builds on the VProfile application project and its associated learning resources. Credit and applicable licence terms for the original project and tutorial should be maintained.

---

**Author:** Hamza Mubashir Fauzi  
**Platform:** macOS – Apple Silicon M1
