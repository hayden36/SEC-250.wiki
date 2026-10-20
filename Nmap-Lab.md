# Nmap lab

## Deliverable 1: Create a table with the options and descriptions of what the options in nmap do.
|Flag|Purpose|
|---|---|
|`-O`|Operating system detection. Attempts to discover the operating systems on the remote machines|
|`-sV`|Version detection. Attempts to find the version of the service running on the ports
|`-T4`|Timing template
|`-F`|Fast scan. Only scan ports that are named in the nmap-services file
|`--version-light`|This makes scanning faster but less likely to identify services


## Deliverable 2: Fill out the following questions with screenshots for all of the hosts you scanned.
<img width="455" height="434" alt="image" src="https://github.com/user-attachments/assets/61b225ef-d665-4a70-bb87-daccf54cb8d3" />

- What is the IP?
  - 10.0.17.7
  - 10.0.17.8
- What ports were open?
  - None for all
- What services were running on open ports?
  - N/A
- What is the OS?
  - It says there are too many fingerprints to match this host to specific OS details for both hosts
- How many filtered ports were there?
  - 0
  - 100
- How many closed ports were there?
  - 100
  - 0

<img width="406" height="396" alt="image" src="https://github.com/user-attachments/assets/872324a7-e86f-461c-a304-6cb0fa4f6611" />
<img width="455" height="447" alt="image" src="https://github.com/user-attachments/assets/7be58451-d8e7-49c9-b5ee-c5f22e333c3c" />

## Deliverable 3
- What additional information could you find out about the services the hosts were running?
  - It is a Linux 2.4.21 machine. It does not show any services shown.
<img width="337" height="274" alt="image" src="https://github.com/user-attachments/assets/9fd8e975-6604-4d5f-b80c-e02c2dd57479" />

- What port number do you see, and can anyone else in the class see it? Be sure to include screenshots.
  - I do not see any port numbers.

<img width="349" height="227" alt="image" src="https://github.com/user-attachments/assets/bf9fc17b-fd2f-4bfb-9fb0-e8346190c929" />


## Deliverable 4

- Filter for TCP traffic during your Quick Scan Plus. Do you see a full 3-way handshake on any ports? What does the presence or absence of a handshake tell you about whether a port is open or closed?
  - No. I see a bunch of SYN, followed by RST + ACK packets.
<img width="455" height="129" alt="image" src="https://github.com/user-attachments/assets/96f7fd92-5dc2-4367-b4d2-2dbb1db4d025" />

- Can you find the netcat traffic in your capture? What port does it appear on, and what protocol is it using?
  - For the other machine, it runs on port 5555. It uses TCP.
- If you were a defender reviewing this capture without knowing a scan had occurred, what would alert you that a scan was happening? List at least two indicators.
  - There are a bunch of requests sent to the same machine
  - I see a lot of TCP RST + ACK packets
- Export a screenshot of the packet capture timeline. What does the traffic volume tell you about how "loud" an NMap scan is?
  - The amount of traffic generated shows that an nmap scan is “loud”. This causes a lot of traffic to be generated and sent to the client. 
<img width="455" height="271" alt="image" src="https://github.com/user-attachments/assets/1fe7b221-a524-4249-9a3d-a97e915ca973" />


## Deliverable 5: Research & Reflection
1. From what you saw, what do you believe are the top 3 security risks on the scanned systems? How would you begin to address these vulnerabilities?
  1. Unauthorized access to services running on the ports. Make sure the services are secured properly.
  1. Identification of services and systems. Make sure systems and services are up to date. The risk of this is that learning the versions of the services could allow for exploiting known vulnerabilities.
denial of service.
  1. Sending repeated requests to the machine could result in a denial of service. To prevent this, a load balancer or firewall could be placed in front of it.
1. How does network scanning help both attackers and defenders? What does this tell you about regular security audits?
  1. Attacks can identify systems and services. With this, they can exploit known vulnerabilities and zero-days to gain access to services. Defenders can scan the network to get an idea of what is happening on the network. They might be able to defend against threats and be proactive. Regular security audits are important in preventing threats.
1. What are the key differences between “Quick scan plus” and “Intense scan plus UDP”, and when would you use each in a real world scenario?
  1. QSP only checks a few ports and is TCP only. Intense scan will scan all ports, and will use UDP as well.
1. Why do you think some ports show as “filtered” instead of “open” or “closed”? What does this tell you about network configuration?
  1. Filtered ports are ones that nmap sent a request to but was unable to determine whether it was open or not. This means that some networks and devices will block traffic instead of rejecting it.
1. Why is it important to only scan networks and systems you have permission to scan? What could be the consequences of doing so unauthorized?
  1. It can cause a lot of traffic. Scanning can also reveal what systems and services are being used. This can be a security risk. Unauthorized scanning can result in actions being taken against you. You might lose permission to access the network or access a computer. There might also be disciplinary actions taken against you if this is a work or educational institution.
