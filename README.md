# Azure Load Balancer with NGINX

## Project Overview
This project demonstrates how to deploy two Ubuntu virtual machines on Microsoft Azure, install NGINX, configure different web pages, and distribute traffic using an Azure Load Balancer.

## Services Used
- Microsoft Azure
- Ubuntu VM
- Azure Virtual Network
- Azure Load Balancer
- NGINX

## Project Architecture
Internet
↓
Azure Load Balancer
↓
VM1 (NGINX)
VM2 (NGINX)

## Steps Performed
1. Created two Ubuntu Virtual Machines.
2. Installed and configured NGINX.
3. Created different web pages on each VM.
4. Created an Azure Standard Load Balancer.
5. Added both VMs to the backend pool.
6. Configured a health probe.
7. Created a load balancing rule.
8. Verified traffic distribution using curl.

## Verification

```bash
for i in {1..20}; do
curl http://<LoadBalancer-Public-IP>
echo
done
