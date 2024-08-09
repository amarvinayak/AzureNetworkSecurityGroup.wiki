Management Network

Network Security Group can be assigned to subnet level or to Virtual Machine Network Interface (NIC)

Security Group will determine what traffic to check is that going to be web traffic, connectivity to database, web, internet, etc.

Inbound and Outbound Network Security Rules with in NSG

Priority - Lower the no takes the precedence and 

Type of Traffic - Port, protocol, Source and Destination (Granular definition of the traffic that need to be allowed or denied)

When the rules are matched no further rules are processed
Source or destination we can punch in IP Address, Rules or specific operations such as SSH to Linux M/C, you can use service tags, application security groups
The source can be Azure LB, Virtual Network or Any(*)

The default rules cant be deleted or overridden

As a best practice Override the default rule example (Allow, Allow, Allow) will allow all traffic which can be overridden to precedence the default 
