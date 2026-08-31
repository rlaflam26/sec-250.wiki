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