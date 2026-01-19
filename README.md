<p align="center">
<img src="https://i.imgur.com/pU5A58S.png" alt="Microsoft Active Directory Logo"/>
</p>

<h1>Active Directory – Building an Intuition for DNS</h1>
This tutorial aims to demonstrates the basics of DNS setup in Active Directory.<br />



<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines / Compute)
- Remote Desktop Protocol (RDP)
- Active Directory Domain Services (AD DS)
- DNS Manager

<h2>Operating Systems Used </h2>

- Windows Server 2022 Datacenter (Domain Controller – DC-1)
- Windows 10 Pro (Client – Client-1)


<h2>List of Prerequisites</h2>

- Ensure that both <b>DC-1</b> and <b>Client-1</b> are powered on in the Azure Portal.
- Log into <b>DC-1</b> as the domain admin account: <b>mydomain.com\jane_admin</b>.
- Log into <b>Client-1</b> as an administrator: <b>mydomain\jane_admin</b>.
- This lab builds on earlier configurations where <b>DC-1</b> is already set up as the <b>Domain Controller</b>.


<h2>Pinging Exercise</h2>


- Log into <b>Client-1</b> and attempt to ping the hostname <b>mainframe</b>. You will notice that the ping fails.
- Next, run:

```powershell
nslookup mainframe
```

- Confirm that it also fails because no DNS record exists.
- Switch to <b>DC-1</b> and create a <b>DNS A-record</b> for <b>mainframe</b>, pointing it to <b>DC-1’s private IP address</b>.
- Return to <b>Client-1</b> and try pinging <b>mainframe</b> again—you should now see a successful reply.

Client-1 ping attempt failing for “mainframe”.

<img width="975" height="140" alt="image" src="https://github.com/user-attachments/assets/7a544a17-7747-4a8b-8e03-8c0fb69a8a95" />


DNS Manager on DC-1 creating an A-record for “mainframe”.

<img width="975" height="243" alt="image" src="https://github.com/user-attachments/assets/7c66ba83-c46b-4f65-9a50-84e9e56c0998" />

Successful ping to “mainframe” from Client-1 after record creation.

<img width="975" height="377" alt="image" src="https://github.com/user-attachments/assets/47a104c4-9500-46b5-840f-1bc1cccdc052" />

<img width="975" height="420" alt="image" src="https://github.com/user-attachments/assets/3b475d9f-1866-4b7d-80a0-c098e72f26f1" />



<h2>Local DNS Cache Exercise</h2>

- On <b>DC-1</b>, modify the <b>mainframe</b> A-record so that it points to <b>8.8.8.8</b> instead of <b>DC-1’s IP</b>.
- On <b>Client-1</b>, ping <b>mainframe</b> again. You will observe that it still resolves to the old address because the DNS response is cached locally.
- View the cached record:

```powershell
ipconfig /displaydns
```

- Clear the cache:

```powershell
ipconfig /flushdns
```

- Confirm the cache is empty by running:

```powershell
ipconfig /displaydns
```
- Finally, ping <b>mainframe</b> once more and observe that the new record (<b>8.8.8.8</b>) is now being used.

  <img width="975" height="668" alt="image" src="https://github.com/user-attachments/assets/51cca0e8-06f2-4a90-a1c0-c2756db64695" />

  <h2>CNAME Record Exercise</h2>

- Go back to <b>DC-1</b> and create a <b>CNAME record</b> in <b>DNS Manager</b>.
- Configure it so that the hostname <b>search</b> points to <b>www.google.com</b>.

  <img width="623" height="743" alt="image" src="https://github.com/user-attachments/assets/b2b2edc9-acbe-46a5-aceb-482a73ec51ed" />

- On <b>Client-1</b>, attempt to ping <b>search</b>. The result should show that the CNAME record is working and resolving properly.
- To confirm further, run:

```powershell
nslookup search
```

- Observe the CNAME resolution to <b>www.google.com</b>.

<img width="975" height="625" alt="image" src="https://github.com/user-attachments/assets/31a862ff-2b4b-442a-9447-8877bd45fc80" />

-  Client-1 nslookup result showing the CNAME mapping.

  <img width="739" height="509" alt="image" src="https://github.com/user-attachments/assets/365ead67-af29-4641-bb3a-f259da82af93" />




  

  







