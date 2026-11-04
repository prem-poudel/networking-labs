# Lab: Static and Floating Static Route

**Status:** Completed

**Topology Diagram:**
![Floating static route topology](topology.png)


## Lab Summary
- I was able to configure and test static routes and floating static routes.
- I also tested what happens to traffic when the primary link goes down and how the default gateway affects the return path.
- I was able to restore connectivity without changing PC2's default gateway.
- ICMP redirect remains unverified and can be tested later in GNS3 or on a real device.

## Part 1: Primary Static Route (2026-10-26)

### What I did
- Placed the devices and connected them according to the topology.
- Assigned IP addresses, brought interfaces up, and configured static routes on the primary path.
- Verified connectivity using `ping` and `show ip route`.

### Takeaways
- Static routes must work in both directions. R1 needs a route to the network behind R2, and R2 needs a route back to the network behind R1. Without a return route, ping may fail.
- PCs need the correct default gateway to reach other networks.

## Part 2: Floating Static Route (2026-10-28)

### What I did
- Configured a floating static route on R1 through R3 with a higher administrative distance than the primary route through R2.
- Verified that the floating route did not appear in the routing table while the primary route was available.
- Configured a floating static route on R2 through R3 with a higher administrative distance than the primary route through R1.
- Tested connectivity after the primary R1–R2 link went down.

### Takeaways

#### Approach 1: Change PC2's default gateway to R3

When the primary R1–R2 link went down, packets from PC1 reached PC2 through the backup path. However, reply packets from PC2 could not reach PC1 because PC2's default gateway was R2, which did not have a working route back to PC1.

To fix this, I temporarily changed PC2's default gateway to R3.

**Normal state (R1–R2 is UP)**

Traffic was asymmetric:

- Outbound: PC1 → R1 → R2 → Switch0 → PC2
- Inbound: PC2 → Switch0 → R3 → R1 → PC1

**Failure state (R1–R2 is DOWN)**

Traffic followed the backup path in both directions:

- Outbound: PC1 → R1 → R3 → Switch0 → PC2
- Inbound: PC2 → Switch0 → R3 → R1 → PC1

This approach restored connectivity between PC1 and PC2. However, it required changing PC2's default gateway.

#### Approach 2: Configure a floating static route on R2

I wanted to test failover without changing PC2's default gateway.

I changed PC2's default gateway back to R2 and configured a floating static route on R2 through R3, with a higher administrative distance than the primary route through R1.

**Normal state (R1–R2 is UP)**

Traffic was symmetric:

- Outbound: PC1 → R1 → R2 → Switch0 → PC2
- Inbound: PC2 → Switch0 → R2 → R1 → PC1

**Failure state (R1–R2 is DOWN)**

Outbound traffic from PC1 followed the backup path:

- PC1 → R1 → R3 → Switch0 → PC2

For inbound traffic:

1. PC2 sends the packet to its default gateway, R2, through Switch0.
2. R2 can no longer use its primary route through R1, so it uses the floating static route through R3.
3. R2 sends the packet back through Switch0 toward R3.
4. Switch0 forwards the packet to R3, which sends it to R1 and then PC1.

The return path was:

- PC2 → Switch0 → R2 → Switch0 → R3 → R1 → PC1

This approach also restored connectivity without changing PC2's default gateway.

**My observation:** The second approach felt more relevant to my understanding of routing. PC2 continued using R2 as its default gateway, and R2 used the floating static route to forward traffic through R3 when the primary path failed.

However, the return path was asymmetric during failover because the packet went from R2 back to the same switch before reaching R3.

### Tool finding: ICMP redirect

During failover, R2 forwards the packet back through Switch0 toward R3 because its floating static route uses R3 as the next hop.

I believe R2 may send an ICMP redirect because the packet arrives and leaves through the same interface, and R3 is a better next hop for PC2.

However, I could not verify this in Packet Tracer. In Simulation mode, I could see ICMP traffic, but opening the PDU did not show the redirect message I expected.

Gemini and GPT suggested that ICMP redirects may be visible on actual Cisco devices. However, I have not tested this on a real device or in GNS3, so I cannot confirm it yet.

### Final conclusion

I was able to configure and test static routes and floating static routes. I also tested what happens to traffic when the primary link goes down and how the default gateway affects the return path.

The second approach restored connectivity without changing PC2's default gateway.

ICMP redirect remains unverified and can be tested later in GNS3 or on a real device.