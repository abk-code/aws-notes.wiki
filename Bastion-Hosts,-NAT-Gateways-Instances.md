Bastion Hosts, NAT Gateways/Instances and NACL

* EC2 instances that are in public subnet which are at the perimeter of VPC
* Need to login here first before we login to other private EC2 instances. 
NAT Gateways & NAT instances.
* There will be need for the EC2 instances to get OUTGOING internet access (not coming in from outside).
    * NAT is method of remapping source IPs or destination IPs.
    * There are mainly 2 ways for network address translation. 
        * STATIC NAT (SNAT) : One Private IP  is mapped to public IP (IGWs do this, 1:1)
        * Dynamic NAT has 1 to many relationship. A range of private IP addresses are mapped to one or more public IPs (Used by home router and NAT gateways).
            * NAT gateways are typically given single Elastic Static IP address.
                * For true HA, you need to have as many number of NAT gateways as number of AZs in VPC.
            * NAT instances are nothing but EC2 instances in public network and configured to do DNAT.
                * There is administration overhead for  NAT instances  
    * NAT Gateway is not HA by nature
        * One NAT Gateway / AZ is required
        * NAT Gateway is session based product. 
        * NAT g/w has 5Gb/s bandwidth up to 45Gb/s. 
        * 


NACL are security feature
* Operate at Layer 4
* Stateless. 
* NACLs control data traffic that crosses subnet.
* Has rules
    * Type / protocol / port (range) / IP 
    * Lower rule number, higher priority
    * * is a default deny rule. 
    * If the match (with rule happens) , the action is done and processing NACL stops. 
* The default NACL that gets created for every VPC , also has rule 100 that allows all traffic.
* They are harder to manage. 
* NACL can’t use AWS resources like EC2 instances. 
* Inbound rules
    * Apply to traffic that is entering the subnet.
* Outbound rules
    * Apply to traffic that is going outside the subnet. 
