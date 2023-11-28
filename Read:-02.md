Readings: Network scanning with NMAP


## What is a port? Describe it with an analogy that would help a family member understand.

-- They are the location where networking communication begins and ends. Think of it as the driveway in front of your house. If you park your car there, it is both the beginning and end of your trip. Or, the outlet where you plug in your device. 

## What does a port scanner send to a port to check the current status?

--Sends a request to connect.

## When a port scanner sends a request to connect, what are the three possible responses? Describe them.

-- Open, accepted. It means that it is open and your connection is accepted.
-- Closed, not listening. It means the port is not available for your connection.
-- Filtered, dropped, blocked. No response from the port. Not even accepting applications.

## What is the difference between TCP and UDP?

-- UDP is faster and used for speed. TCP is reliability based, and is slower as a result. Think Zoom runs on UDP and TCP is for applications like email. 

## List and describe the ports used for the following:

-- Telnet: Telecommunication network protocol, 23 is used with no encryption

-- SSH: a more secure protocol that uses 22 which provides a more secure transmission.

-- DNS: Domain name system, uses port 53 and converts the name of a website to its ip address.

-- SMTP: Simple mail transfer protocol, uses port 25. If encrypted probably uses port 587.

-- HTTP: Hypertest transfer protocol, which uses port 80 as default. It is used my websites.

-- HTTPS: Hypertext transfer protocol secure, over port 443. Used by most web servers.

-- RDP: Remote desktop protocol which uses port 3389 most times.

-- Ping: Uses ICMP to test the reachability of a IP. The Ping command does not utilize ports the way the rest of these do. It sends packets directly to the IP.

## Things I want to know more about:

-- More about networks and security in general. The more I learn the more interested I am in these subjects. I have started to listen to cyber security podcasts to grow my general knowledge, and am amazed at how many breaches there are daily in the world. 

Resources Used: https://www.varonis.com/blog/port-scanning-techniques/ // ChatGPT: https://chat.openai.com/share/e41a2976-2223-477a-87bc-fb661ec14ff9 // https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/