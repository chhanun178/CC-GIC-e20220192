# Cloud Lab 4 Submission — Amazon VPC

Copy this template to `cc-lab-YOUR_ID/lab4/README.md` in your own repository. Follow [the instructions](lab4-instruction.md). Put your screenshots in `lab4/images/` with the file names below.

- **Student name:** NOY CHHANUN
- **Student ID:** e20220192
- **Learner Lab user name:** voclabs/user5623088=NOY_CHHANUN
- **Date completed:** November 11, 2026

---

## VPC and internet gateway

### VPC (`lab4-vpc`)
VPC created with CIDR block `10.0.0.0/24`.

![lab4-vpc](images/01-vpc.png)

### Internet Gateway (`lab4-internet-gateway`)
Internet gateway created and attached to `lab4-vpc`.

![Internet gateway attached](images/02-internet-gateway.png)

---

## Public subnet

### Public Subnet (`lab4-public-subnet`)
Subnet created with CIDR `10.0.0.0/25` in `us-east-1a` (123 available IPs).

![Public subnet](images/03-public-subnet.png)

### Public Route Table
Route table with route `0.0.0.0/0` pointing to the Internet Gateway (`igw-0ec3cb5f45090088d`) and explicitly associated with `lab4-public-subnet`.

![Public route table](images/04-public-route-table.png)

### EC2 Instance in Public Subnet (`lab4-ec2-01`)
Instance launched in `lab4-public-subnet` with private IP `10.0.0.117` and auto-assigned public IP `54.205.51.83`.

![EC2 instance in the public subnet](images/05-ec2-public.png)

### Internet Test from Public Subnet
Verified outbound internet connectivity via AWS Systems Manager Run Command (`Status: Success`).

![Internet test from the public subnet](images/06-test-public.png)

---

## Private subnet

### Private Subnet (`lab4-private-subnet`)
Subnet created with CIDR `10.0.0.128/25` in `us-east-1a` (123 available IPs).

![Private subnet](images/07-private-subnet.png)

### NAT Gateway (`lab4-nat-gateway`)
Public NAT Gateway created in `lab4-public-subnet` with an allocated Elastic IP address.

![NAT gateway](images/08-nat-gateway.png)

### Private Route Table (`lab4-custom-route-table`)
Custom route table with route `0.0.0.0/0` pointing to the NAT Gateway (`nat-15eb9093a61e84c1c`) and explicitly associated with `lab4-private-subnet`.

![Private route table](images/09-private-route-table.png)

### EC2 Instance in Private Subnet (`lab4-ec2-02`)
Instance launched in `lab4-private-subnet` with private IP `10.0.0.207` and no public IP address.

![EC2 instance in the private subnet](images/10-ec2-private.png)

### Internet Test from Private Subnet
Verified outbound internet connectivity from the private instance through the NAT Gateway via AWS Systems Manager Run Command (`Status: Success`).

![Internet test from the private subnet](images/11-test-private.png)

---

## Questions

### 1. The VPC is `10.0.0.0/24` and the subnets are `10.0.0.0/25` and `10.0.0.128/25`. How many IP addresses does each block contain, and why do the two subnets not overlap?
- **Total IP addresses per block:**
  - The VPC CIDR `10.0.0.0/24` has $32 - 24 = 8$ host bits, providing $2^8 = 256$ total IPv4 addresses (`10.0.0.0` to `10.0.0.255`).
  - Each subnet has a `/25` prefix with $32 - 25 = 7$ host bits, providing $2^7 = 128$ total IPv4 addresses per subnet. In AWS, 5 addresses per subnet are reserved (network address, VPC router, DNS, future use, and broadcast), leaving $128 - 5 = 123$ available IP addresses for resources (as displayed in the console screenshots).
- **Why they do not overlap:**
  - The 25th bit in the IP address acts as the divider between the two subnets:
    - `10.0.0.0/25` has the 25th bit set to `0`, spanning the range `10.0.0.0` through `10.0.0.127`.
    - `10.0.0.128/25` has the 25th bit set to `1`, spanning the range `10.0.0.128` through `10.0.0.255`.
  - Because these two ranges cover mutually exclusive IP address values, they partition the `/24` network into two distinct, non-overlapping halves.

### 2. Both subnets are in the same VPC. What exactly makes `lab4-public-subnet` public and `lab4-private-subnet` private?
What distinguishes a public subnet from a private subnet is entirely its **associated route table**:
- **`lab4-public-subnet` is public** because its route table has a default route (`0.0.0.0/0`) targeting an **Internet Gateway (IGW)** (`igw-0ec3cb5f45090088d`). This provides a direct, two-way routing path between the subnet and the internet for instances assigned public IPv4 addresses.
- **`lab4-private-subnet` is private** because its route table does not route directly to an Internet Gateway. Instead, its default route (`0.0.0.0/0`) targets a **NAT Gateway** (`nat-15eb9093a61e84c1c`). This enables egress-only traffic (instances can reach the internet), while blocking any inbound connections initiated from the internet.

### 3. Why is the NAT gateway placed in the public subnet and not in the private one?
- A NAT Gateway must be able to communicate directly with the Internet Gateway (IGW) to forward outgoing packets and receive inbound responses from the internet.
- Because an Internet Gateway can only route traffic to and from subnets with a direct IGW route (`0.0.0.0/0 -> igw-...`) and public IPs, the NAT Gateway must reside in a **public subnet** and have an Elastic IP (public IPv4) attached. If it were placed in the private subnet, it would lack a direct route to the internet and would not be able to function.

### 4. `lab4-ec2-02` has no public IP address. Can someone on the internet open a connection to it? Can it download updates? Explain both answers.
- **Can someone on the internet open a connection to it? No.**
  - `lab4-ec2-02` only possesses a private IP address (`10.0.0.207`) which is not routable over the public internet.
  - Furthermore, its subnet routes through a NAT Gateway. NAT Gateways only perform unidirectional (source) NAT for outbound connections; they do not accept or forward unsolicited inbound connection attempts from external internet hosts.
- **Can it download updates? Yes.**
  - When `lab4-ec2-02` initiates an outbound connection (e.g., `yum update` or pinging an external repository), the private route table directs the traffic to the NAT Gateway (`0.0.0.0/0 -> nat-...`).
  - The NAT Gateway masks the private IP using its public Elastic IP address and sends the traffic out through the Internet Gateway. The returned response packets are then translated back to the private IP of `lab4-ec2-02`.

### 5. You tested internet access with Systems Manager instead of SSH. Why did the instances need `LabInstanceProfile` for this?
- The AWS Systems Manager (SSM) Agent running inside the EC2 instance must authenticate and interact with AWS Systems Manager service endpoints (such as `ssm.amazonaws.com` and `ec2messages`).
- The `LabInstanceProfile` IAM instance profile attaches the necessary IAM role and permissions (such as `AmazonSSMManagedInstanceCore`) to the EC2 instances. Without these permissions, the instance cannot register with Systems Manager as a managed node, and SSM Run Command would fail to recognize or execute commands on the instance.

---

## Problems and how I solved them (optional)
- **NAT Gateway Status Pending:** Observed that the NAT Gateway took a couple of minutes to transition from `Pending` to `Available`. Waited for the status to turn active before testing route table rules to prevent connection timeouts.
- **Explicit Route Table Association:** Made sure that `lab4-private-subnet` was explicitly associated with `lab4-custom-route-table` rather than relying on the main route table, ensuring traffic was correctly directed through the NAT gateway.

---

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.
- An AI tool suggested verifying that instances in a private subnet can use AWS Systems Manager without VPC Endpoints as long as the NAT Gateway is functioning and routes to the internet are active. I checked this by executing the Run Command test on `lab4-ec2-02` and confirming that the SSM agent communicated successfully and reported `Status: Success`.

---

## Clean up

- [x] Instances terminated.
- [x] NAT gateway deleted and its Elastic IP released.
- [x] Internet gateway detached and deleted.
- [x] `lab4-vpc` deleted.

