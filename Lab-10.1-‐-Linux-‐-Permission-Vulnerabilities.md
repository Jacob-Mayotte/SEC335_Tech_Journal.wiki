### Deliverable 1: 
r
*Created a file named: `effective_user.c`

`sudo vim effective_user.c`

```
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;
  
  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {
    puts ("Error");
    exit (EXIT_FAILURE);
  }
}
```

Then ran the provided cmds from lab: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/b8baba4a-be49-49dc-91f3-ad1529965f5a)

### Deliverable 2:

Using: `stat effective_user`

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/01a21a9c-3f2f-41ac-a2c7-2d04fe8699ff)

Note: `Access: (0755/-rwxr-xr-x)`

### Deliverable 3:

* To change the group permissions and owner: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/fc3c573b-608c-4f23-85bf-f5701970169c)

* Expected Screenshot: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/a22a4cab-5ac6-4a2e-b381-c04f2bd48716)

### Deliverable 4:

`find / -perm -4000 2>/dev/null `

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/f2dc881d-61fb-4df6-ba85-0692aefa0c75)

[Source](https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html)

### Deliverable 5:

`find / -perm -4000 2>/dev/null | grep -P '/(?!.*/)b.*'`

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/95c424de-4f5c-430f-8f97-eb0fbd20d08d)

Sources: 
- https://unix.stackexchange.com/questions/93327/using-a-perl-compatible-regex-with-gnu-grep-p
- https://stackoverflow.com/questions/8374742/regex-last-occurrence

### Deliverable 6:
`find /etc/ -type f -perm /o+w `

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/a9478ede-dc4d-4eea-9f84-6679a63704cf)
 
[Source](https://www.oreilly.com/library/view/linux-security-cookbook/0596003919/ch09s11.html)

### Deliverable 7:

I started with: `find / -perm -2 -type f -name 's*' 2>/dev/null` and received too many results, had to narrow the output down. 

Added: `| grep -v "proc"` to narrow down the output and exclude /proc files. 

Final Screenshot: 

![image](https://github.com/Jacob-Mayotte/SEC335_Tech_Journal/assets/71035380/afd82d6e-40be-4644-91a2-fe5017124809)

[Source](https://unix.stackexchange.com/questions/193275/how-to-exclude-the-folders-proc-and-sys-from-search-with-find-command)

#### Sources: 
* https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html
* https://askubuntu.com/questions/679344/how-can-i-find-world-writable-files-and-folders-and-set-the-sticky-bit
* https://stackoverflow.com/questions/8374742/regex-last-occurrence
* https://unix.stackexchange.com/questions/93327/using-a-perl-compatible-regex-with-gnu-grep-p