<p align="center">
<img src="https://i.imgur.com/m0AfMLb.png" alt="Wazuh logo"/>
</p>

# wazuh-azure-prereqs

Part 1 of 3 in the Wazuh SIEM Lab on Azure. This repository builds the Azure foundation for the lab: a resource group, virtual network, locked-down firewall rules, and an Ubuntu 24.04 VM that will host the Wazuh server.

Video walkthrough: [Full lab on YouTube](https://youtu.be/Sv7vw-rw3vo)

Next part: `wazuh-install`

## What gets built

| Resource | Name | Notes |
| -------- | ---- | ----- |
| Resource group | `rg-wazuh-lab` | Holds everything so cleanup is one command |
| Virtual network | `vnet-wazuh` | 10.0.0.0/16 with subnet `snet-lab` (10.0.1.0/24) |
| Network security group | `nsg-wazuh` | SSH (22) and HTTPS (443) allowed from one IP only |
| Virtual machine | `vm-wazuh-server` | Ubuntu Server 24.04 LTS, 2 vCPU, 8 GiB RAM, 128 GiB disk, static public IP |

## Sizing rationale

The Wazuh quickstart recommends 4 vCPU, 8 GiB RAM and 50 GB storage for 1 to 25 agents with the indexer, server and dashboard on one host. A free Azure account allows only 4 vCPUs in total per region, and the lab also needs a Windows VM in Part 3, so the server uses `Standard_D2s_v5` (2 vCPU, 8 GiB) and leaves 2 vCPUs for the agent VM. This is below the recommended size but sufficient for a lab with one or two agents; the Wazuh installer itself only requires 2 CPU cores and 4 GB of RAM. Ubuntu 24.04 is on the supported operating system list.

## Network design

- Only SSH and the dashboard are exposed to the internet, and only to my public IP (`/32`).
- Wazuh agent traffic (ports 1514 and 1515) stays inside the virtual network, where Azure's default rules allow it, so no agent ports are opened publicly.

## Steps performed

1. Looked up my public IP to scope the firewall rules.
2. Created the resource group and virtual network.
3. Created the NSG with two inbound rules (22 and 443) limited to my IP.
4. Deployed the Ubuntu 24.04 VM with SSH key authentication and no password login.
5. Connected over SSH, ran a full `apt update && apt upgrade`, and installed `curl`.
6. Confirmed the clock is synchronized with `timedatectl` (the Wazuh docs warn that clock drift causes certificate and timestamp errors).
7. Confirmed resources with `nproc`, `free -h`, and `df -h /`.
8. Enabled auto-shutdown to control cost.

Key CLI commands:

```
az group create --name rg-wazuh-lab --location southafricanorth

az vm create \
  --resource-group rg-wazuh-lab \
  --name vm-wazuh-server \
  --image Canonical:ubuntu-24_04-lts:server:latest \
  --size Standard_D2s_v5 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --vnet-name vnet-wazuh \
  --subnet snet-lab \
  --nsg nsg-wazuh \
  --public-ip-sku Standard \
  --os-disk-size-gb 128

az vm auto-shutdown --resource-group rg-wazuh-lab --name vm-wazuh-server --time 2100
```

To check regional vCPU usage against the quota:

```
az vm list-usage --location southafricanorth --output table
```

## Verification

- [x] SSH login works with the key pair
- [x] At least 2 CPUs, 8 GiB RAM, and well over 50 GB free disk
- [x] `timedatectl` reports the system clock as synchronized
- [x] NSG rules show only my IP as the source

## Cost control

```
az vm deallocate --resource-group rg-wazuh-lab --name vm-wazuh-server
az vm start --resource-group rg-wazuh-lab --name vm-wazuh-server
```

Deallocated VMs do not count against the vCPU quota, and a static public IP keeps the address stable across deallocation.
