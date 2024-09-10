# Part I: Introduction

## What is QUAD Pro?

![QUAD Pro Web Interface Documentation](https://github.com/user-attachments/assets/3857d5f9-f29e-45bc-8761-5b64166c11d7)

QUAD Pro is the version of “Duck” radio developed by Cal Poly students over the summer of 2024. Older versions of the Duck radios included a custom PCB that integrated off the shelf microcontroller and radio modules. The goal this summer was to use a Raspberry Pi 5 and more powerful radio solutions to build a bigger and better version of the Duck radio. These radios would be used to send messages over radio in situations without internet connection. We wanted a user to be able to connect to the portal on their phone or other device and send/receive messages using the web portal. QUAD Pro is that “pro” version of the Duck, with more computing power, a dedicated OS, SDR capability, and a whole lot of opportunities to do cool stuff. During the summer of 2024, we arrived at the diagram above, capable of basic Duck-Duck, client-Duck, and eventually client-client communication. Within the QUAD Pro Duck, we have a Raspberry Pi 5 as the main computing unit. It runs three programs that make up the Duck’s main software. The web interface process is what this document will focus on, and is basically the code that links the Duck with a client device. The CDP packet process serves as an intermediary between the web interface and radio interface of the duck. It translates the information from a radio-friendly format to a user-friendly format and vice versa. Finally, the LoRa process handles Duck-Duck communication over long-range radio. A future goal is to integrate software-defined radio (SDR) into the Duck, since currently only LoRa is supported.

## What is the web interface?

The “web interface” is simply a portal hosted on a client device that allows a user to send messages using a QUAD Pro duck. Below, you can see an example of what it looks like on a phone. On a desktop, it would look pretty similar, just wider horizontally. The functionality is exactly the same, which is key to the goals of the project. It should be as accessible as possible for any end-user regardless of their device or location. The bottom of the page is a chat box that functions similarly to a text message interface. Sent messages are displayed justified on the right, and received are on the left. See the below for examples.


