# **Introduction:**

Smart devices are like new friends in our homes that can do amazing things. But just like when we meet new people, we need to be careful and make sure they are safe to be around. This guide is like a friendly chat about how to keep our smart device friends from accidentally causing trouble. We’ll talk about EXPLIoT, which is like a detective tool that helps us find out if our smart device friends are playing safe or if they need some help to be better.

## **1. What is EXPLIoT?**

EXPLIoT is an investigation into IoT device security flaws. The concept comprises diverse approaches and strategies designed to recognize and address these weaknesses. The goal of EXPLIoT is to find vulnerabilities in IoT ecosystems, protocols, and devices and to give attackers information on how to take advantage of these holes.

[Flowchart - Blog .mp4](https://redfoxsec-my.sharepoint.com/:v:/p/afreen_surti/EQusAOpT0nNJojObuk5XkhIBw44NmsUFRtZwt0RMJfZhaQ?e=9ew6q8&nav=eyJwbGF5YmFja09wdGlvbnMiOnt9LCJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbE1vZGUiOiJtaXMiLCJyZWZlcnJhbFZpZXciOiJwb3N0cm9sbC1jb3B5bGluayIsInJlZmVycmFsUGxheWJhY2tTZXNzaW9uSWQiOiI0ZjY4ZWZlOS0wZDgyLTQ2ZWYtOGM5OS0xNTljYTI5MWVlNzYifX0%3D)

## **2. Types of EXPLIoT:**

> * **Passive Analysis:** Involves monitoring and analyzing network traffic, device behavior and communication protocols without actively interacting with the device.

> * **Active Testing:** Involves actively probing and testing IoT devices for vulnerabilities using techniques like fuzzing, injection attacks, and reverse engineering.

> * **Exploitation:** This is taking advantage of vulnerabilities that have been found to get illegal access to IoT networks or devices, change data, or initiate attacks.

### **3. Common IoT Security Vulnerabilities:**

> * **Weak Passwords:** Many IoT devices come with default, easily guessable passwords, making them vulnerable to unauthorized access.

> * **Lack of Encryption:** Without proper encryption, data transmitted between IoT devices and servers can be intercepted and manipulated by hackers.

> * **Firmware Vulnerabilities:** Outdated or unpatched firmware in IoT devices can contain security vulnerabilities that attackers can exploit to gain control over the device.

### **4. EXPLIoT Tools and Techniques:**

Hackers use several tools and techniques to exploit vulnerabilities in IoT devices. They may employ specialized scanning tools like Shodan to identify vulnerable devices exposed to the internet. Once a vulnerable device is identified, hackers can use exploit frameworks like Metasploit to launch attacks and take control of the device remotely.

## **5. Installation Steps:**

To install the EXPLIoT framework, follow these steps:
The command git clone **https://gitlab.com/expliot_framework/expliot.git** creates a local copy of the EXPLIoT framework’s repository from GitLab.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/4239dfe9-9918-4ecd-a119-b4805e4790df)

The command **cd expliot** changes the current directory to the ‘expliot’ directory, which is the local repository of the EXPLIoT framework.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/b47fb5cd-418e-4648-9ff0-cb1562e10cc5)

The command **sudo python3 setup.py install** installs the Python package in the current directory system-wide using the setup script provided.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/1c269498-066f-457e-b680-e8d2afef1a6a)

The command **sudo systemctl status nix-daemon** checks and displays the current status of the Nix daemon service.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/21b60e88-c5f5-400c-b5e1-00dbf8eebebf)

The command **sudo systemctl start nix-daemon** initiates the Nix daemon service, enabling it to manage system processes related to Nix.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/6ea44365-cf02-4cce-bcc0-4c97e086486a)

The command **sudo nix-channel --add https://nixos.org/channels/nixos-unstable nixos-unstable adds the NixOS unstable** channel to the Nix package manager for access to the latest packages.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/e05e2761-ddbd-4a15-ae88-fadc3bf062d3)

The command **sudo nix-channel --update** refreshes the list of packages available from the channels that the Nix package manager is subscribed to.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/dbf20224-5b5e-4ba7-81c8-7b60c05534cf)

The command **sudo nix-env -iA nixos-unstable.expliot** installs the EXPLIoT package from the NixOS unstable channel using the Nix package manager.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/9e73522a-4cb3-430b-956a-e868356d2fff)

Begin the **exploit** framework by configuring the necessary modules laying the groundwork for targeted security assessments and vulnerability analysis.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/3cfd00e9-bf95-468c-aab7-7621199050c9)

In this framework, we can see a list of plugins and command-line interfaces that can be utilized. Below is the command to list them:

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/1daccf6e-844d-4622-8f0a-4b7a3984b1ec)

To perform the baud rate scan, we're utilizing an Arduino Mega microcontroller board interfaced with the UART pins of the router. This setup allows us to execute EXPLIoT commands for analyzing the communication baud rates between the router and external devices. The Arduino Mega acts as a versatile hardware platform with ample digital pins, facilitating seamless integration with the router's UART interface for robust data transmission and reception. This hardware configuration enables precise assessment of baud rates, ensuring comprehensive testing and analysis within the EXPLIoT framework.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/0aca19d3-2b94-4ec6-84bc-608c280a3144)

Execute a specific plugin within the EXPLIoT framework by using the syntax **run [plugin_name]**. In this case, we are considering the command for a plugin is baud rate detection, as shown below.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/76d1826c-57db-43f7-b8ef-0af6d5c97958)

The **exit** command in the EXPLIoT framework allows you to exit or terminate the current session.

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/b751342d-ac52-41fe-b7bd-6e9af7ad905c)

Or refer to the official documentation:
[Ins](https://expliot.readthedocs.io/en/latest/installation/intro.html)tallation — EXPLIoT 0.9.0 documentation

![image](https://github.com/Redfox-Secuirty/EXPLIoT-Lightning-Mega-Install-Swift-Baud-Scan/assets/173128884/2b03aaee-0cbd-48c9-9300-8d5d68119532)

### **TL;DR**

EXPLIoT serves as a reminder that although smart devices provide convenience, they also pose security risks. By understanding these threats and taking measures to secure IoT devices, you can minimize cyberattack risks and enjoy a safer connected home environment.

### **References:**

https://www.slideshare.net/cisoplatform7/hacking-iot-with-expliot-framework

[expliot_framework / expliot · GitLab](https://gitlab.com/expliot_framework/expliot)

[Vulnerability Management Frameworks (pinterest.com)](https://id.pinterest.com/pin/vulnerability-management-frameworks--17944098500611501/)

[Expliot-EXPLIoT](https://expliot.io/)
