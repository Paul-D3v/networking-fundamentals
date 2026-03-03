# Subnetting: Complete Guide with Calculations

## What is Subnetting?

**Subnetting** is the practice of dividing a large network into smaller, more manageable sub-networks (subnets). Think of it like dividing a large apartment building into separate floors and units - each has its own address, but they're all part of the same building.

### Why Do We Need Subnetting?

1. **Better Organization**: Group devices logically (e.g., HR department, Engineering, Guest Wi-Fi)
2. **Improved Security**: Isolate different departments or functions
3. **Reduced Network Congestion**: Smaller broadcast domains mean less network traffic
4. **Efficient IP Address Usage**: Use IP addresses more effectively
5. **Easier Management**: Smaller networks are easier to troubleshoot and manage

---

## Understanding IP Addresses

### IPv4 Address Structure

An IPv4 address has **32 bits** divided into **4 octets** (8 bits each):

```
192.168.1.1

192     .   168     .    1      .    1
11000000 . 10101000 . 00000001 . 00000001
(8 bits)   (8 bits)   (8 bits)   (8 bits) = 32 bits total
```

Each octet can be 0-255 (because 2^8 = 256 values)

### IP Address Classes

| Class | First Octet | Default Subnet Mask | Network/Host Bits | Purpose |
|-------|-------------|---------------------|-------------------|---------|
| A | 1-126 | 255.0.0.0 (/8) | 8 network / 24 host | Large networks |
| B | 128-191 | 255.255.0.0 (/16) | 16 network / 16 host | Medium networks |
| C | 192-223 | 255.255.255.0 (/24) | 24 network / 8 host | Small networks |

**Example:**
- `10.0.0.1` = Class A (first octet: 10)
- `172.16.0.1` = Class B (first octet: 172)
- `192.168.1.1` = Class C (first octet: 192)

### Private IP Address Ranges

These addresses are reserved for internal networks (not routed on the Internet):

- **Class A**: 10.0.0.0 to 10.255.255.255 (10.0.0.0/8)
- **Class B**: 172.16.0.0 to 172.31.255.255 (172.16.0.0/12)
- **Class C**: 192.168.0.0 to 192.168.255.255 (192.168.0.0/16)

### Special IP Addresses

- **127.0.0.1**: Loopback (localhost) - refers to your own computer
- **0.0.0.0**: Default route or "any" address
- **255.255.255.255**: Broadcast to all devices on the local network

---

## Subnet Masks Explained

A **subnet mask** tells us which part of an IP address is the network and which part identifies the host.

### How Subnet Masks Work

```
IP Address:    192.168.1.100
Subnet Mask:   255.255.255.0

In binary:
IP:            11000000.10101000.00000001.01100100
Mask:          11111111.11111111.11111111.00000000
               \_______Network______/\__Host__/

Network portion: 192.168.1
Host portion: 100
```

- **1s in the mask** = Network portion (stays the same for all devices in the network)
- **0s in the mask** = Host portion (can change for different devices)

### CIDR Notation

Instead of writing `255.255.255.0`, we can use **CIDR** (Classless Inter-Domain Routing):

- `255.255.255.0` = `/24` (24 bits are 1s)
- `255.255.255.128` = `/25` (25 bits are 1s)
- `255.255.255.192` = `/26` (26 bits are 1s)

**Example**: `192.168.1.0/24` means:
- Network: `192.168.1.0`
- Subnet mask: `255.255.255.0` (24 bits of 1s)

---

## Subnetting Formulas

### Key Formulas to Remember:

1. **Number of Subnets**: `2^n` where n = number of borrowed bits
2. **Number of Hosts per Subnet**: `2^h - 2` where h = number of host bits
   - We subtract 2 because:
     - One address is the **network address** (all host bits are 0)
     - One address is the **broadcast address** (all host bits are 1)
3. **Block Size**: `256 - subnet mask value` (in the interesting octet)

### Powers of 2 (Quick Reference):

- 2^1 = 2
- 2^2 = 4
- 2^3 = 8
- 2^4 = 16
- 2^5 = 32
- 2^6 = 64
- 2^7 = 128
- 2^8 = 256

---

## Example 1: Basic Subnetting

### Problem:
Divide the network `192.168.1.0/24` into **4 equal subnets**.

### Step 1: Determine Bits Needed

- We need 4 subnets
- 2^2 = 4, so we need to borrow **2 bits**

### Step 2: Calculate New Subnet Mask

- Original mask: /24 (255.255.255.0)
- Borrowed bits: 2
- New mask: /24 + 2 = **/26** (255.255.255.192)

**How we got 192:**
```
Original: 11111111.11111111.11111111.00000000 (/24)
New:      11111111.11111111.11111111.11000000 (/26)
                                      ↑↑ (borrowed 2 bits)

Last octet: 11000000 in binary = 192 in decimal
New mask: 255.255.255.192
```

### Step 3: Calculate Hosts Per Subnet

- Total bits: 32
- Network bits: 26
- Host bits: 32 - 26 = **6 bits**
- Hosts per subnet: 2^6 - 2 = 64 - 2 = **62 usable hosts**

### Step 4: Calculate Block Size

- Block size = 256 - 192 = **64**
- This means subnets increment by 64

### Step 5: List All Subnets

| Subnet # | Network Address | First Usable Host | Last Usable Host | Broadcast Address | Usable Hosts |
|----------|----------------|-------------------|------------------|-------------------|--------------|
| **1** | 192.168.1.0/26 | 192.168.1.1 | 192.168.1.62 | 192.168.1.63 | 62 |
| **2** | 192.168.1.64/26 | 192.168.1.65 | 192.168.1.126 | 192.168.1.127 | 62 |
| **3** | 192.168.1.128/26 | 192.168.1.129 | 192.168.1.190 | 192.168.1.191 | 62 |
| **4** | 192.168.1.192/26 | 192.168.1.193 | 192.168.1.254 | 192.168.1.255 | 62 |

### Explanation:

**Subnet 1:**
- Network: 192.168.1.0 (all host bits are 0)
- First Host: 192.168.1.1 (first usable address)
- Last Host: 192.168.1.62 (last usable address before broadcast)
- Broadcast: 192.168.1.63 (all host bits are 1)

**Subnet 2:**
- Starts at 192.168.1.64 (previous subnet's broadcast + 1)
- Ends at 192.168.1.127
- And so on...

---

## Example 2: Variable Length Subnet Masking (VLSM)

### Problem:
You have been assigned the network `192.168.10.0/24`. Create subnets for:
- **Department A**: Needs 50 hosts
- **Department B**: Needs 25 hosts
- **Department C**: Needs 10 hosts
- **3 Point-to-Point Links**: Need 2 hosts each

### Solution:

**Rule**: Start with the largest subnet requirement first!

### Subnet 1: Department A (50 hosts)

**Calculate required addresses:**
- Need: 50 hosts
- With network and broadcast: 50 + 2 = 52
- Next power of 2: 2^6 = 64 addresses

**Subnet details:**
- Host bits needed: 6 bits (2^6 = 64)
- Subnet mask: 32 - 6 = /26 (255.255.255.192)
- Block size: 256 - 192 = 64

| Attribute | Value |
|-----------|-------|
| Network Address | 192.168.10.0/26 |
| First Usable Host | 192.168.10.1 |
| Last Usable Host | 192.168.10.62 |
| Broadcast Address | 192.168.10.63 |
| **Usable Hosts** | **62** |

---

### Subnet 2: Department B (25 hosts)

**Calculate required addresses:**
- Need: 25 hosts
- With network and broadcast: 25 + 2 = 27
- Next power of 2: 2^5 = 32 addresses

**Subnet details:**
- Host bits needed: 5 bits (2^5 = 32)
- Subnet mask: 32 - 5 = /27 (255.255.255.224)
- Block size: 256 - 224 = 32
- Start: After previous subnet (192.168.10.63 + 1 = 192.168.10.64)

| Attribute | Value |
|-----------|-------|
| Network Address | 192.168.10.64/27 |
| First Usable Host | 192.168.10.65 |
| Last Usable Host | 192.168.10.94 |
| Broadcast Address | 192.168.10.95 |
| **Usable Hosts** | **30** |

---

### Subnet 3: Department C (10 hosts)

**Calculate required addresses:**
- Need: 10 hosts
- With network and broadcast: 10 + 2 = 12
- Next power of 2: 2^4 = 16 addresses

**Subnet details:**
- Host bits needed: 4 bits (2^4 = 16)
- Subnet mask: 32 - 4 = /28 (255.255.255.240)
- Block size: 256 - 240 = 16
- Start: 192.168.10.96 (previous subnet + 1)

| Attribute | Value |
|-----------|-------|
| Network Address | 192.168.10.96/28 |
| First Usable Host | 192.168.10.97 |
| Last Usable Host | 192.168.10.110 |
| Broadcast Address | 192.168.10.111 |
| **Usable Hosts** | **14** |

---

### Subnets 4-6: Point-to-Point Links (2 hosts each)

**Calculate required addresses:**
- Need: 2 hosts
- With network and broadcast: 2 + 2 = 4
- Exactly 2^2 = 4 addresses

**Subnet details:**
- Host bits needed: 2 bits (2^2 = 4)
- Subnet mask: 32 - 2 = /30 (255.255.255.252)
- Block size: 256 - 252 = 4

| Link | Network Address | First Host | Second Host | Broadcast | Usable Hosts |
|------|----------------|------------|-------------|-----------|--------------|
| **Link 1** | 192.168.10.112/30 | 192.168.10.113 | 192.168.10.114 | 192.168.10.115 | 2 |
| **Link 2** | 192.168.10.116/30 | 192.168.10.117 | 192.168.10.118 | 192.168.10.119 | 2 |
| **Link 3** | 192.168.10.120/30 | 192.168.10.121 | 192.168.10.122 | 192.168.10.123 | 2 |

---

### Summary of VLSM Example:

| Subnet | Network | Mask | Hosts Available | Hosts Needed | Efficient? |
|--------|---------|------|----------------|--------------|------------|
| Dept A | 192.168.10.0/26 | 255.255.255.192 | 62 | 50 | ✓ |
| Dept B | 192.168.10.64/27 | 255.255.255.224 | 30 | 25 | ✓ |
| Dept C | 192.168.10.96/28 | 255.255.255.240 | 14 | 10 | ✓ |
| Link 1 | 192.168.10.112/30 | 255.255.255.252 | 2 | 2 | ✓ |
| Link 2 | 192.168.10.116/30 | 255.255.255.252 | 2 | 2 | ✓ |
| Link 3 | 192.168.10.120/30 | 255.255.255.252 | 2 | 2 | ✓ |

**Remaining addresses:** 192.168.10.124 - 192.168.10.255 (available for future use)

---

## Subnet Mask Reference Table

| CIDR | Subnet Mask | Wildcard Mask | Total Hosts | Usable Hosts | Block Size |
|------|-------------|---------------|-------------|--------------|------------|
| /30 | 255.255.255.252 | 0.0.0.3 | 4 | 2 | 4 |
| /29 | 255.255.255.248 | 0.0.0.7 | 8 | 6 | 8 |
| /28 | 255.255.255.240 | 0.0.0.15 | 16 | 14 | 16 |
| /27 | 255.255.255.224 | 0.0.0.31 | 32 | 30 | 32 |
| /26 | 255.255.255.192 | 0.0.0.63 | 64 | 62 | 64 |
| /25 | 255.255.255.128 | 0.0.0.127 | 128 | 126 | 128 |
| /24 | 255.255.255.0 | 0.0.0.255 | 256 | 254 | 256 |
| /23 | 255.255.254.0 | 0.0.1.255 | 512 | 510 | 512 |
| /22 | 255.255.252.0 | 0.0.3.255 | 1,024 | 1,022 | 1,024 |
| /21 | 255.255.248.0 | 0.0.7.255 | 2,048 | 2,046 | 2,048 |
| /20 | 255.255.240.0 | 0.0.15.255 | 4,096 | 4,094 | 4,096 |
| /16 | 255.255.0.0 | 0.0.255.255 | 65,536 | 65,534 | 65,536 |
| /8 | 255.0.0.0 | 0.255.255.255 | 16,777,216 | 16,777,214 | 16,777,216 |

---

## Binary to Decimal Conversion

Understanding binary helps with subnetting:

### Last Octet Binary Values:

```
128  64  32  16   8   4   2   1
 |   |   |   |   |   |   |   |
 2^7 2^6 2^5 2^4 2^3 2^2 2^1 2^0
```

### Examples:

**192 in binary:**
```
128 + 64 = 192
 1   1   0   0   0   0   0   0 = 11000000
```

**240 in binary:**
```
128 + 64 + 32 + 16 = 240
 1   1   1   1   0   0   0   0 = 11110000
```

**255 in binary:**
```
128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
 1   1   1   1   1   1   1   1 = 11111111
```

---

## Step-by-Step Subnetting Process

### Quick Method:

1. **Identify the requirement**: How many subnets or hosts do you need?

2. **Calculate bits needed**:
   - For subnets: Find n where 2^n ≥ number of subnets needed
   - For hosts: Find h where 2^h - 2 ≥ number of hosts needed

3. **Determine new subnet mask**:
   - Original mask + borrowed bits = new mask
   - Example: /24 + 3 bits = /27

4. **Calculate block size**:
   - 256 - subnet mask value (in the interesting octet)

5. **List subnets**:
   - Start at network address (usually .0)
   - Add block size for each subsequent subnet
   - Continue until you reach the limit

---

## Practice Problems

### Problem 1:
**Given**: `10.0.0.0/8`  
**Required**: 100 subnets  
**Find**: New subnet mask, hosts per subnet

**Solution**:
1. Bits needed: 2^7 = 128 subnets (need 7 bits)
2. New mask: /8 + 7 = /15 (255.254.0.0)
3. Host bits: 32 - 15 = 17
4. Hosts per subnet: 2^17 - 2 = 131,070 usable hosts

---

### Problem 2:
**Given**: `172.16.0.0/16`  
**Required**: Subnet for 1000 hosts  
**Find**: Appropriate subnet mask

**Solution**:
1. Hosts needed: 1000 + 2 = 1002
2. Next power of 2: 2^10 = 1024 addresses (10 host bits)
3. Subnet mask: 32 - 10 = /22 (255.255.252.0)
4. Usable hosts: 1,022 (meets requirement)

---

## Common Subnetting Mistakes to Avoid

1. **Forgetting to subtract 2 for usable hosts**
   - Always remember: Network address and broadcast address can't be assigned to hosts

2. **Incorrect binary conversion**
   - Practice converting between binary and decimal

3. **Starting subnets at wrong address**
   - Always start at a multiple of your block size

4. **Not borrowing enough bits**
   - 2^n must be ≥ your requirement (not just equal)

5. **Confusing network address with first host**
   - Network address: All host bits = 0 (e.g., .0, .64, .128)
   - First host: Network address + 1 (e.g., .1, .65, .129)

---

## Real-World Application

### Example: Office Network Design

**Scenario**: Design a network for a small company:
- **Management**: 10 devices
- **Sales**: 25 devices
- **Engineering**: 50 devices
- **Guest Wi-Fi**: 100 devices
- **3 Router connections**: 2 addresses each

**Given network**: 192.168.0.0/24

**Solution using VLSM**:
1. Guest Wi-Fi: 192.168.0.0/25 (126 hosts) ✓
2. Engineering: 192.168.0.128/26 (62 hosts) ✓
3. Sales: 192.168.0.192/27 (30 hosts) ✓
4. Management: 192.168.0.224/28 (14 hosts) ✓
5. Router Link 1: 192.168.0.240/30 (2 hosts) ✓
6. Router Link 2: 192.168.0.244/30 (2 hosts) ✓
7. Router Link 3: 192.168.0.248/30 (2 hosts) ✓

**Benefits**:
- Separate broadcast domains reduce congestion
- Better security isolation between departments
- Easier troubleshooting
- Room for growth

---

## Conclusion

Subnetting is a fundamental networking skill that allows you to:
- ✅ Efficiently use IP address space
- ✅ Improve network performance and security
- ✅ Organize networks logically
- ✅ Prepare for networking certifications (CCNA, Network+)

**Key Takeaways**:
1. Always work in powers of 2
2. Practice binary-decimal conversion
3. Use VLSM for efficient address utilization
4. Start with largest subnets first in VLSM
5. Remember: Usable hosts = 2^h - 2

**Practice makes perfect!** The more subnetting problems you solve, the faster and more intuitive it becomes.
