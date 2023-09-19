### Goal of assignment: 

DNS can be a treasure trove of information for penetration testers.  Hostnames, naming conventions, hierarchical namespaces and of course IP resolution can focus your attack efforts.  A misconfigured DNS server can also provide a great deal of information. In lab 2.1 we used a technique to port scan using bash.  With a partner, revise your code to repeat this scan against 10.0.5.0/24, targeting the TCP port associated with DNS.  Pass a network prefix like (10.0.5) and a port (53) and scan from .1 through .254 on the network for DNS.

#### Tools Used: 
* bash scripting
* Nmap
* git


#### Deliverables: 
1. [Script](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/blob/main/Week03/homework/portscanner2.sh)

2. To configure my class directory I used the following: 
```
mkdir   SEC335
cd SEC335
mkdir  -p  Week{01..15}/{class,homework}
touch  Week{01..15}/{class,homework}/.initialfile
```

I then had to configure my ssh key which was easy following Devin's video 

IMPORTANT COMMANDS FOR PUSHING TO GITHUB: 

```
git add . //  used in Git to stage (prepare) all the changes in the current working directory
git commit -m "" // used to create a new commit with a commit message
git push // used to push changes to github.com 
```

3. [Script used](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/blob/main/Week03/homework/dns-resolver.sh) 
* I approached this script with the idea of commenting it out step by step. This approach REALLY helped. 

Forgot to add a comment to this line: `nslookup $ipaddr $dnsserver 2>&1 | grep "name"` // uses nslookup to perform a DNS lookup on our set ip addr & dns server, 2>&1 is a redirection, it redirects the standard error stream to the standardoutput stream, shout out to sec320! 

4. Straight forward screenshot adter using git commands

5. `sudo nmap -Pn --open -p 53 10.0.5.0/24 -oG dns-servers2.txt`
* For all nmap commands see my built out homemade nmap manual: [Man](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Nmap-Manual-%E2%80%90-JM)
* `--open` instructs Nmap to report only on hosts that have atleast on open port : [Source](https://nmap.org/book/port-scanning-options.html)
* `10.0.5.0/24` scan this subnet/ip range

6. `sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | awk '$5 ~ /sh.*ire.org/ {print $5, $6}'`
* `10.0.5.0/24` scan this subnet/ip range
* ` --dns-servers 10.0.5.22 ` [Source](https://nmap.org/book/host-discovery-dns.html)
* `awk '$5 ~ /sh.*ire.org/ {print $5, $6}'`` This was extremely difficult to arrive too, see trials and tribulations! 

7. `cat zt.txt | grep -E "([0-9]{1,3}[.]){3}[0-9]{1,3}"`
* `grep -E "([0-9]{1,3}[.]){3}[0-9]{1,3}"` pulled from week 2

Here I used the regex we used in class from week 2! See [Lab](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Activity-2.1-%E2%80%90-Host-Discovery-%E2%80%90-JM)

#### Trials & Tribulations: 
This lab was eye opening for me in regard to my scripting ability. I was last year much more confident in my scripting skills, but this year I am having to test myself. I really forgot the majority of the things I learned from automation/scripting. I recall in class that I had a very hard time getting past deliverable 1. At first, I was quite embarrassed, but I finally spoke up and received help from the Professor. Having them explain line by line what the script was supposed to do and were I should start was extremely helpful. I began by editing the portscanner.sh script from last week, and was able to finally figure it out (With nudges from professor). I am glad I spoke up because it really helped me!

I had an extremely difficult time with deliverable 6. There was a lot of trial and error. 

I began with what was provided to me: `sudo nmap -s -sL 10.0.5.1-254 --dns-servers 10.0.5.22` THis provided me standard output, for example: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/53333b61-69f1-4c5c-bd5b-6175dd479864)

I then noted what was important and tried to make changes to the command slowly incorporating what we have learned: 

`sudo nmap -sL 10.0.5.1-254 --dns-servers 10.0.5.22 | grep "t" | awk '{print $5, $6}'` This command just incorporated the simple grep and awk commands. I was able to retrieve only addresses from this with the reverse lookup zones beacuse of specifying with $5, $6 what to grab: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/ff32f436-266d-4374-bb25-782ee15c5b55)

I knew that I had to now only remove the IP addresses that were benign, to do this I elevated regex! 

``sudo nmap -sL 10.0.5.0/24 --dns-servers 10.0.5.22 | awk '$5 ~ /sh.*ire.org/ {print $5, $6}'``
* Specifies the network subnet to scan, then uses awk
* THe nmap command is piped into awk, and uses regex to match, `~`, field 5, delimter at space, and if the field contains "shire.org" with something between 'h' and 'i', `/sh.*ire.org/` [Source](https://www.gnu.org/software/gawk/manual/html_node/Regexp-Usage.html)
* `{print $5, $6}` This prints field 5 & 6

I was finally receiving the expected output fortunately! There was a ton of trial and error between each of these commands, making small adjustments to achieve the output necessary. 

#### Sources: 

* https://nmap.org/book/port-scanning-options.html
* https://nmap.org/book/host-discovery-dns.html
* https://man7.org/linux/man-pages/man1/awk.1p.html
* https://en.wikibooks.org/wiki/Regular_Expressions/POSIX_Basic_Regular_Expressions
* https://www.gnu.org/software/gawk/manual/html_node/Regexp-Usage.html