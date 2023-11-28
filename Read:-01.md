Today we went over the OSI model and had work within wireshark to complete.

Reading:

## What does “OSI” stand for?

-- International Organization for standardization

## List the 7 layers of the OSI model and what each one is responsible for.

-- Physical Layer: Responsible for the physical connection between devices.
-- Data Link Layer: Node to node delivery of the message, ensures error-free transmission.
-- Network Layer: Transmission of data from one host to another located in a diff network.
-- Transport Layer Segmentation and reassembly, service point addressing
-- Session Layer: Establish, maintenance, and termination. Synchronization and dialog controller.
-- Presentation Layer: Translation, encryption/decryption, and compression
-- Application Layer: Network virtual terminal, FTAM, mail services, directory services.

## Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean? 

-- 1-3 are hardware 4-7 are software. One deals with devices, one with protocols.

## How can the OSI model be used in troubleshooting?

-- Most likely due to the fact OSI methodology organizes 7 layers which should lend itself to troubleshooting by each layer being responsible for segmented duties. 1-3 are phys, and 4-7 are software. This should allow you to know which layer to look into for specific issues.

## What is Wireshark? 

-- A tool to drill down into packet information at a very detailed level. It is a network protocol analyzer. 

## What is a packet?

-- Discrete unit of data

## What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?

-- Packet Capture/Filtering/Visualization: if we can capture data discreetly, only look at the specific information we want, as well as look at both sides to obtain a holistic picture, so can those of nefarious origins.

## Resource used: 
-- https://www.geeksforgeeks.org/open-systems-interconnection-model-osi/#
-- https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it

## Things I want to know more about:

-- Apparently I need to learn a lot more about the ins and outs of Wireshark. It seems to be an essential tool for a cybersecurity professional to learn.