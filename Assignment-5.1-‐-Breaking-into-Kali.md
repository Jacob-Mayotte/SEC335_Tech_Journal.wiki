For this assignment I followed Devin's video, it was very understandable and straight-forward. Below are the steps taken to complete the assignment: 

Deliverable 1: 

For this I restarted my Kali VM. While it was restarting I pressed space and was greeted with the following: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/fb101c42-4d58-49a0-ad58-d26254364447)

In the gray blank box were two options, I pressed, `e` on the Kali Linux GNU option and was met with the following: 

I scrolled in the following GNU Grub screen: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/280e65c3-6aae-41ce-ad53-da22189b8f3e)

Until I found the highlighted line: "b-4edd-... ro quiet splash" 

After `splash` I added the following: `single init=/bin/bash`

Then I pressed `CTRL X` which greeted me with a root prompt. I then ran the following commands: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/5f395ab8-b4bf-420d-9be7-ff69dce2457a)

Then as the lab defined I ran: 
* `sync`
* `umount /`

I then rebooted the box. 
