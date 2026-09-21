ID: 662717587664466712633559119968134854680

challenge 1: File Upload XSS 

<img width="951" height="1032" alt="{0E8CF544-60D9-4569-B7F4-1CF906823869}" src="https://github.com/user-attachments/assets/54f74f05-e1d8-4795-a718-0c09f6286893" />
uploaded poc.html file and it was succsesful

 
<img width="935" height="278" alt="{EECF1B08-949E-438C-9F94-AAEB65055B08}" src="https://github.com/user-attachments/assets/0c1cd658-0c74-4291-97ec-90d9632c2d45" />
opened link in new tab 

1: Which OWASP Top 10 category (or categories) does this fit into? 
this would be under the injection section 
2: What kind of impact could this vulnerability have?
The impact of this vulnerability can cause people to leak their cookie session ID, making it so that a bad actor can go into the account without having to even type in a username or a password.
3: How would you fix this vulnerability?
a fix that can be used with to prevent this is to use positive server side input validation. 

challenge 2:Reflected XSS

<img width="932" height="769" alt="{B23A2BA6-ED3C-4AAC-AC9F-E69952D9E3E5}" src="https://github.com/user-attachments/assets/87135f01-2353-4edc-a6a5-1c3b094b9067" />

does not exist


<img width="950" height="281" alt="{C33E5241-B0A4-479C-B81D-FAEBBDCBB933}" src="https://github.com/user-attachments/assets/cbfa1c8e-34e7-4c76-913d-8840a0b110c6" />

shows live session cookie 

1: Which OWASP Top 10 category (or categories) does this fit into? 
This can go under the injection catagory 
2: What kind of impact could this vulnerability have?
people can put in a an URL and it will show the cookie for the session, again making it so that people can log into an account without needing a password. 
3:How would you fix this vulnerability?
a fix for this can also having positive server side validation so people cannout put scripts into thier post. 

challenge 3: Stored XSS

<img width="945" height="632" alt="{1ECA98A3-5BC4-4487-AC18-18F6AB21BACC}" src="https://github.com/user-attachments/assets/2e8147c9-72f8-40d7-89fb-2492282c3229" />

when logged into account 2 (ry2) the snippet ry1 posted when hovered over shows your live cookie 

1: Which OWASP Top 10 category (or categories) does this fit into? 
this can count as injection becuase someone put a script in the snippet for this result 
2: What kind of impact could this vulnerability have?
people dont even have to click on a link and it will just show the cookie, making it so people can log in without a password or username. 
3: How would you fix this vulnerability?
using a safer API to keep data and commands seperate. 

challenge 4: Elevation of Privilege

<img width="474" height="160" alt="{2418AACD-C8BD-4244-8CA6-57450BBE2D6C}" src="https://github.com/user-attachments/assets/eb5c5333-8cbf-413a-8ac6-b07fb789227d" />

<img width="853" height="440" alt="{49FEE03A-244A-4D9B-8D3F-393B3FC589DA}" src="https://github.com/user-attachments/assets/e1e37a65-f37e-4c99-8607-93af7c26f6bc" />

<img width="960" height="255" alt="{35A2A1E7-E24C-4B46-90E6-A79FE12D067F}" src="https://github.com/user-attachments/assets/c5e266f9-0938-46d3-88a0-ae72e046a998" />

ry1 now has elevated permissions like an admin now 


1: Which OWASP Top 10 category (or categories) does this fit into? 
this falls under broken access control because it elevated ry1 to admin.
2: What kind of impact could this vulnerability have?
if more people where able to access this page they can just elevate their account to admin.
3: How would you fix this vulnerability?
make the page have public rescources deny by default.
challenge 5:cross-Site Script Inclusion

<img width="936" height="254" alt="{0D5A7364-5DB1-4D4D-89F3-75F786AFD5CA}" src="https://github.com/user-attachments/assets/4c78f39e-fb07-44c0-9acc-b7b12e54ca62" />

ry2 is not an admin so he cannot see the private snips no matter what

<img width="948" height="252" alt="{80911F3D-C833-487D-89AD-351E27DB4307}" src="https://github.com/user-attachments/assets/e8e20ce0-4ced-4da6-8503-3e16ad0c97d3" />

ry1 is an admin and can see 

1: Which OWASP Top 10 category (or categories) does this fit into? 
data integrity failure
2: What kind of impact could this vulnerability have?
people are able to see private snips that are private
3:  How would you fix this vulnerability?
using digital signatures ti verify software or data is from the expetec source.

challenge 6 Path Traversal (Information Disclosure) 

<img width="950" height="227" alt="{189E0F3A-D572-4AFB-8643-876996881A60}" src="https://github.com/user-attachments/assets/2fe1f253-b100-40bb-8dd2-bd087a4ee3d1" />

shows the word "cookie!"

1: Which OWASP Top 10 category (or categories) does this fit into? 
broken access controll
2: What kind of impact could this vulnerability have?
you where able to access a page that a normal person cannot access normally. 
3: How would you fix this vulnerability?
make the page not accessable to the public
challenge 7  Configuration / Information Disclosure 

<img width="960" height="1044" alt="{6F9B8EE0-2A8C-47A5-B109-78799D83D0F4}" src="https://github.com/user-attachments/assets/a255c303-8d4f-447e-8c36-353c913ac87b" />

data base page 

1: Which OWASP Top 10 category (or categories) does this fit into? 
misconfigured security
2: What kind of impact could this vulnerability have?
you are able to see the information of all account in a database page. 
3: How would you fix this vulnerability?
make the page only for admins to see and not for the public 

challenge 8:  Code Execution (Template Injection)

<img width="868" height="698" alt="{D122CEAA-6DE9-4FDA-A701-FA98453118EB}" src="https://github.com/user-attachments/assets/92312236-aadd-42e6-9fad-901c9eb7a272" />

after typing in the string of code in the private profile it shows all account information

1: Which OWASP Top 10 category (or categories) does this fit into? 
injection 
2: What kind of impact could this vulnerability have?
code was injected to the private snippet in the profile to see all account info 
3: How would you fix this vulnerability?
input sanitization 
challenge 9:Denial of Service (Quit the Server)  

<img width="887" height="596" alt="{317C1E45-A699-4F93-9512-50BB19B39DA5}" src="https://github.com/user-attachments/assets/e64b91bd-ec09-47b9-bc25-7a2d2578edbb" />

<img width="873" height="596" alt="{36315E24-192A-4833-9EA2-A758333F51BA}" src="https://github.com/user-attachments/assets/4c46ced9-7e4f-4273-8aff-880a15225548" />

server cannot ever be loaded again and it will boot loop 
 
1: Which OWASP Top 10 category (or categories) does this fit into? 
insecure desing
2: What kind of impact could this vulnerability have?
if people where able to elevate to admin they can just delete the website and boot loop it forever 
3: How would you fix this vulnerability?
make it so admins cant delete the whole webpage