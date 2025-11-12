Architecture & Design
[ INTERNET ]
      ^
      | (NAT)
[ HOST INTERFACE (eth0/wlan0) ]
      |
  (IP Forwarding & iptables Isolation)
      |
+---------------------+             +---------------------+
|   VPC A (Bridge)    | --(Peering)-|   VPC B (Bridge)    |
|     10.0.0.1/16     |             |    192.168.0.1/16   |
+----------+----------+             +----------+----------+
           |                                   |
    +------+------+                     +------+------+
    | veth pair   |                     | veth pair   |
+---+-------------+---+             +---+-------------+---+
| Namespace: Public   |             | Namespace: Private  |
| IP: 10.0.1.2        |             | IP: 192.168.1.2     |
| (Access to Inet)    |             | (No Inet Access)    |
+---------------------+             +---------------------+


# vpcctl: Linux Native VPC Manager

**vpcctl** is a custom CLI tool written in Python that creates fully isolated Virtual Private Clouds (VPCs) on a single Linux host using native Linux networking primitives. It orchestrates **Network Namespaces**, **Linux Bridges**, and **iptables** to simulate a real cloud environment.

## 🏗️ Architecture

The tool builds the following topology without using Docker or VMs:

1.  **VPC (Linux Bridge):** Acts as the central router/switch.
2.  **Subnets (Namespaces):** Isolated environments connected via `veth` pairs.
3.  **Gateway (NAT):** Enables internet access for public subnets using `iptables` masquerading.
4.  **Security Groups:** Dynamic firewall rules applied to namespace interfaces.

##  Prerequisites

* Linux OS (Ubuntu 20.04/22.04 recommended)
* Python 3
* Root privileges (sudo)
* Dependencies: `iproute2`, `iptables`

##  Installation

1.  Clone the repository:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/vpcctl.git](https://github.com/YOUR_USERNAME/vpcctl.git)
    cd vpcctl
    ```

2.  Make the script executable:
    ```bash
    chmod +x vpcctl
    ```

## Usage Guide

### 1. Create a VPC
Create a new VPC with a specific CIDR block.
```bash
sudo ./vpcctl create --name vpc-main --cidr 10.0.0.0/16


2. Add Subnets
Public: Has outbound Internet access (NAT).

Private: Isolated, no outbound Internet access.


# Public Subnet
sudo ./vpcctl add-subnet --vpc vpc-main --name sub-pub --cidr 10.0.1.0/24 --type public

# Private Subnet
sudo ./vpcctl add-subnet --vpc vpc-main --name sub-priv --cidr 10.0.2.0/24 --type private




3. VPC Peering
Connect two isolated VPCs to allow cross-VPC traffic

sudo ./vpcctl peer --vpc1 vpc-main --vpc2 vpc-iso

4. Security Groups (Firewall)
Apply rules using a JSON policy file.

policy.json:
{
  "ingress": [
    {"port": 80, "protocol": "tcp", "action": "allow"},
    {"port": 22, "protocol": "tcp", "action": "deny"}
  ]
}


Apply the policy:

sudo ./vpcctl secure --vpc vpc-main --subnet sub-pub --file policy.json

Testing & Validation:You can validate the isolation and connectivity using ping and curl inside the namespaces.

Test 1: Public Internet Access (NAT)
sudo ip netns exec ns-vpc-main-sub-pub ping -c 2 8.8.8.8
# Result: Success (0% Packet Loss)

Test 2: Private Isolation
sudo ip netns exec ns-vpc-main-sub-priv ping -c 2 8.8.8.8
# Result: Failed/Network Unreachable

Yes, you can! However, a README.md usually sounds a little more technical and direct than a blog post.

I have tweaked the text slightly to make it perfect for GitHub. Copy and paste the code block below into a file named README.md.

Markdown

# vpcctl: Linux Native VPC Manager

**vpcctl** is a custom CLI tool written in Python that creates fully isolated Virtual Private Clouds (VPCs) on a single Linux host using native Linux networking primitives. It orchestrates **Network Namespaces**, **Linux Bridges**, and **iptables** to simulate a real cloud environment.

## 🏗️ Architecture

The tool builds the following topology without using Docker or VMs:

1.  **VPC (Linux Bridge):** Acts as the central router/switch.
2.  **Subnets (Namespaces):** Isolated environments connected via `veth` pairs.
3.  **Gateway (NAT):** Enables internet access for public subnets using `iptables` masquerading.
4.  **Security Groups:** Dynamic firewall rules applied to namespace interfaces.

## 📋 Prerequisites

* Linux OS (Ubuntu 20.04/22.04 recommended)
* Python 3
* Root privileges (sudo)
* Dependencies: `iproute2`, `iptables`

## 🚀 Installation

1.  Clone the repository:
    ```bash
    git clone [https://github.com/YOUR_USERNAME/vpcctl.git](https://github.com/YOUR_USERNAME/vpcctl.git)
    cd vpcctl
    ```

2.  Make the script executable:
    ```bash
    chmod +x vpcctl
    ```

## 🛠️ Usage Guide

### 1. Create a VPC
Create a new VPC with a specific CIDR block.
```bash
sudo ./vpcctl create --name vpc-main --cidr 10.0.0.0/16
2. Add Subnets
Public: Has outbound Internet access (NAT).

Private: Isolated, no outbound Internet access.

Bash

# Public Subnet
sudo ./vpcctl add-subnet --vpc vpc-main --name sub-pub --cidr 10.0.1.0/24 --type public

# Private Subnet
sudo ./vpcctl add-subnet --vpc vpc-main --name sub-priv --cidr 10.0.2.0/24 --type private
3. VPC Peering
Connect two isolated VPCs to allow cross-VPC traffic.

Bash

sudo ./vpcctl peer --vpc1 vpc-main --vpc2 vpc-iso
4. Security Groups (Firewall)
Apply rules using a JSON policy file.

policy.json:

JSON

{
  "ingress": [
    {"port": 80, "protocol": "tcp", "action": "allow"},
    {"port": 22, "protocol": "tcp", "action": "deny"}
  ]
}
Apply the policy:

Bash

sudo ./vpcctl secure --vpc vpc-main --subnet sub-pub --file policy.json
5. Cleanup
Tear down all resources (Bridges, Namespaces, Rules).

Bash

sudo ./vpcctl delete --name vpc-main
🧪 Testing & Validation
You can validate the isolation and connectivity using ping and curl inside the namespaces.

Test 1: Public Internet Access (NAT)

Bash

sudo ip netns exec ns-vpc-main-sub-pub ping -c 2 8.8.8.8
# Result: Success (0% Packet Loss)
Test 2: Private Isolation

Bash

sudo ip netns exec ns-vpc-main-sub-priv ping -c 2 8.8.8.8
# Result: Failed/Network Unreachable

Test 3: Inter-VPC Isolation (Before Peering)
sudo ip netns exec ns-vpc-main-sub-pub ping 192.168.1.1
# Result: Failed

5. Cleanup
Tear down all resources (Bridges, Namespaces, Rules).

sudo ./vpcctl delete --name vpc-main
sudo ./vpcctl delete --name vpc-iso



This project is open-source.
