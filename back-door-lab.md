Ryan: bob 

Danniel: eve 

1: Let’s IM on the DL

Ryan 
<img width="538" height="96" alt="image" src="https://github.com/user-attachments/assets/01ec4a09-49f8-439b-b1ad-d61532d89f2a" />

danniel 

<img width="384" height="68" alt="image" src="https://github.com/user-attachments/assets/1cbb1c4f-5431-4628-9cb2-0e7886b04f2c" />

2: But your computer is my computer…

ryan 

<img width="562" height="140" alt="image" src="https://github.com/user-attachments/assets/7d420581-caa3-40f4-aac6-406b35b98da0" />


danniel 

<img width="174" height="78" alt="image" src="https://github.com/user-attachments/assets/e7fe932b-3cd2-4f61-899f-fab654f67058" />

3: ifconfig 

danniel 

<img width="152" height="80" alt="image" src="https://github.com/user-attachments/assets/34c27f89-ad42-48f6-89e2-261ced206093" />


4: fake evidence 

ryan:  

<img width="358" height="172" alt="image" src="https://github.com/user-attachments/assets/805306cb-8a01-48cc-8be6-799e054f0407" />


danniel 

<img width="294" height="86" alt="image" src="https://github.com/user-attachments/assets/e46e3752-f952-4442-9679-76625f89bc7b" />


switching 

ryan eve 

danniel bob 

1: Let’s IM on the DL

ryan 
<img width="544" height="158" alt="image" src="https://github.com/user-attachments/assets/97a3821d-36de-4e09-834a-3529b7907734" />

danniel 
<img width="354" height="91" alt="image" src="https://github.com/user-attachments/assets/a0791a00-3221-49cd-a417-d44a81add67a" />


2: But your computer is my computer…

ryan 
<img width="287" height="112" alt="image" src="https://github.com/user-attachments/assets/5a0a43eb-5c17-4961-8031-830ccf907998" />

danniel
<img width="776" height="167" alt="image" src="https://github.com/user-attachments/assets/4a0c3a76-9e52-410f-bcb0-84435deca672" />

4: ifconfig 

ryan 
<img width="770" height="436" alt="image" src="https://github.com/user-attachments/assets/92181c6e-16a1-48ea-a19c-3ea457a58423" />

5: fake evidnce 

ryan 
<img width="729" height="105" alt="image" src="https://github.com/user-attachments/assets/65bfe3b4-5f7e-44ce-a521-b3183ebafc21" />

danniel 
<img width="402" height="128" alt="image" src="https://github.com/user-attachments/assets/984da3ef-fcbc-49de-b72f-031f6cf3bca3" />

6: logs 
i did the syntax wrong 
<img width="1903" height="1054" alt="image" src="https://github.com/user-attachments/assets/c0b26359-3bcd-46b0-8875-65fc7372d138" />

1: Explain, in your own words, how the nc -lvp 8001 listener and nc X.X.X.X 8001 client produced an interactive shell. Which side is executing the shell process in each variant?

the -lvp listener opens up their computer making it so the client can do whatever they want with the system within the command line, the side that one that is making the shell process is the listener becuase they are giving the access to the computer to the client. 

2: What is the difference in behavior between nc -lvp 8001 and nc -lvp 8001 -e /bin/bash? Why does the -e option change the attacker's capabilities?

nc -lvp 8001 -e /bin/bash makes it interperate as a command and will execute it, and the -e option makes it so it will execute the command when it gets the connection.

3: Why does sending plain text (e.g., echo “password is 1337” > FakeEvidenceHere.txt) demonstrate persistence of command execution, and where is that file stored?

this demonstrates persistance of command execution becuase the command executed and it has the ability to store that data, the file is storted in /bin/

4: How might an attacker escalate from this simple shell to long-term control? List at least three techniques (e.g., persistence mechanisms, privilege escalation, scheduling tasks).

an attacker can attemt to make code to execute autmatically when a user signs in or when the computer starts, they can look for misconfiged perms, vulnerable software, they can used the comprimised account to acess credentials or authenticaion methods. 

5: Examine the ausearch output from your bash-from-nc rule. What specific information does the audit log capture about the bash execution? Identify at least 4 key fields (e.g., timestamp, user, process ID, parent process) and explain why each would be valuable to a security analyst.

1: 
<img width="279" height="44" alt="image" src="https://github.com/user-attachments/assets/0fa23b31-b650-4ec0-a53d-dd8dd161ef6b" />
 this sows the time stamp of when it happpend 

2: 
<img width="141" height="29" alt="image" src="https://github.com/user-attachments/assets/69d1e8a0-9c67-4836-b928-cc4d0f42c1b5" />
this indactes that it was a command line code, 

3: 
<img width="319" height="44" alt="image" src="https://github.com/user-attachments/assets/9511a469-4c9b-4607-9329-322c09548665" />
the command that was used

4: 
<img width="80" height="27" alt="image" src="https://github.com/user-attachments/assets/786a0d3f-3d42-416b-8558-556990246beb" />
user id? 

this can be valuable for a security analist becuase they can see when the incident occured and what the command was that the attacker used in the command line, and possible user id that is accociated with the command that took place. 

6: Your audit rule captured the bash execution on port 8001. If an attacker used port 443 instead (HTTPS), would your current rules still detect the activity? Why or why not? How might you modify your audit rules to be more flexible?

i dont think it would detect HHTPS becuase we only have it set as it reading bash codes from the command line, and a to modifty it you would add a code that makes it log HTTPS 

