
# ☁️ AWS Networking

> Diagram: [diagram.excalidraw](diagram.excalidraw) (frames 1 to 8 match the topics below)

---

## 1. VPC (Virtual Private Cloud)

- **STEP 1:** AWS data centres are shared by many companies
- **STEP 2:** A VPC is your own private network inside one AWS Region
- **STEP 3:** You choose the IP range and who can come in or go out
- **STEP 4:** VPCs are isolated, so two VPCs can use the same IP range
- **Note:** VPCs talk only if you connect them (example: VPC peering)

## 2. IP address and CIDR

- **STEP 1:** IPv4 = 4 parts x 8 bits = 32 bits
- **STEP 2:** `/16` means the first 16 bits are fixed
- **STEP 3:** Number of IPs = `2 ^ (32 - prefix)`
- **STEP 4:** Smaller number after `/` = bigger network

| CIDR    | IPs        |
| ------- | ---------- |
| `/8`  | 16,777,216 |
| `/16` | 65,536     |
| `/22` | 1,024      |
| `/24` | 256        |

- **Private ranges:** `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`
- **VPC and subnet size:** `/16` to `/28`
- AWS keeps 5 IPs in every subnet (`/24` gives 251 usable)

## 3. Subnets

- **STEP 1:** A subnet is a smaller part of the VPC range
- **STEP 2:** Each subnet lives in one Availability Zone
- **STEP 3:** Public subnet: web server, load balancer
- **STEP 4:** Private subnet: app server, database
- **STEP 5:** Subnets in the same VPC talk using private IPs

## 4. Internet Gateway and Route Table

- **STEP 1:** Attach an Internet Gateway (IGW) to the VPC
- **STEP 2:** A route table tells traffic where to go
- **STEP 3:** A subnet is public only if `0.0.0.0/0` goes to the IGW
- **STEP 4:** The server also needs a public IP and an allow rule

| Route table | Destination     | Target           |
| ----------- | --------------- | ---------------- |
| Public      | `10.0.0.0/16` | local            |
| Public      | `0.0.0.0/0`   | Internet Gateway |
| Private     | `10.0.0.0/16` | local            |

## 5. NAT Gateway

- **STEP 1:** A private server wants to call an outside API
- **STEP 2:** Private route table: `0.0.0.0/0` -> NAT Gateway
- **STEP 3:** NAT sends it out through the IGW with its public IP
- **STEP 4:** The reply comes back, but the internet cannot start a call
- **Note:** The classic (zonal) NAT Gateway is created in a public subnet. AWS also has a regional mode that does not need one

## 6. Security Group and Network ACL

| Point      | Security Group       | Network ACL                  |
| ---------- | -------------------- | ---------------------------- |
| Protects   | One resource         | Whole subnet                 |
| Rules      | Allow only           | Allow and Deny               |
| Reply      | Automatic (stateful) | Allow separately (stateless) |
| Rule order | All rules checked    | Lowest number first          |

- Database: allow `27017` from `sg-server` only

## 7. Load Balancer and Target Group

- **STEP 1:** Run many copies of the server (Target Group)
- **STEP 2:** Users call only the Load Balancer on port `80`
- **STEP 3:** It sends requests to healthy copies on port `3000`
- **STEP 4:** `sg-alb` allows `80` from anywhere
- **STEP 5:** `sg-server` allows `3000` only from `sg-alb`
- **Note:** An Application Load Balancer needs at least 2 Availability Zones

## 8. Full picture

- **Request in:** User -> IGW -> Load Balancer -> App server -> Database
- **Server going out:** App server -> NAT Gateway -> IGW -> Internet
- **Security chain:** `sg-alb` -> `sg-server` -> `sg-database`

---

## ⚠️ After practice

- NAT Gateway, Load Balancer and public IPv4 addresses can cost money
- Delete them when you finish, and release unused Elastic IPs
