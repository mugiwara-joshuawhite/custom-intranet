# Custom Intranet, part 2: switching and a tunnel Group JD Writeup

## Tasks, and member who did them
Tasks:
- Q1 [Joshua]
- switching.MyIngress.forward() [Joshua]
- switching.MyIngress.flood() [Joshua]
- switching.MyIngress.apply []
- switching.MyEgress.apply []
- Q2 [Joshua]
- Q3 [Joshua]
- Q4 [Joshua]
- Q5 []
- tunnel.MyParser.parse_ipv4() [Joshua]
- tunnel.MyIngress.encap() [Both]
- tunnel.MyIngress.decap() []
- Q6 []
- Q7 []
- Q8 []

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
\<Joshua will answer this when Dominick finishes his work>

### 3. Is it the same? Compare the bridge's captures with your switch's: are the same frames on the same ports? Then name one difference in how the two work, even where the wire looks the same. linux.sh turns two things off; say what they are and why a Linux bridge sends packets your P4 switch never does. 
\<Joshua will answer this when Dominick finishes his work>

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

### 7. Is it the same, byte for byte? Compare the outer IPv4 header of one tunnel packet from each capture, field by field. Name every field that differs, and explain why the difference does not change where the packet goes or whether it arrives.

### 8. Name one situation where this tunnel would not work as expected, and explain why.