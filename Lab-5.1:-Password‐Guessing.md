### Deliverables: 

#### 1:

Ran: `sudo nslookup 10.0.5.21 10.0.5.22` // uses target address followed by dns server to find hostname

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/2f914e2c-2867-4106-849d-e0e93ebe9759)

Pulled this command from: https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Assignment-3.2-%E2%80%90-DNS-uses-TCP-and-UDP


***
#### Cewl Portion: 


* `cewl -h` //for cewl manual


sudo cewl -d 1 http://10.0.5.21/bios/[MEMBER_To_be_searched] | grep '^[A-Z]' >> [MEMBER_To_be_searched]_long.txt

* -d 1 is the delimiter for cewl. This is telling Cewl to only go one web page deep, which would by the bios web page. 
* [Member_to_be_searched] - fill this in with the target user (Frodo, Pippin, bilbo, samwise)
* '^[A-Z]' - I used this regex to parse through the potential passwords since the lab informed me that it is a proper noun (Must start with a capital letter). 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/835e469b-785f-4b0c-9598-814e38ecf52c)

Source: https://www.geeksforgeeks.org/cewl-tool-creating-custom-wordlists-tool-in-kali-linux/

After contructing the wordlists I used vim to edit out the unlikely/commonly used words. 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/16f61f5a-3f39-495c-841f-397f246360e8)

***
#### RSMangler:

For the constructing variants of our new files that were generated with cewl, I used rsmangler. Fortunately the lab had a few hints: 

```
password sizes will range from 9-12 characters (use min/max)
Ideally, you should have a list under 1,500 entries
The linux "wc" command (aka word count) can show you how many lines are in a file
Record the command you used
```

These two: [Source](https://www.putorius.net/brute-force-attacks-hydra-rsmangler.html#:~:text=RSMangler%20can%20reverse%2C%20permutate%2C%20double,generate%20a%20huge%20dictionary%20file.) & [Source](https://github.com/digininja/RSMangler) assisted in constructing the command: 
`resmangler --file [insert file name here.txt] -m 9 -x 12 -d -p -u -t -y`

Explanation, options found with sources listed above:
* -m sets minumum word length
* -x sets max word length
* -d doubles all of the words
* -p permutates words
* -t leets speak the word
* -u & -l uppercase & lowercase words
* -y adds years from 1990- now



![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/73a0cffc-d6fc-4f8d-b2e5-d2a608f42951)


***
#### 2:
- Recon scan, using nmap

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/99f3e569-6714-442b-a5f2-056bec70887f)

* `- p` //  scans ports 1-100 (I was targeting ports 22 (SSH) & 80 (HTTP) )
* `- A` //  nmaps conducts OS & Version detection, script tracing, and tracerte

[Source](https://danielmiessler.com/p/nmap-use-the-top-ports-option-for-both-tcp-and-udp-simultaneously/)


#### 3:

* `sudo nmap http://10.0.5.21/ -r`

* `http://10.0.5.21/` // target
* `-r` Don't Search Recursively.

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/948118b0-9eb7-4e1c-99af-66038d4d830b)

Note the /admin!

[Source](https://www.kali.org/tools/dirb/)

#### 4:

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/f35934e4-342d-4336-b6b0-bc0feca12cbb)

#### 5:

This was password protected, so I needed a username and password, I know due to the lab `hydra` would be used. to brute force a a password match: 

`sudo hydra -l (member) -P (member)_mangled.txt -s 80 -f 10.0.5.21 http-get '/admin'`

Command Explained:
* `-l` // login with name or load logins from file. Used in this case with (member)
* `-P` // Loads several password attempts from a file
* `-s` // defines port
* `-f` // exits the brute force when creds are found
* [Source](https://infinitelogins.com/2020/02/22/how-to-brute-force-websites-using-hydra/) & [Source](https://www.freecodecamp.org/news/how-to-use-hydra-pentesting-tutorial/) & `hydra -help`

Pippin:


![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/ed9519a6-8f51-4597-86ac-c326cb833afe)
![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/5dfffe43-3aac-41b5-868f-44dfd4464c35)


Frodo: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/1f099160-a741-4e72-b840-d9ab4d53c0e2)

Bilbo:

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/0d270862-3ce8-4377-bcad-ba031ab34b5c)

#### 6: SSH

Using the same sources above I was able to complete an ssh scan w/ hydra: 

`sudo hydra -l (member).(member last name) -P (member).magled.txt 10.0.5.21 -t 4 ssh`

* `-l` // login with name or load logins from file. Used in this case with (member)
* `-P` // Loads several password attempts from a file
* `-t`// allows user to specify number of tasks to run per target, default is 16

At first this was taking awhile, so I did rescramble the documents with rsmanglr and was able to get a few hits. 

#### Reflection
Are your own passwords guessable? No I am confident that they are not
Are they repeated over multiple systems and services? Unfortunately yes
Are they included in lists such as rockyou?  No
How can you improve your password tradecraft? Using unique password for each different service
What are you doing right? I think the complexity of my passwords is something that I am doing right. 

#### Sources: 

* https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Assignment-3.2-%E2%80%90-DNS-uses-TCP-and-UDP
* https://www.kali.org/tools/cewl/
* https://www.geeksforgeeks.org/cewl-tool-creating-custom-wordlists-tool-in-kali-linux/
* https://www.putorius.net/brute-force-attacks-hydra-rsmangler.html#:~:text=RSMangler%20can%20reverse%2C%20permutate%2C%20double,generate%20a%20huge%20dictionary%20file.
* https://danielmiessler.com/p/nmap-use-the-top-ports-option-for-both-tcp-and-udp-simultaneously/
* https://www.kali.org/tools/dirb/
*