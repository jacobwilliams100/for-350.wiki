# Task #1: Screenshots of Successful Login

Log into forensiclab.champlain.edu, and for the VMS Win10-32 and Win10-64 (skip Remnux for now):

* Power-on

* Log into the VM with the default credentials from the assignment document

* Take a screenshot

## Deliverable #1 - Submit a screenshot as proof that you have successfully logged into both VMs.

![image](https://github.com/user-attachments/assets/42cb2649-143e-4709-93b3-9ee93e2676c8)

![image](https://github.com/user-attachments/assets/391f9a6d-1568-4062-b4ca-12f2c2896da9)

# Task #2: Malware 350/430 Domain IP Address

On **win10-64**, open a command prompt and do

```ping www.malware430.com```

and then 

```ping www.malware350.com```

Both should resolve to **192.168.8.10**

![image](https://github.com/user-attachments/assets/c8aae2e5-8bbc-4327-8451-30e9cf1cb7d1)

We to find a way to get **win10-32** to act this way too

The key is in the hosts file.

Add these two lines from the hosts file **(c:\Windows\System32\Drivers\etc\hosts)** on **win10-64** to the **same file on win10-32**

![image](https://github.com/user-attachments/assets/ed7e20ca-206c-4aac-b8fd-6b31264050ab)

![image](https://github.com/user-attachments/assets/45f4a634-e43c-4967-b436-5c730a28aae2)

Save and quit.

**NOTE:** You may have to run notepad as administrator to get this to work.

You should now be able to get the same result pinging malware430 and malware350 from win10-32

## Deliverable#2 - You are required to provide a screenshot(s) as proof that you can ping both the malware430.com and malware350.com domains.

![image](https://github.com/user-attachments/assets/c6de6d3f-fef9-4c6e-a513-4a81e80064c7)

# Deliverable #3: VM Snapshot Post VM Setup

Take snapshots of the two VMs, but **make sure you power them off first!**

## Deliverable#3 - You are required to provide a screenshot as proof that you took a snapshot of your VMs.

![image](https://github.com/user-attachments/assets/66d9835e-8088-49dd-89ab-f6db2e6537c8)
