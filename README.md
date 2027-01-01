<p align="center">
<img src="https://i.imgur.com/Ua7udoS.png" alt="Traffic Examination"/>
</p>

<h1>Network Security Groups (NSGs) and Inspecting Traffic Between Azure Virtual Machines</h1>
In this tutorial, we observe various network traffic to and from Azure Virtual Machines with Wireshark as well as experiment with Network Security Groups. <br />

> **About the images:** these are example illustrations, not screenshots. Names, IP addresses and output are sample values.

<h2>Slideshow</h2>

- ### [Azure Virtual Machines, Wireshark, and Network Security Groups (PDF)](slideshow.pdf)

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute, Virtual Network, Network Security Groups)
- Remote Desktop
- Command-Line Tools (PowerShell, Bash)
- Network Protocols (ICMP, SSH, DHCP, DNS, RDP)
- Wireshark (Protocol Analyzer)

<h2>Operating Systems Used</h2>

- Windows 10 Pro
- Ubuntu Server 22.04

<h2>High-Level Steps</h2>

- Step 1: Create a resource group, a virtual network, and two VMs (Windows and Ubuntu)
- Step 2: Connect with Remote Desktop, install Wireshark, and observe ICMP (ping) traffic
- Step 3: Block and restore ping with a Network Security Group rule
- Step 4: Observe SSH, DHCP, DNS, and RDP traffic
- Step 5: Delete the resource group to stop charges

<h2>Protocol Quick Reference</h2>

| Protocol | Port | Wireshark filter | How to generate traffic |
|---|---|---|---|
| ICMP | none | `icmp` | `ping 10.0.0.5` |
| SSH | TCP 22 | `ssh` or `tcp.port == 22` | `ssh labuser@10.0.0.5` |
| DHCP | UDP 67, 68 | `dhcp` | `ipconfig /renew` |
| DNS | UDP/TCP 53 | `dns` | `nslookup disney.com` |
| RDP | TCP 3389 | `tcp.port == 3389` | Stay connected to the VM |

<h2>Actions and Observations</h2>

<h3>Build the environment</h3>

<p>
<img src="images/01-overview.png" width="80%" alt="Example illustration: What gets built"/>
</p>

**1. What gets built.** A Windows VM and an Ubuntu VM sit on the same virtual network and subnet, so they can talk over private IP addresses. Each network interface has a network security group (NSG), which is Azure's packet-filtering firewall. Wireshark runs on the Windows VM and shows the traffic entering and leaving it.

<br />

<p>
<img src="images/02-resource-group.png" width="80%" alt="Example illustration: Create the resource group"/>
</p>

**2. Create the resource group.** Everything in the lab goes in one resource group. Keep all resources in one region: a VM can only join a virtual network in its own region.

<br />

<p>
<img src="images/03-windows-vm.png" width="80%" alt="Example illustration: Create the Windows VM and network"/>
</p>

**3. Create the Windows VM and network.** The new virtual network and subnet are defined on the Networking tab. Check the image before creating, since the default may be Linux, and tick the Windows licensing confirmation. Two vCPUs keep the desktop responsive. If Windows 10 is no longer offered, a Windows 11 image works for the same steps.

<br />

<p>
<img src="images/04-linux-vm.png" width="80%" alt="Example illustration: Create the Ubuntu VM on the same network"/>
</p>

**4. Create the Ubuntu VM on the same network.** If Lab2-VNet is missing from the list, check that the region matches, then refresh the portal page. Password sign-in keeps the lab simple; SSH keys are the better choice for real systems.

<br />

<p>
<img src="images/05-verify-subnet.png" width="80%" alt="Example illustration: Confirm both VMs share a subnet"/>
</p>

**5. Confirm both VMs share a subnet.** Each VM's overview page lists its network, subnet and private IP. Write down the Linux VM's private IP for the next steps. To pause here and save money, stop both VMs from the portal so their compute is deallocated.

<br />

<h3>Connect and observe ICMP</h3>

<p>
<img src="images/06-rdp-connect.png" width="80%" alt="Example illustration: Connect with Remote Desktop"/>
</p>

**6. Connect with Remote Desktop.** On Windows, run `mstsc`. On a Mac, install Microsoft's remote desktop app from the App Store. If Windows suggests your own account, choose *More choices*, then *Use a different account*. A forgotten password can be reset from the VM's Help section in the portal.

<br />

<p>
<img src="images/07-icmp-ping.png" width="80%" alt="Example illustration: Ping the Linux VM and watch ICMP"/>
</p>

**7. Ping the Linux VM and watch ICMP.** Install Wireshark with Npcap, capture on the Ethernet adapter, and filter for `icmp`. Expanding a packet shows the MAC addresses (layer 2), the IP addresses (layer 3) and the ping's filler payload. Azure's virtual network handles delivery, so the destination MAC may be a virtual Azure address and not the Linux VM's own.

<br />

<p>
<img src="images/08-ping-public.png" width="80%" alt="Example illustration: Ping a public website"/>
</p>

**8. Ping a public website.** The name is resolved to an IP address first, and then the ICMP exchange looks just like the private one. The public address shown is a documentation placeholder.

<br />

<h3>Control traffic with a Network Security Group</h3>

<p>
<img src="images/09-nsg-deny.png" width="80%" alt="Example illustration: Block ping with a firewall rule"/>
</p>

**9. Block ping with a firewall rule.** Start a continuous ping with `ping 10.0.0.5 -t`, then add this rule to the Linux VM's NSG. By default, NSGs allow traffic inside the virtual network at priority 65000. A deny rule at 290 is evaluated before that. ICMP has no ports, so the port field is `*`.

<br />

<p>
<img src="images/10-nsg-effect.png" width="80%" alt="Example illustration: See the block, then restore access"/>
</p>

**10. See the block, then restore access.** After a short delay the rule takes effect: PowerShell reports timeouts and Wireshark shows only requests. Deleting the rule brings the replies back. Press Ctrl+C to stop the ping.

<br />

<h3>Observe SSH, DHCP, DNS and RDP</h3>

<p>
<img src="images/11-ssh.png" width="80%" alt="Example illustration: Open an SSH session"/>
</p>

**11. Open an SSH session.** SSH uses TCP port 22. The Windows side picks a random high source port, and replies swap the two ports. Wireshark shows that packets were sent but not what was typed. Telnet would expose the same keystrokes as plain text.

<br />

<p>
<img src="images/12-dhcp.png" width="80%" alt="Example illustration: Renew the IP address with DHCP"/>
</p>

**12. Renew the IP address with DHCP.** `ipconfig /renew` alone usually shows only the request and acknowledgement. **Do not run `/release` by itself over Remote Desktop**: it drops your connection, and you may need to restart the VM from the portal. Putting both commands in one script lets the VM recover by itself. DHCP uses UDP port 67 on the server and 68 on the client.

<br />

<p>
<img src="images/13-dns.png" width="80%" alt="Example illustration: Look up names with DNS"/>
</p>

**13. Look up names with DNS.** `nslookup` sends a query to the VM's configured DNS server, which is Azure's by default. Repeat it with google.com. Most lookups use UDP port 53, and TCP 53 handles large responses and zone transfers. The answer shown is a documentation placeholder.

<br />

<p>
<img src="images/14-rdp-traffic.png" width="80%" alt="Example illustration: Watch Remote Desktop traffic"/>
</p>

**14. Watch Remote Desktop traffic.** Unlike SSH, which is mostly quiet until you type, RDP continuously sends screen updates and input. Use `tcp.port == 3389` as the filter, because the session is encrypted and a plain `rdp` filter may show nothing.

<br />

<p>
<img src="images/15-cleanup.png" width="80%" alt="Example illustration: Clean up"/>
</p>

**15. Clean up.** Close Remote Desktop, delete the resource group, then refresh the list until it is gone. If Azure created a `NetworkWatcherRG` group for this lab and nothing else uses it, that can go too.

<br />

<h2>Credit</h2>

Based on a lab exercise from the CourseCareers Information Technology course. The step explanations and slide illustrations are original.
