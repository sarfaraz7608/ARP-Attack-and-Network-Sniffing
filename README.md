# ARP-Attack-and-Network-Sniffing
# Explore Network Sniffing and ARP Attacks

# AIM:

To explore network sniffing and ARP Attacks

## STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:


### Step 3:
Open terminal and try execute some kali linux commands

## ARP Attacks:  
ARP spoofing: A hacker sends fake ARP packets that link an attacker's MAC address with an IP of a computer already on the LAN. 
Boot kali and Windows7 virtual machines.

In windows 7 give the command arp -a
### OUTPUT:
<img width="1893" height="831" alt="img1" src="https://github.com/user-attachments/assets/18c6e48d-7766-4fdb-805e-2a2a55fb1e47" />


From kali linux issue the command :
```
sudo arpspoof -i eth0 -t <target system> <gateway>
```
### OUTPUT:
<img width="1734" height="408" alt="img2" src="https://github.com/user-attachments/assets/c783af1c-80b1-4d50-85c4-49156132f716" />
<img width="1412" height="1114" alt="img3" src="https://github.com/user-attachments/assets/50a0c4b6-d8c7-4c2e-9aee-e384518ae4f7" />


## dsniff:

In Metasploit open the ftp console as below. Also you can try other ftp websites ftp.vim.org
### OUTPUT:
<img width="1368" height="1149" alt="img4" src="https://github.com/user-attachments/assets/03413fdb-b290-4b27-a6a1-225a58d8bf6d" />



In Kali issue the following commands:
```
sudo dsnifff
```
### OUTPUT:
<img width="1652" height="952" alt="img5" src="https://github.com/user-attachments/assets/bff9da52-22af-460a-89a2-785819e28230" />


Invoke the wireshark and examine the various menus and controls of the tool:
### OUTPUT:
<img width="1747" height="900" alt="img6" src="https://github.com/user-attachments/assets/42ccbcfc-fcc3-43cd-a939-2a50d553a112" />


## RESULT:
The kali linux tools for ARP Attack and Network Sniffing were identified successfully
