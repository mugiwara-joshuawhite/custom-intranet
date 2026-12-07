# Custom Intranet, final option: controller and ECMP Group JD Writeup

## Tasks, and member who did them
Controller.Q1
Controller.Q2
routing.next_hops()
Controller.Q3
ECMP.Q1
ECMP.Q2
ECMP.Q3
ecmp.MyParser.start
ecmp.MyIngress.set_ecmp_select()
ecmp.MyIngress.set_nhop()
ecmp.MyIngress.apply
ecmp.MyDeparser.apply

## Questions and Answers - Controller
### 1. Show your predicted tables. After steps 4 and 5, add the tables you compare them with in this same answer: your routing.py output and the integration-check summary. Annotate which h3 rows changed after the cut and explain a mismatch or justify why a prediction held. A table of computed routes is evidence about the computation, not proof that the entries were installed or packets forwarded.

### 2. Compare distance vector, link state and your controller: what information does each have, who computes routes, how does a failure become known, and who installs forwarding entries? Point to the input that tells your controller a link is down.

### 3. What does the failure check establish, and what does it not establish about detection or interruption during table replacement? For a new triangle with link costs A-B = 1, B-C = 1 and A-C = 9, would hop-count BFS choose the least-cost path from A to C? Explain which assumption changed and which algorithm would fit. This is written transfer reasoning, not a requirement to implement weighted routing.

## Questions and Answers - ECMP
### 1. Predict whether 1, 4 and 16 flows will use one or both spines, whether an exact 50/50 split is guaranteed, and what one flow can gain from two paths. Give your reasons. After steps 5 and 6, add the check summary and packet-counter differences for those three flow counts from your own runs, comparing each with its prediction. Explain the observed split without treating equal flow counts, equal packets, equal bytes and equal throughput as the same claim.

### 2. Which fields identify a flow here, and why does one flow stay on one path? Connect per-packet spreading over paths with different delays to TCP's cumulative acknowledgments and possible spurious retransmissions. Is keeping one flow on one path a guarantee of equal bandwidth between flows?

### 3. Name one situation where this would not work as expected, and explain why, using what the network does. Then consider two equal-cost paths where one carries a 10 GB flow and the other several 10 MB flows: can a balanced count of flows still produce an uneven byte load? Explain one limitation of using BMv2 measurements to make claims about hardware performance. The size example is written transfer reasoning, not a new traffic-volume experiment.