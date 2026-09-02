version: apache 2.4.49
stage 2:
CVE number CVE-2021-41773 And CVE-2021-42013
this was a flaw in a new path normalization routine that failed to properly sanitize URL encoded characters, this allowed the attacker to URLS that where restricted files that are outside the designated web root directory.
path traversal happens when when user input is used to build file paths without proper sanitization this will allow for the use of the ../ to travsere directories and escape an intented path, doing this will allow for people to see files outside of the allowed directory.

stage 3:
the apache vulnerablity was a path trversal and will enable for people to gain unauth access to files 
exploit public facing application number is T1190

stage 4: 
port numbers
21:FTP
22; SSH
80: HTTP
139
443
445
3306
8080
what can be used?: port 22 (SSH) will allow for a user to connect to a remote network, 139 and port 445 use samba that will connect to shared folders on the network. 

stage 5:
login admin Technova2024!

stage 6:
password: Think-Collect-Practical-Best-Gift

stage 7:
IP: 10.0.17.7
username: arodriguez
password(s)Think-Collect-Practical-Best-Gift

refection
1: the first thing that we looked for is for anyone that might have eliavated privlages through thier linkedIn, their own company website, and what outdated software that they where using, we then used thier IP adress to use an Nmap to see what ports were open/

2: they would have detected this when its all said and done and they are hacked, and it might even take longer, we already got all thier info becuase they had what outdated software that they where using right on thier company page. 

3: through CVSS the score of apache 2.4.49 was rated a 9.8, that being critical, this is really bad in the business context becuase a bad actor can go into thier system and get out of an intended path and find other files that would not have in the first place, and they put it out for the public what apeche they are using. 

4: they might not even bother upgradeing thier systems becuase they already have a lot of work on thier hands.

5: i dont agree becuase they are a security tech firm, and if the security firm cant erven secure their own things then why would another business want to work with them. \

6: i dont think they even protected anything becuase they where using a cipher that wasnt really protected on someones account that has a lot of access. 

7:what i would do is not put it on my front page what is vulnerable in my system and not reveal what positions my employees have i the business becuase this gives hackers and bad actors a direction to look in the first place. 

8; its not really ethical for a company to run somthing vulnerable becuase if the end users and other buisnesses that you colab with find out about this they wont want to keep working with you and you will gain a bad reputaion.

9:this has to be negligent just becuase of the fact that they are putting out what information tthey have is vulnerable and able to hack.

10:if they the people that use technova where under some sort of agreement where they cantr get sued but they most definetly should be sued becuase they are making it really easy to get hacked. 