We will be delving in deeper on VPCs.

## How can one host within a VPC any services that need to be public?

-- a VPC is within a public cloud. A person would simply not place it into the private area, or provide a tunnel to it. Subnets, VLAN, VPNs, etc.

## What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?

-- Seb servers, load balancers, content delivery networks, public apis. For the private side you are looking at internal apis, application srevers, database servers, accounting servers etc.

## What are the trade-offs of using a VPC vs traditional infrastructure

-- Limited control over the actual infrastructure, naivety with the amount of security VPCs provide without your active participation, vendor locked, and interuptions from the providers internet services are a few.

## Things to learn

-- The subtle differences between a private network where portions are made public and a public network where some portions are made private... Is there one or is VPC just more focused on one side than the other?

-- Resources: https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/ // ChatGPT https://chat.openai.com/share/5e903e11-329d-4cce-be19-cffdcb9ebc8c