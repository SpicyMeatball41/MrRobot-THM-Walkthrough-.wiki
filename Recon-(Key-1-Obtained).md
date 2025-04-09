I start with a simple Nmap scan of the target:
![image](https://github.com/user-attachments/assets/134e29b4-35d2-42d1-9700-5df24ab9ea28)

Only 3 ports are open. 

Does not look like I can do much with the SSH port for now. Let's check out the web server.
![image](https://github.com/user-attachments/assets/4756e481-0757-413e-bb7d-fc2e9e2f7519)
I have actually seen the Mr. Robot show. Feels nice to see someone make an entire CTF challenge based off it. These commands take you to various subpages, but other than that, does not appear to have anything useful. 

Let's try and find some hidden directories instead:
![image](https://github.com/user-attachments/assets/567de89a-7e06-4c44-acdc-48b6db8b69c5)
According to gobuster, looks like there is a WordPress login page. And a...robots directory? Looks like a robots.txt file. Huh, how humorous. Anyways, navigating to this directory gives us the following information:

![image](https://github.com/user-attachments/assets/df55d9a1-8d43-4ba5-8be6-a6a595647789)

A dictionary file...and the first key of this challenge. I'll run the wget command to retrieve both files:
![image](https://github.com/user-attachments/assets/50320f1b-6d52-44e1-a320-1fbbb204f70a)

