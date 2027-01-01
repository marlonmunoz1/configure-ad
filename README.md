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

- Windows Server 2022
- Windows 11 (25H2)

<h2>High-Level Deployment and Configuration Steps</h2>

- Setup Virtual Machines and prepare Active Directory Infrastructure
- Step 2
- Step 3
- Step 4

<h2>Deployment and Configuration Steps- Part 1</h2>

<h3>Step 1: In Microsoft Azure create a Resource Group</h3><br>
<img width="382" height="197" alt="login azure create resource group" src="https://github.com/user-attachments/assets/113fdd89-b48f-41c9-b47e-b03486c4b9ab" /><br><br>

<h3>Step 2: Now in Azure create a Virtual Network.</h3>
<p>*Make sure region is same as Resource Group.</p><br>
<img width="205" height="166" alt="search vnet" src="https://github.com/user-attachments/assets/b2fc40b1-1bc3-4537-9aa4-e97bfa91eb09" /><br><br>

<h3>Step 3: Create a Domain Controller Virtual Machine named "dc-1".</h3>

<p>*Add to Resourc Group made previously and set as same region.</p>
<p>*For image on VM select Windows Server Datacenter Azure Edition x64.</p>
<p>*Select a size that is at least 2 vcpus.</p>
<p>*Create user and password for dc-1.</p><br>
<img width="787" height="235" alt="windows server azure with 2vcpus" src="https://github.com/user-attachments/assets/dcf36364-eba1-405d-b1b9-16d5eb3b9c49" /><br><br>

<h3>Step 4: After Domain Controller VM creation, set private IP of VM to static ("dc-1" -> Network -> Network Settings -> Network Interface -> ipconfig1 -> Allocation -> Static).</h3><br>
<img width="560" height="209" alt="private ip set to static" src="https://github.com/user-attachments/assets/6cd909ae-8f8a-4fcc-a411-794d925cadf6" /><br><br>


<h3></h3>







<br />
