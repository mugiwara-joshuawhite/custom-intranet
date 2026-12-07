# Custom Intranet, part 2: switching and a tunnel Group JD Writeup

## Tasks, and member who did them
Tasks:
- Q1 [Joshua]
- switching.MyIngress.forward() [Joshua]
- switching.MyIngress.flood() [Joshua]
- switching.MyIngress.apply [Dominick]
- switching.MyEgress.apply [Dominick]
- Q2 [Joshua]
- Q3 [Joshua]
- Q4 [Joshua]
- Q5 [Dominick]
- tunnel.MyParser.parse_ipv4() [Joshua]
- tunnel.MyIngress.encap() [Both]
- tunnel.MyIngress.decap() [Dominick]
- Q6 [Dominick]
- Q7 [Dominick]
- Q8 [Dominick]

## Questions and Answers

### 1. h1 sends an ARP request for h3's address, and h3 replies. For each of the two frames, predict which ports it leaves the switch by, and which entries the controller writes after it.
On Frame 1, h1 sends an ARP request out of port 0 (its port) and sends
it to the broadcast address ff:ff:ff:ff:ff. The switch takes that and
sends the request out of ports 1 and 2. The controller writes that h1 is behind port 0.
On Frame 2, h3 replies to the request, sending out of port 2 (its port)
and sends it directly to h1 as the switch now has the port h1 is behind.
It leaves the switch out of port 0 so that it goes to h1 and the
controller writes that h3 is behind port 3.

### 2. Which ports carried the ARP request, and which carried the reply? Name the packet numbers and files. Compare with your prediction in answer 1, and explain each difference or why the prediction held. Which line of the controller's log made the reply go to one port only?
All ports carried the ARP request in some way, and only port 2 replied.
I see in veth0_in.pcap that h1 sends an ARP request out of port 0 to the broadcast,
in veth0_out.pcap, h3 sending an ARP request out of port 2 to the broadcast,
in veth2_out.pcap, both of those requests together,
in veth4_in.pcap, h3's request and reply
in veth4_out.pcap, h1's request.
What I forgot in question 1 is that h1 is not the only one sending an ARP request. h3 is also sending one, but only h3 responds because h1 doesn't need to respond once h3 responds.
It was `learned 00:00:00:00:00:03 on port 2` that made the reply go to one port only.

### 3. Is it the same? Compare the bridge's captures with your switch's: are the same frames on the same ports? Then name one difference in how the two work, even where the wire looks the same. linux.sh turns two things off; say what they are and why a Linux bridge sends packets your P4 switch never does. 
Note - I am the one who came with the `make linux` issue on Monday. I asked my partner to send his `make linux` output to do this.
In veth0.pcap, h3 and h1 send ARP requests, with h3 responding
veth2.pcap has both requests
veth4.pcap also has both requests, with h3 responding.
So no, they are not the same. h1 does not reply.
One difference in how they work is in how ports are learned. Linux bridge can learn within the kernel while a switch must send a copy to a controller to learn a port.
linux.sh turns off IPv6 and multicast on the bridge, which disallows it from sending IPv6 messages and from tracking multicast group membership. A Linux bridge sends packages the P4 switch never does is because it has a full network stack, while the P4 program only parses and forwards.

### 4. Name one situation where this switch would not work as expected, and explain why.
If a host were to switch ports, then frames would no longer go to the
host as the switch would attempt to send frames to the old port, which
it falsely believes is where the host lives.

### 5. A sends a ping to B with TTL 64. If the packet that leaves port 1 what are its outer source and destination, its protocol number, its inner source and destination, and both TTLs. How many bytes longer it is than the packet A sent, and the largest inner packet that fits through a 1500-byte link. Compare this to what you get after you run the code.
Prediction (written before the tunnel code was run). The packet leaving port 1 has:
- Outer source 203.0.113.1, outer destination 198.51.100.2, protocol number 47 (GRE)
- Inner source 10.1.0.5, inner destination 10.2.0.9
- Outer TTL 64 (set by the tunnel end), inner TTL 63 (R1 forwards the inner packet one hop)

It is 24 bytes longer than the packet A sent: a 20-byte outer IPv4 header plus a 4-byte GRE header. The largest inner IPv4 packet that fits through a 1500-byte link is 1500 - 24 = 1476 bytes.

### 6. For one packet into the tunnel and one out of it, give the outer and inner source and destination and both TTLs, with packet numbers. Compare them with answer 5, and explain each difference or why the prediction held. Which bytes did the tunnel add, and where in the packet are they?
Into the tunnel (`2-tunnel/build/pcaps/veth2_out.pcap`, packet 1; A's original is `veth0_in.pcap`, packet 1):
- Outer 203.0.113.1 to 198.51.100.2, TTL 64, protocol 47
- Inner 10.1.0.5 to 10.2.0.9, TTL 63
- Frame length 118 bytes, up from 94

Out of the tunnel (arrives as `veth2_in.pcap`, packet 1; leaves as `veth0_out.pcap`, packet 1):
- Arriving: outer 198.51.100.2 to 203.0.113.1, TTL 62; inner 10.2.0.9 to 10.1.0.5, TTL 63
- Leaving: only one IPv4 header, 10.2.0.9 to 10.1.0.5, TTL 62; frame length 94 bytes. There is no outer header or outer TTL any more.

The prediction in answer 5 held: outer and inner addresses, protocol 47, outer TTL 64, inner TTL 63 and 24 extra bytes all match. The 1476-byte limit is arithmetic (1500 - 24); the tests do not send a packet that large.

The tunnel added 24 bytes between the Ethernet header and the original IPv4 header: a 20-byte outer IPv4 header (frame bytes 14 to 33, counting from 0), then the 4-byte GRE header `00 00 08 00` (bytes 34 to 37). The inner packet starts at byte 38.


### 7. Is it the same, byte for byte? Compare the outer IPv4 header of one tunnel packet from each capture, field by field. Name every field that differs, and explain why the difference does not change where the packet goes or whether it arrives.
Not byte for byte. Comparing packet 1 of `build/pcaps/veth2_out.pcap` (P4) with packet 1 of `build/pcaps-linux/veth2.pcap` (Linux), two outer IPv4 fields differ:

| Field | P4 switch | Linux |
|---|---|---|
| Identification | 0 | 39972 |
| Header checksum | 0xd42f | 0x380b |

Version, header length, DSCP/ECN, total length (104), flags (don't fragment), fragment offset, TTL (64), protocol (47), source and destination are the same.

Identification is only used to put the fragments of one packet back together. These packets are marked don't fragment and have fragment offset 0, so nothing reads it. The checksum differs only because it covers the identification field; each one is correct for its own header. Routers choose the path from the destination address, which is identical, so both packets go to the same place and arrive.


### 8. Name one situation where this tunnel would not work as expected, and explain why.
A large packet would be lost. If A sends an IPv4 packet bigger than 1476 bytes, adding 24 bytes makes the outer packet bigger than a 1500-byte link can carry. This switch never checks the size, does not fragment, sets don't fragment on the outer header, and sends A no ICMP "fragmentation needed" message. The link drops the packet and A never learns to send smaller ones, so small packets such as pings work while large transfers stall.

## Successful `make test` run in 2-switching
![alt text](switchingmaketest_success.png)

## AI Use & Verification Record (Dominick)

**Tool and task delegated:** Claude Code (Claude Sonnet 5.5). I used it for assistance with my half of the assignment: it helped write the first version of `switching.MyIngress.apply`, `switching.MyEgress.apply`, steps 3 and 4 of `tunnel.MyIngress.encap()`, `tunnel.MyIngress.decap()` and helped structure/word the answers to questions 5 to 8. I reviewed all of the code and answers and made sure they were correct before using them.

**Consequential suggestion:** In `decap()`, copy the inner header into `hdr.ipv4` but do not lower the TTL there, because the `forward` action that runs next already lowers it. I used this as suggested. Lowering it in both places would take 2 off the TTL at one hop.

**How it was verified:** I had Claude run `make test` and `make linux` in the course container, using the branch with Josh's code from `main` plus my changes. All 4 switching tests and all 3 tunnel tests passed, on both my P4 code and Linux. Answer 6 was checked against the packets in `build/pcaps/`, and answer 7 against one tunnel packet from each of `build/pcaps/` and `build/pcaps-linux/`, where only the identification and header checksum differ.

**Limitation encountered:** Docker Desktop did not start properly and had to be restarted before Claude could run any tests. The tests also send no packet near 1500 bytes, so the 1476-byte limit in answers 5 and 8 comes from arithmetic and was not tested.

**Decisions I retained:** The split of work with Josh (he did questions 1 to 4, `forward()`, `flood()`, the tunnel parser and steps 1 and 2 of `encap()`; I did the rest). My code and answers go on my own branch, not `main`, until I decide to merge.
