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
* -y adds years from 1990- now



![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/73a0cffc-d6fc-4f8d-b2e5-d2a608f42951)


***
#### 2:




#### 3:
#### 4:
#### 5:
#### 6:
#### Tools Used: 

#### Reflection

#### Sources: 

* https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/wiki/Assignment-3.2-%E2%80%90-DNS-uses-TCP-and-UDP
* https://www.kali.org/tools/cewl/
* https://www.geeksforgeeks.org/cewl-tool-creating-custom-wordlists-tool-in-kali-linux/
* https://www.putorius.net/brute-force-attacks-hydra-rsmangler.html#:~:text=RSMangler%20can%20reverse%2C%20permutate%2C%20double,generate%20a%20huge%20dictionary%20file.
