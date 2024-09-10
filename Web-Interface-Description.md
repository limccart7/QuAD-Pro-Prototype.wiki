# Part I: Introduction

## What is QUAD Pro?

![QUAD Pro Web Interface Documentation (1)](https://github.com/user-attachments/assets/28b38695-9292-4074-88f4-0ea342165e71)

QUAD Pro is the version of “Duck” radio developed by Cal Poly students over the summer of 2024. Older versions of the Duck radios included a custom PCB that integrated off the shelf microcontroller and radio modules. The goal this summer was to use a Raspberry Pi 5 and more powerful radio solutions to build a bigger and better version of the Duck radio. These radios would be used to send messages over radio in situations without internet connection. We wanted a user to be able to connect to the portal on their phone or other device and send/receive messages using the web portal. QUAD Pro is that “pro” version of the Duck, with more computing power, a dedicated OS, SDR capability, and a whole lot of opportunities to do cool stuff. During the summer of 2024, we arrived at the diagram above, capable of basic Duck-Duck, client-Duck, and eventually client-client communication. Within the QUAD Pro Duck, we have a Raspberry Pi 5 as the main computing unit. It runs three programs that make up the Duck’s main software. The web interface process is what this document will focus on, and is basically the code that links the Duck with a client device. The CDP packet process serves as an intermediary between the web interface and radio interface of the duck. It translates the information from a radio-friendly format to a user-friendly format and vice versa. Finally, the LoRa process handles Duck-Duck communication over long-range radio. A future goal is to integrate software-defined radio (SDR) into the Duck, since currently only LoRa is supported.

## What is the web interface?

The “web interface” is simply a portal hosted on a client device that allows a user to send messages using a QUAD Pro duck. Below, you can see an example of what it looks like on a phone. On a desktop, it would look pretty similar, just wider horizontally. The functionality is exactly the same, which is key to the goals of the project. It should be as accessible as possible for any end-user regardless of their device or location. The bottom of the page is a chat box that functions similarly to a text message interface. Sent messages are displayed justified on the right, and received are on the left. See the below for examples.

![image](https://github.com/user-attachments/assets/f62146dd-c6cf-4a9b-b3f5-13e25e50c045)

## There are four different fields to fill out in the portal:

### **Duck Type:** 
This is the type of duck radio that the user wants to apply to the duck they are connected to. Basically, each duck can operate in different “modes” that will modify the behavior of the radio. I am not very well versed on the difference between them, so enjoy this explanation straight from the [CDP github](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol):

_“There are 3 basic types of Ducks in a ClusterDuck Network: DuckLink, MamaDuck, and PapaDuck. DuckLinks serve as edge nodes that only transmit data. MamaDucks inherit the same functionality of the DuckLinks, but can also receive messages. This allows the MamaDucks to relay messages from DuckLinks and/or other MamaDucks along the network (towards the gateway). PapaDucks are the endpoint of the network where all of the data is collected and can be stored or pushed up into the cloud.”_

_-CDP github_

![image](https://github.com/user-attachments/assets/bad7cfb7-5b8e-4029-8482-910af5e83e47)

### **Destination Device User ID (DUID):**
This is an 8-character unique identifier for the Duck that will receive the message. Basically, it’s like an address that you are sending a message to. The only requirement is that the DUID is exactly 8 characters. Typical examples might include “MAMA0001,” “LINK0333,” or “PAPA0010.”

### **TOPIC:** 
This is a descriptor of the type of message you are sending. There is a set list of topics that are valid in the CDP world, but I only included three in the portal to start with. Currently, the drop down menu includes “Status,” “Alert,” and “Duck command.” A full list can be found in this reference document by Sam Weston: [CDP Packet Documentation](https://docs.google.com/document/d/1uDrMVyc-jzSR5LkHCX8EE5CS4pl8BdmXs_a-XMbBqtw/edit#heading=h.71w5a7yqxco0).

### **Message:** 
This is the message that you are sending to another duck. It can be up to 225 characters. This limit is due to the maximum size of CDP packet that can be sent over LoRa.

# Part II: The Specifics of the Web Interface

## Program Structure:

![QUAD Pro Web Interface Documentation (2)](https://github.com/user-attachments/assets/dd3dc316-099f-45eb-a1be-0e5f65f16a32)

Note: This is an explanation of the web portal program. For installation instructions, see this document: [Web Interface Setup Instructions.](https://docs.google.com/document/d/1QrVk-7yk5vBxYJrJAIeoxy-R72Pq0sPgDkHSnxxMz1I/edit?usp=sharing)

All of the code for the web interface lives in a directory called webapp. In the folder, there is the python file UI_app.py which is the web server code. Then two subdirectories are accessed by this program, “templates” and “static.” The templates folder contains the HTML code for the web portal, and static contains source code for two libraries used to communicate with the server. 

A prerequisite to any program running is for the Wi-Fi hotspot to be configured. The Raspberry Pi 5 will host a wireless network that the client device will connect to. Even though it doesn’t provide access to the wider internet, having a network connection between the Duck and the client allows the web interface to be hosted over IP. When UI_app.py is run, it creates a web server that hosts the web portal on port 5000 of the Pi. Any device connected to the quacknet network can access the web portal by searching for IP_ADDRESS:5000 in their browser. Note that IP_ADDRESS is a placeholder for the IP address of the hotspot. For me, it was 10.42.0.1, but that may vary from device to device. Once the portal is pulled up, the user can send and receive messages as long as they remain connected to the hotspot. When a client sends a message, it is processed by UI_app.py, and then added to the Redis Stream for the CDP packet process to deal with. Messages received over LoRa go through a similar process, and are received by the UI_app.py over the Redis Stream.

## Code Walkthrough: index.html

**Head: Style (lines 9 - 249)**
Style is all written in CSS. In the future you might want to include a separate styles.CSS file so that it doesn’t all have to be in the same HTML file, but I was having some trouble doing that with flask. Maybe try putting it in static? The style section is pretty self explanatory, so I will just include a small bit of the actual code here.

![QUAD Pro Web Interface Documentation (3)](https://github.com/user-attachments/assets/67778185-d99b-40ab-8d7d-566f4bf04741)

**Head: Scripts (lines 251 - 336)**

![QUAD Pro Web Interface Documentation (4)](https://github.com/user-attachments/assets/fdcb4a6e-1dec-46f8-9d58-f97889cf7290)

![QUAD Pro Web Interface Documentation (5)](https://github.com/user-attachments/assets/3126e959-c441-45e4-85d2-2a02469e3a51)

![QUAD Pro Web Interface Documentation (6)](https://github.com/user-attachments/assets/caf1617a-7673-480b-9f47-2c2feaae1f17)

![QUAD Pro Web Interface Documentation (7)](https://github.com/user-attachments/assets/029dc15f-b030-4d4f-ab77-4e9c7c673c87)

**Body: Form (lines 348 - 392)**

![QUAD Pro Web Interface Documentation (8)](https://github.com/user-attachments/assets/24fe8e9a-8425-480a-b752-c8eecfc6a25a)

![QUAD Pro Web Interface Documentation (9)](https://github.com/user-attachments/assets/8745ef00-eed6-4cc9-ada0-ee63e30f5e20)

![QUAD Pro Web Interface Documentation (10)](https://github.com/user-attachments/assets/91828f3c-41b0-4490-83db-bc47676e8680)

![QUAD Pro Web Interface Documentation (11)](https://github.com/user-attachments/assets/8eac1f83-4cd8-49aa-bb15-313126159c3c)

**Body: Message History Box (lines 398 - 404)**

![QUAD Pro Web Interface Documentation (12)](https://github.com/user-attachments/assets/9f0dddb4-5556-4f9d-be69-285d95c5f765)

**Body: Message Functions (lines 406 - 506)**

![QUAD Pro Web Interface Documentation (13)](https://github.com/user-attachments/assets/b4d1a958-f541-430d-8aad-2d6b738790da)

The rest of the helper functions are pretty self explanatory, and generally do a single thing.

## Code Walkthrough: UI_app.py

![QUAD Pro Web Interface Documentation (14)](https://github.com/user-attachments/assets/b7b4a778-104d-44f2-9e1e-be0215008ae8)

![QUAD Pro Web Interface Documentation (15)](https://github.com/user-attachments/assets/5c0bff03-8307-41ea-91ea-7f00f6364f8e)

![QUAD Pro Web Interface Documentation (16)](https://github.com/user-attachments/assets/f381ef46-1a46-4a34-8e76-a6f18a941cce)

![QUAD Pro Web Interface Documentation (17)](https://github.com/user-attachments/assets/16da3a9a-bdfc-44e6-a630-b6b3ffc03460)

![QUAD Pro Web Interface Documentation (18)](https://github.com/user-attachments/assets/1884b75f-8134-44f6-a989-63677dd202e5)

![QUAD Pro Web Interface Documentation (19)](https://github.com/user-attachments/assets/051b1909-97be-4cf2-ab3b-7ad399a3d372)

![QUAD Pro Web Interface Documentation (20)](https://github.com/user-attachments/assets/13d2d426-67d7-4aa3-ad7b-62337f17569e)

![QUAD Pro Web Interface Documentation (21)](https://github.com/user-attachments/assets/2c7bc5ec-a76b-43c1-8eca-520e73175c21)

## Message Formats:

There are many message formats used in QUAD Pro. Here is a guide to the ones relevant to the web interface.

**Outbound messages:** Web process to CDP process

![image](https://github.com/user-attachments/assets/89546670-5b59-4aa5-bff7-f423ce53c078)

**Inbound messages:** CDP process to web process

![image](https://github.com/user-attachments/assets/d1501079-e262-40eb-b7b2-cf3b1c58cd8d)

**Server to client:** Received messages
![image](https://github.com/user-attachments/assets/d21d8be2-b704-49cd-b1df-0c81f577a555)

## Helpful resources

When I was doing all of this coding, I certainly needed a lot of help. 

ChatGPT: This is an incredibly powerful tool that is very good at giving almost perfect answers. I found ChatGPT to be most helpful to discover new ways of doing something, or when I had a strong idea of what I wanted to do and I needed someone to do it for me. 

[My github](https://github.com/Arjunan-Eas/CDP-Web-Interface): In this github you can find all of the code that I made throughout this whole project. There are earlier versions of the web app that use files instead of Redis streams, versions with different message queue systems, and even old versions of the web portal. It’s a great place to just learn about what exactly the web interface was before it became this. Apologies for the lame README, just think about this whole document as the README lol. Also, there is a version of the web app that can be run on your laptop/desktop instead of the Pi for easier development. The only note on that is you have to use Docker to deploy the Redis Server.

[Wyatt Colburn’s github:](https://github.com/wyattcolburn/Project-OWL/tree/master/src) This contains all the code to all the processes for QUAD Pro.

[Installation instructions:](https://docs.google.com/document/d/1QrVk-7yk5vBxYJrJAIeoxy-R72Pq0sPgDkHSnxxMz1I/edit?usp=sharing) I know I already referenced this earlier, but this document goes into great detail about exactly how to get this working on your own setup.

[Flask Docs](https://flask.palletsprojects.com/en/3.0.x/) / [Flask SocketIO:](https://flask-socketio.readthedocs.io/en/latest/) A bit tedious to navigate, but contains a lot of helpful Flask information. 

[Redis Python Docs](https://redis-py.readthedocs.io/en/stable/) / [Redis Streams Page](https://redis-py.readthedocs.io/en/stable/examples/redis-stream-example.html): These examples were so helpful to get the IPC working. It is a great way to learn Redis/Redis Streams.

[CDP github:](https://github.com/ClusterDuck-Protocol) This is the official CDP github with tons of information about what exactly CDP is. This is a great place to learn how you can add to the community.

[CDP Packet Docs:](https://docs.google.com/document/d/1uDrMVyc-jzSR5LkHCX8EE5CS4pl8BdmXs_a-XMbBqtw/edit?usp=sharing) A CDP packet is a very specifically formatted chunk of information that we are using to send data over LoRa. This is a great reference to use when coding your interactions with the CDP packet process.

# Part III: What’s Left

Your work on the web portal is going to be new and exciting, and for the most part it will be whatever you want it to be! That being said, there are a few things that I wasn’t able to accomplish this summer that might be a good place to get started.

**Captive Portal Capability:** Right now the user must enter the IP address and port to access the web portal once they have connected to the hotspot. That is not very easy for a non-technical user, so the solution is to prompt a captive portal when they connect to the network. It’s like when you log into hotel or airport Wi-Fi, and there is a sign in page that pops up.

**Decoding messages issue / Integration:** Although everything should be ready to go in theory, there are still some unknown issues plaguing our full QUAD Pro setup. We have been able to send a message from one duck to another over LoRa, but there have been some issues with old messages displaying or not decoding correctly. This may not be a specific issue to the web portal, but who knows? (Hopefully you by the end of your project)

**Simplifying the Installation Process:** If you read the installation guide, it might seem like a lot. It is. The vision for the future would be to have a single install script that could install all dependencies, check IP addresses, update programs with new information, and more. Basically just making the installation process easier and quicker.

**Anything else you think could be improved:** I’m sure just from reading through this document and all of my code, you have noticed some silly mistakes or questionable decisions. Just by the fact that you are on this project probably means that you have the ability to make my code better, more efficient, and more useful. Go do great things