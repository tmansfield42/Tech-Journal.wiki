<html><body>
<!--StartFragment--><html><head></head><body><h1>Small Enterprise Class Lab in Packet Tracer</h1>
<h1>Lab Overview</h1>
<p>This lab will require me to design and build a small enterprise network in Packet Tracer for a small healthcare facility.</p>
<h1>Pre-Lab: Auto Save</h1>
<ol>
<li>Open Packet Tracer and go to - Options - Preferences - Miscellaneous</li>
<li>Set Auto File Backup Interval to 1 minute</li>
<li>Save your workspace as NET-330-Lab-5-1-name
<ul>
<li>Need to save the file before auto backup starts working</li>
</ul>
</li>
</ol>
<h1>Planning the IP Address &amp; Subnet Scheme</h1>
<p>Network: 10.14.0.0/8</p>
<ul>
<li>The network 10.14.0.0/8 has 16777214 hosts.</li>
<li>My subnets need 1200 hosts.</li>
</ul>

Name | Hosts Needed | Hosts Available | Unused hosts | Network Address | Slash | Mask | Usable Range | Broadcast | VLAN
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
Clinic | 300 | 510 | 210 | 10.14.0.0 | /23 | 255.255.254.0 | 10.14.0.1 - 10.14.1.254 | 10.14.1.255 | 100
Visitor | 300 | 510 | 210 | 10.14.2.0 | /23 | 255.255.254.0 | 10.14.2.1 - 10.14.3.254 | 10.14.3.255 | 200
Office | 300 | 510 | 210 | 10.14.4.0 | /23 | 255.255.254.0 | 10.14.4.1 - 10.14.5.254 | 10.14.5.255 | 300
Default (aka Admin) | 150 | 254 | 104 | 10.14.6.0 | /24 | 255.255.255.0 | 10.14.6.1 - 10.14.6.254 | 10.14.6.255 | 1
Counseling | 150 | 254 | 104 | 10.14.7.0 | /24 | 255.255.255.0 | 10.14.7.1 - 10.14.7.254 | 10.14.7.255 | 400


<h1>Design the Network</h1>
<p><em><strong>Create Border/Distribution, Core, and Edge boundaries</strong></em>:</p>
<ul>
<li>Use the line feature in Packet Tracer</li>
<li>Note: we will be using 1 Distribution area in this lab for simplicity, and the single Distribution Switch/Router is also the Border Router</li>
</ul>
<p><em><strong>Edge</strong></em>:</p>
<ul>
<li>North Wing switch, South Wing switch, and Counseling Center switch (South Wing)</li>
<li>Use 2960's switches</li>
</ul>
<p><em><strong>Core</strong></em>:</p>
<ul>
<li>North-Core, South-Core, and Data-Center-Core switches</li>
<li>Use 2960's switches</li>
<li>Add 2 servers to the core - one will be for DNS and one for DHCP</li>
</ul>
<p><em><strong>Border/Distribution</strong></em>:</p>
<ul>
<li>Hospital Router (Use 3560 Multilayer Switch)</li>
</ul>
<hr>
<img width="1091" height="647" alt="image" src="https://github.com/user-attachments/assets/3d4d8475-bc9f-4878-8823-661efe24e07b" />


<hr>
<h1>Configure the Network</h1>
<h2>Configure Hospital Router</h2>
<p>Add VLANs to router:</p>
<pre><code>enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling

</code></pre>
<p>Enable Routing:</p>
<pre><code>enable
configure terminal
ip routing
interface vlan 100
ip address 10.14.0.1 255.255.254.0
exit

ip routing
interface vlan 200
ip address 10.14.2.1 255.255.254.0
exit

ip routing
interface vlan 300
ip address 10.14.4.1 255.255.254.0
exit

ip routing
interface vlan 1
ip address 10.14.6.1 255.255.255.0
no shutdown
exit

ip routing
interface vlan 400
ip address 10.14.7.1 255.255.255.0
exit


</code></pre>
<p>Configure trunk ports to connect to core switches</p>
<pre><code>interface range FastEthernet 0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 400

</code></pre>
<p>Save configuration to startup</p>
<pre><code>exit
copy running-config startup-config

</code></pre>
<h2>Configure North-<em>Core</em> Switch (can copy to South Later)</h2>
<p>Add VLANS</p>
<pre><code>enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling

</code></pre>
<p>Configure trunk ports to connect router and edge switch</p>
<pre><code>enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 400

</code></pre>
<h2>Configure North Wing <em>Edge</em> Switch (can copy to South and Counseling later)</h2>
<p>Add VLANS</p>
<pre><code>enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling

</code></pre>
<p>Steps:</p>
<ul>
<li>Assign 6 ports to Clinic</li>
<li>Assign 4 ports to Visitor</li>
<li>Assign 6 ports to Office</li>
<li>No specification for Counseling and Default</li>
</ul>
<pre><code>enable
configure terminal
interface range FastEthernet0/2-7
switchport access vlan 100
exit

interface range FastEthernet0/8-11
switchport access vlan 200
exit

FastEthernet0/12-17
switchport access vlan 300
exit

FastEthernet0/18-20
switchport access vlan 400
exit

FastEthernet0/21-23
switchport access vlan 1
exit

</code></pre>
<p>Configure trunk port to connect core switch</p>
<pre><code>enable
configure terminal
interface FastEthernet0/1
switchport mode trunk
switchport trunk allowed vlan add 100
switchport trunk allowed vlan add 200
switchport trunk allowed vlan add 300
switchport trunk allowed vlan add 1
switchport trunk allowed vlan add 400

</code></pre>
<h2>Configure Data-Center-Core switch</h2>
<p>Only uses VLAN 1 (so minimal config required)
Connect Data-Center-Core to Router (Trunk not required on either side)</p>
<p>Add VLANS</p>
<pre><code>enable
configure terminal
vlan 100
name Clinic

vlan 200
name Visitor

vlan 300
name Office

vlan 400
name Counseling

</code></pre>
<h2>Configure DHCP Server</h2>
<p>The DHCP server configuration follows the same process documented in the DHCP Server in Packet Tracer lab.</p>
<p>Steps:</p>
<ul>
<li>Assign DHCP server proper address</li>
<li>Create DHCP pools for the client VLANs</li>
<li>Remember to turn DHCP Service "On" in the PT services window</li>
<li>Connect server to Data Center Core switch</li>
<li>To get DHCP working - don't forget "Helper"</li>
</ul>
<p>On Data Center Core Switch:</p>
<pre><code>interface range FastEthernet0/2-4
switchport access vlan 100

</code></pre>
<p>Rename the server to DHCP-01</p>
<ul>
<li>Go to the Services tab and enable DHCP
<ul>
<li>Services &gt; DHCP &gt; Service &gt; "On"</li>
</ul>
</li>
<li>Change the Start Address of serverPool to 100 in the last octet
<ul>
<li>serverPool is the Default Pool and cannot be removed.</li>
<li>I will use this pool for VLAN 1 Default/Admin.</li>
</ul>
</li>
</ul>
<blockquote>
<p><strong>Warning</strong>
Since the DHCP server is attached to a switch, it needs a default gateway and server IP address assigned to it.</p>
</blockquote>
<blockquote>
<p><strong>Note</strong>
Server IP address from your default VLAN: 10.14.6.2/24 | Gateway 10.14.6.1/24</p>
</blockquote>
<blockquote>
<p><strong>Warning</strong>
Make sure that the connection between the Data-Center-Core and the DHCP server is a trunk connection</p>
</blockquote>
<p>DHCP VLAN Pools
VLAN pools allow the DHCP to automatically assign IPs to machines according to their VLAN.</p>
<p>Create a Pool for each of the VLANS (besides VLAN 1)</p>
<ul>
<li>Default gateway is the router address for that VLAN</li>
<li>Leave DNS at 0.0.0.0</li>
<li>Start IP address -the first IP that you want to assign</li>
<li>Subnet Mask for that VLAN- get this correct!</li>
<li>Maximum Users - set this close to the requirements in your Subnet Table</li>
<li>TFTP leave at 0.0.0.0</li>
</ul>
<hr>

<img width="1015" height="739" alt="image" src="https://github.com/user-attachments/assets/a86c5775-e11c-46f8-bda3-ffeb88ecf51c" />

<hr>
<p>Helper Address on the Router:</p>
<pre><code>configure terminal
interface vlan 100
ip helper-address 10.14.6.2

interface vlan 200
ip helper-address 10.14.6.2

interface vlan 300
ip helper-address 10.14.6.2

interface vlan 400
ip helper-address 10.14.6.2

interface vlan 1
ip helper-address 10.14.6.2

</code></pre>
<h2>Configure Clients</h2>
<ul>
<li>You should now have DHCP working so it should be easy</li>
<li>Make sure connecting to the correct ports for the VLAN</li>
<li>Go into the configuration of the PCs and change the Gateway and IP Address from static to DHCP</li>
<li>All of the systems should be able to ping each other.</li>
</ul>
<h3>Deliverable: Screenshot of a PC with proper DHCP address (config page in PT)</h3>
<hr>

<img width="1117" height="381" alt="image" src="https://github.com/user-attachments/assets/34bb870e-e3e8-46dd-9c85-095d3ee07617" />


<hr>
<h3>Deliverable: Screenshot of PC's on different subnets pinging one another</h3>
<hr>

<img width="1113" height="712" alt="image" src="https://github.com/user-attachments/assets/e7812ba7-116d-483b-9713-fce7884cf67f" />


<hr>
<h3>Deliverable: North PC pinging South PC</h3>
<hr>

<img width="1116" height="689" alt="image" src="https://github.com/user-attachments/assets/161da2ec-8f1d-4809-b40b-715b82f20f90" />


<hr>
<h2>Configure DNS</h2>
<p>In Configurations of DNS Server:</p>
<ul>
<li>Change Hostname to DNS-01</li>
<li>Server IP: 10.14.6.3/24</li>
<li>Gateway: 10.14.6.1/24</li>
</ul>
<p>On Data Center Core Switch:</p>
<ul>
<li>Setup FastEthernet0/x as a trunk</li>
<li>Connect the DNS Server to that port on the Data Center Core Switch</li>
</ul>
<p>Go to the Services tab and enable DHCP</p>
<ul>
<li>Services &gt; DNS &gt; DNS Service &gt; "On"</li>
</ul>
<p>Setup A Records for the DNS and DHCP servers:</p>
<hr>

<img width="1068" height="456" alt="image" src="https://github.com/user-attachments/assets/ccf56892-82c8-49d4-8cb3-f744375d343a" />


<hr>
<p>Update DHCP server to assign DNS server to clients:</p>
<hr>

<img width="1099" height="712" alt="image" src="https://github.com/user-attachments/assets/e0d13ccd-ecf6-4d4d-bd77-87a67685cf46" />


<hr>
<h3>Deliverable</h3>
<p>Verify that clients can resolve server IP's</p>
<hr>

<img width="837" height="797" alt="image" src="https://github.com/user-attachments/assets/31053689-26ba-4f61-a4af-1218543a748c" />


<hr>
<h2>Bonus Activities</h2>
<p>1 &amp; 2. Finish South Wing &amp; Configuring Counseling Center Edge Switch and clients</p>
<hr>

<img width="606" height="529" alt="image" src="https://github.com/user-attachments/assets/fe8a9632-47c3-45a0-b6a1-34dd7023e508" />


<hr>
<ol start="3">
<li>Add additional servers to data center (web...) and configure DNS records</li>
</ol>
<hr>

<img width="1064" height="570" alt="image" src="https://github.com/user-attachments/assets/11fa7ac9-f54e-40d0-a508-20b7cbed6fee" />


<hr>
<h2>Final Workspace</h2>
<hr>

<img width="1114" height="639" alt="image" src="https://github.com/user-attachments/assets/d54065fc-2d61-4184-a1d9-444575169848" />


<hr></body></html><!--EndFragment-->
</body>
</html>