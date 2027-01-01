<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>On-premises Active Directory Deployed in the Cloud (Azure)</h1>
This tutorial outlines the implementation of on-premises Active Directory within Azure Virtual Machines.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Active Directory Domain Services
- PowerShell

<h2>Operating Systems Used </h2>

- Windows Server 2025
- Windows 11 (25H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Setup Virtual Machines and prepare Active Directory Infrastructure
- Step 2
- Step 3
- Step 4

<h2>Deployment and Configuration Steps - Part 1</h2>

<h3>Step 1: In Microsoft Azure create a Resource Group</h3><br>
<img width="382" height="197" alt="login azure create resource group" src="https://github.com/user-attachments/assets/113fdd89-b48f-41c9-b47e-b03486c4b9ab" /><br><br>

<h3>Step 2: Now in Azure create a Virtual Network named "AD-Vnet".</h3>
<p>*Make sure region is same as Resource Group.</p><br>
<img width="205" height="166" alt="search vnet" src="https://github.com/user-attachments/assets/b2fc40b1-1bc3-4537-9aa4-e97bfa91eb09" /><br><br>

<h3>Step 3: Create a Domain Controller Virtual Machine named "dc-1".</h3>

<p>*Add to same Virtual Network and Resource Group made previously with same region.</p>
<p>*For image on VM select Windows Server Datacenter Azure Edition x64.</p>
<p>*Select a size that is at least 2 vcpus.</p>
<p>*Create user and password for dc-1.</p><br>
<img width="787" height="235" alt="windows server azure with 2vcpus" src="https://github.com/user-attachments/assets/dcf36364-eba1-405d-b1b9-16d5eb3b9c49" /><br><br>

<h3>Step 4: After Domain Controller VM creation, set private IP of VM to static ("dc-1" -> Network -> Network Settings -> Network Interface -> ipconfig1 -> Allocation -> Static).</h3><br>
<img width="560" height="209" alt="private ip set to static" src="https://github.com/user-attachments/assets/6cd909ae-8f8a-4fcc-a411-794d925cadf6" /><br><br>


<h3>Step 5: Connect to "dc-1" VM via Remote Desktop Connection using its public IP Address.</h3>
<p>*If everything done successfully, upon login you should see Server Manager pop up on screen.</p><br>
<img width="891" height="493" alt="server manager pop up after rdp" src="https://github.com/user-attachments/assets/73350331-6041-422e-88a0-48270a677cb1" /><br><br>

<h3>Step 6: Disable Firewall on VM.</h3><br>

<p>A - On home screen right click the windows logo and click "Run".</p><br>
<img width="641" height="665" alt="right click windows and click run" src="https://github.com/user-attachments/assets/3f6bfb8a-30a0-42a6-acf9-91267852f1fb" /><br><br>


<p>B - Run "wf.msc"</p><br>
<img width="406" height="224" alt="now run wf msc" src="https://github.com/user-attachments/assets/92818a9b-beb4-4599-af16-0c6c25612bd1" /><br><br>

<p>C - In "Windows Defender Firewall Properties" turn off all Firewalls except in IPsec settings(just for lab purposes to test connectivity between VMs).</p><br>
<img width="395" height="221" alt="all three fw off" src="https://github.com/user-attachments/assets/566f44f1-827d-4b7b-9f08-0f027b325fef" /><br><br>

<h3>Step 7: Create Client Virtual Machine named "client-1".</h3><br>

<p>*Set same region, Virtual Network, and Resource Group as "dc-1" VM.</p>
<p>*Select Windows 11 Pro image and a size of at least 2 vcpus.</p>
<p>*Create user and password for "client-1".</p><br>
<img width="760" height="91" alt="windows 11 pro image" src="https://github.com/user-attachments/assets/65eb0885-7e48-44bd-92c1-66bec8e39c7a" /><br><br>

<h3>Step 8: Set "client-1" VM DNS settings to "dc-1" VM private IP ("client-1" -> Network -> Network Settings -> Network Interface -> Settings -> DNS Servers -> Set Custom DNS Server to "dc-1" private IP).</h3><br>
<img width="956" height="226" alt="change dns client-1" src="https://github.com/user-attachments/assets/04ef6bfc-415c-466e-8fcd-434a7a8ce46b" /><br><br>

<h3>Step 9: Now restart "client-1" VM.</h3><br>
<img width="412" height="264" alt="restart client 1vm" src="https://github.com/user-attachments/assets/ad1f6f26-14bf-4def-af13-59d1bc36ce49" /><br><br>

<h3>Step 10: Login to "client-1" VM via Remote Desktop Connection using "client-1" public IP.</h3><br>

<h3>Step 11: Open PowerShell and run "ping (dc-1 private IP)" and verify connection.</h3><br>
<img width="788" height="455" alt="ping dc-1 private ip" src="https://github.com/user-attachments/assets/31281b30-2870-462f-be7e-f9d8cca0d5a7" /><br><br>

<h3>Step 12: In PowerShell, run "ipconfig /all" and verify the DNS settings show dc-1's private IP.</h3><br>
<img width="418" height="19" alt="ip config all" src="https://github.com/user-attachments/assets/2676934a-a0a7-4bab-b943-edf9a1640fb3" /><br><br><br><br>

<h2>------------------------------------------------------------------------</h2>

<h2>Deployment and Configuration Steps - Part 2</h2>














<br />
