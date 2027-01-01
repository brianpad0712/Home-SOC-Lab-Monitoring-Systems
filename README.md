# Home-SOC-Lab-Monitoring-Systems
Using Wazuh to monitor access attempts

<h1>Purpose</h1>
The purpose of this lab is to gain experience detecting access attempts on systems. Being able to monitor and detect attacks is vital for network and cybersecurity roles.

<h1>Step 1: Downloading Wazuh</h1>

<img width="473" height="28" alt="Screenshot 2026-12-28 at 10 36 20 AM" src="https://github.com/user-attachments/assets/9823dbfa-7da8-4702-ba70-f97ea2812104" />

First, I had to install curl on my machine, which allows data to be transferred to or from a server over many internet protocols.

<img width="655" height="60" alt="Screenshot 2026-12-28 at 10 39 45 AM" src="https://github.com/user-attachments/assets/1b7df3e7-1216-4faf-8917-d89fe70a1895" />

Afterward, I ran the script to install Wazuh on my virtual machine. The result of the script gave our username and password that will be used for the site.

<h1>Step 2: Connect Laptop to Wazuh</h1>

<img width="1722" height="993" alt="Screenshot 2026-12-29 at 10 30 56 AM" src="https://github.com/user-attachments/assets/537ff870-069f-41ee-888b-316beddc6b86" />

I was able to login to the wazuh dashboard using the username and password that was given.

<img width="1728" height="934" alt="Screenshot 2026-12-29 at 10 42 05 AM" src="https://github.com/user-attachments/assets/5c40af00-34ea-4216-aba9-72fc81f852b9" />

After logging in, I clicked " Deploy new agent " and followed the steps to connect my laptop.

<img width="791" height="837" alt="Screenshot 2026-12-31 at 1 00 13 PM" src="https://github.com/user-attachments/assets/56141de1-710a-4821-b4f0-5e035e943f10" />

<h1>Step 3: Attempt to log in from my personal laptop</h1>

To test out the dashboard, I'm going to attempt to SSH from my Mac to my Linux laptop using incorrect passwords

<img width="599" height="231" alt="Screenshot 2026-12-31 at 1 03 41 PM" src="https://github.com/user-attachments/assets/cae6fb28-5a2f-4dce-9322-3193caee5c5a" />

At this point, I expected my dashboard to showcase the SSH attempts that I performed, but it didn't.  

<img width="1728" height="999" alt="Screenshot 2027-01-01 at 9 31 38 AM" src="https://github.com/user-attachments/assets/a90576a3-6518-4c23-9b38-ba981eb294f3" />

I first thought maybe the SSH attempts weren't going through, so I checked my ubuntu laptop's journal. 

<img width="656" height="422" alt="Screenshot From 2027-01-01 09-36-20" src="https://github.com/user-attachments/assets/a0a10a3b-0b3d-4a13-ab21-97176cee39c1" />

Looking at the logs I realized that the SSH attempts were going through.












