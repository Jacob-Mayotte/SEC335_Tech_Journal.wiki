##### SecLists: 

* `sudo apt install seclists` on main machine

https://www.kali.org/tools/seclists/

##### Deliverable 1: 

Using peregrin.took the user from last lab with sudo priv's I ssh'd into 10.0.5.21 to become root and dump the 3 last entries in 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/e01042a9-5f64-4eac-85f3-0e8083784226)

* /etc/passwd: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/3dac9a54-12d4-4a9f-bea9-b884022d75e3)

* /etc/shadow: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/0119afbd-55f0-4b19-aeb6-cda15d13e140)

##### Deliverable 2: "Research what hashing algorithm is being used on this server, one of the fields in /etc/shadow points to the format. Explain this."

* `$6` Hashing algorithm prefix used, in this case it's a SHA-512 hash, which consists of 512 bits. 
[Source](https://www.cyberciti.biz/faq/understanding-etcshadow-file/) used to answer the above

##### Deliverable 3:  Examine user Galadriel's shadow entry.

The salt is highlighted in orange and the blue is the hash:
![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/78b7993f-02c6-4410-a8e9-39951149cb85)

Useful info when it comes to dissecting a shadow file/entry: 
* Username first, then the password comes after `:`
* May see "rounds" between `$id` & `$salt`
* $hash ends at the `:`
* $salt & $hash may contain `/`

Hash ID's: 
* `$1$` = MD5
* `$2a$` = Blowfish
* `$2y$` = Blowfish
* `$5$` = SHA-256
* `$6$` = SHA-512`

Useful resources I used for deliv 2 and 3: 
[Source](https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/) & [Source](https://www.cyberciti.biz/faq/understanding-etcshadow-file/) used to answer the above

##### Deliverable 4:  Figure out how to use the unshadow utility to create a file usable by John the Ripper(JtR) and then crack the unshadowed files hashes using JtR

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/5b8be4ac-9156-46d0-927c-ddb9b2c69b6b)

Screenshot above is the unshadow tool in use. Command used is highlighted in yellow. 


##### Deliverable 5: 
##### Deliverable 6: 
##### Deliverable 7: 
##### Deliverable 8:

##### Reflection: 

##### Resources:  
* https://www.kali.org/tools/seclists/
* https://www.cyberciti.biz/faq/understanding-etcshadow-file/
* https://auth0.com/blog/adding-salt-to-hashing-a-better-way-to-store-passwords/