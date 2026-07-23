# AWS Transit Gateway (TGW) Lab

## Overview

This lab demonstrates how to connect two different Amazon VPCs using **AWS Transit Gateway (TGW)**. After creating the required networking resources and configuring the routing, connectivity is verified by sending ICMP traffic (Ping) between EC2 instances located in different VPCs.

---

# Architecture

```text
                         AWS Transit Gateway
                  +----------------------------+
                  |                            |
                  +-------------+--------------+
                                |
                +---------------+----------------+
                |                                |
                |                                |
        Default VPC                       Custom VPC
      (172.31.0.0/16)                  (10.0.0.0/24)
                |                                |
        Public Subnet                    Private Subnet
                |                                |
         Public EC2                      Private EC2
```

---

# Lab Objective

- Create a Custom VPC.
- Use the Default VPC.
- Attach both VPCs to the same Transit Gateway.
- Configure Route Tables.
- Launch EC2 instances.
- Verify communication between both VPCs.

---

# Lab Resources

## VPCs

| Name | CIDR |
|------|------|
| default-vpc | 172.31.0.0/16 |
| custom-vpc | 10.0.0.0/24 |

---

## Subnets

### Custom VPC

- custom-private-subnet
- custom-subnet-private2

### Default VPC

- Default Public Subnet

---

## EC2 Instances

| Instance | VPC | Subnet |
|----------|-----|---------|
| pub-server | Default VPC | Public Subnet |
| priv-server | Custom VPC | Private Subnet |

---

# Step 1 - VPCs

Two VPCs were used in this lab.

- **default-vpc**
- **custom-vpc**

The Transit Gateway will be used to establish communication between these two isolated networks.

![VPCs](images/Screenshot%202026-07-23%20033343.png)

---

# Step 2 - Subnets

The following subnets were used.

### Custom VPC

- custom-private-subnet
- custom-subnet-private2

These subnets host the Private EC2 instance.

### Default VPC

The Public EC2 instance was launched inside the default public subnet.

![Subnets](images/Screenshot%202026-07-23%20033405.png)

---

# Step 3 - Route Tables

Two Route Tables were used.

- private-rt-for-priv-vpc
- rt-pup-def

These Route Tables were updated to forward traffic through the Transit Gateway.

![Route Tables](images/Screenshot%202026-07-23%20033551.png)

---

# Step 4 - Custom VPC Route Table

Route Table:

**private-rt-for-priv-vpc**

Configured Routes

| Destination | Target |
|------------|--------|
| 10.0.0.0/24 | Local |
| 172.31.0.0/16 | Transit Gateway |

This configuration allows the Custom VPC to reach the Default VPC through the Transit Gateway.

![Private Route Table](images/Screenshot%202026-07-23%20033611.png)

---

# Step 5 - Default VPC Route Table

Route Table:

**rt-pup-def**

Configured Routes

| Destination | Target |
|------------|--------|
| 172.31.0.0/16 | Local |
| 10.0.0.0/24 | Transit Gateway |
| 0.0.0.0/0 | Internet Gateway |

This configuration allows the Default VPC to communicate with the Custom VPC while maintaining Internet access.

![Default Route Table](images/Screenshot%202026-07-23%20034006.png)

---

# Step 6 - EC2 Instances

Two EC2 instances were used during this lab.

### Public Server

- Located inside the Default VPC.
- Used as the source machine for connectivity testing.

### Private Server

- Located inside the Custom VPC.
- Does not have a Public IP address.
- Accessible only through the Transit Gateway.

![EC2 Instances](images/Screenshot%202026-07-23%20034044.png)

---

# Step 7 - Security Group Configuration

To allow connectivity testing, the Private EC2 Security Group was configured with the following inbound rule.

| Type | Protocol | Source |
|------|----------|---------|
| ICMP | All | 0.0.0.0/0 |

This rule allows Ping requests from the Public EC2 instance.

![Security Group](images/Screenshot%202026-07-23%20034102.png)

---

# Step 8 - Connectivity Test

After completing all networking configurations:

- Both VPCs were attached to the Transit Gateway.
- Route Tables were updated.
- Security Groups were configured.

An SSH session was opened to the **Public EC2** instance.

The following command was executed:

```bash
ping 10.0.0.10
```

Result:

```text
5 packets transmitted
5 packets received
0% packet loss
```

The successful Ping confirms that:

- Transit Gateway attachment is working correctly.
- Routing between both VPCs is configured properly.
- The Private EC2 instance is reachable from the Public EC2 instance.
- Communication between different VPCs is successful.

![Ping Test](images/Screenshot%202026-07-23%20034022.png)

---

# Conclusion

In this lab, AWS Transit Gateway was successfully configured to provide communication between two isolated VPCs.

The following objectives were achieved:

- ✅ Connected two VPCs using AWS Transit Gateway.
- ✅ Configured Transit Gateway Attachments.
- ✅ Updated Route Tables on both VPCs.
- ✅ Configured Security Groups for ICMP traffic.
- ✅ Successfully verified end-to-end connectivity using Ping.

The successful connectivity test demonstrates that traffic is correctly routed through the Transit Gateway between the Default VPC and the Custom VPC.