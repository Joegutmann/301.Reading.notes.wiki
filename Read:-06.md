It appears we will be diving deeper into NATs, and the uses for them.

## What is the main purpose for implementing NAT on a network?

-- Allows multiple devices to connect to the internet on a single connection.

## At what layer of the OSI model does NAT happen?

-- From what I can tell both Layer 3 and 4 play parts with making a NAT possible.

## What happens to packets when NAT runs out of addresses in the pool of available IPs?

-- Packets will be dropped and ICMP host tosses you a host unreachable packet. 

## What disadvantage does using NAT pose for routers?

-- May cause delays, some apps won't work with a NAT, tunneling protocol issues, forces the router to play with port numbers.

#Things I want to know more about

-- As always, I need to become more familiar with the OSI model. NAT's also seem important, and I will need to learn more about them as well.

-Resources: https://www.geeksforgeeks.org/network-address-translation-nat/#