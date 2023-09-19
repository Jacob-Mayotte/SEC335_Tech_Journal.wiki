### Goal of assignment: 

Use wireshark to see DNS using TCP & UDP 

#### Tools Used: 
* nslookup
* wireshark
* nmap

#### Deliverables: 
1. Figure out how to run nmap against 10.0.5.22 in such a way that both tcp/53 and udp/53 are checked: 

`sudo nmap 10.0.5.22 -p 53 -sT -sU -sV`

* `sudo nmap 10.0.5.22` // scan this address
* See [Nmap manual ](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Nmap-Manual-%E2%80%90-JM) for explanation of flags

2. Run nslookup against 10.0.5.21 using the dns server 10.0.5.22

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/da68d2c8-36c2-4402-90e1-a2ec24d8be19)

* [Source](https://wiki.wireshark.org/CaptureFilters)

3. coax nslookup to use tcp and repeat lookup: 

`nslookup -vC 10.0.5.21 10.0.5.22` 

* Used nmap flags here that are defined in manual

4. Repeat zone transfer from activity 3.1. Follow TCP stream: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/f7c894dc-a6e0-44c6-8c2b-881a12823040)

#### Trials & Tribulations: 
N/A
#### Sources: 

*https://wiki.wireshark.org/CaptureFilters