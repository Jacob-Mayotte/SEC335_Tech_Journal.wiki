### Goal of assignment: 

You've been given a windows host, turn it on and it will get an IP address on SEC335-WAN in the same range (10.0.17.0/24) as your kali box.  Turn it on.

#### Tools Used: 

* Nmap
* RDP

#### Trials & Tribulations: 
Deliverable 1 was fortunately straightforward, after tinkering with Wireshark's gui I was able to figure out that the green check mark explains the different capture filters. 

Deliverable 2 was as well straightforward, just configure RDP on Windows and rip an nmap scan from kali, target windows machine. Command used here: 
`sudo nmap 10.0.17.99 -p 3389` // port for RDP 

Deliverable 3 was a tiny hiccup. Remmina naturally was not installed, so I had to research how to it. I fortunately found this [Source](https://installati.one/install-remmina-kalilinux/)and followed it. I then installed Remmina and was able to complete the deliverable. 

`sudo apt-get -y install remmina`

Deliverable 4 was just extending off a previous command: `sudo nmap 10.0.17.99 -p 3389` --> `sudo nmap 10.0.17.99 -p 3389 -sV`

Deliverable 5 was explained. 

Deliverable 6 just involved using the previous command and slightly adding to it: `sudo nmap -p 1-6000 10.0.17.99`

Deliverable 7 was a repeat of last step with slight changed to advanced sharing to the windows box. 

Deliverable 8 involved application of what was taught earlier in the past lab/activities and the -sV tag. Command: `sudo nmap -sV -p 135,139,445,3389 10.0.17.99`

Deliverable 9 is just building off of what was just done: `sudo nmap -A -p 135,139,445,3389 10.0.17.99 -sV`


This lab was pretty straightforward and required some additional research into the Nmap tags but that easy due to the excellent documentation for Nmap scans. Please find the manual and other sources below. 

#### Sources: 
* https://installati.one/install-remmina-kalilinux/
* https://nmap.org/book/nse-usage.html
* https://nmap.org/book/man-host-discovery.html