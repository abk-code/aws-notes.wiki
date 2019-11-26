VPC - peering  and endpoints.


VPC Peering.
- Allows direct communication between VPCs (two isolated VPCs)
- Services can communicate using private IPs from VPC to VPC
- Can span. AWS accounts and regions  (with limitations).
- Data is encrypted and transits via AWS global backbone (low latency, high bandwidth)
- VPC peers are used to link 2 VPS at layer 3: company mergers, shared services , vendor audit
- Uses an object called “Peering connection”.
Limitations
- VPC CIDR blocks can’t overlap
- No transitive routing
- Routes are required both sides.
- NACL and SG can be used to control access
- SG can be referenced
    - SGs can  be cross accounts same region
    - SGs can NOT be cross region.
- IPv6 is not supported cross region
- DNS resolution to private IPs can be enabled but setting is needed on both sides. 
- 


VPC Endpoints
- Are Gateway objects created VPC.
- Instances inside VPC to connect AWS public services without the need for the VPC to have attached IGW and be public.
- 2 types of endpoints
    - Gateway endpoints : Can be used for DyanmoDB and S3
        - They use prefix-lists 
        - Added to specific route table and they are more specific types of routes. 
        - They don’t use DNS
        - Gateway endpoints are Highly available in a region.
        - Instance > Route Table / prefix list > Gateway Endpoints > AWS services.
    - Interface endpoints : Can be used for everything else (SQS, SNS).
        - They use DNS.
        - Need to explicitly set which AZ/subnet you need to create one. 
        - Interface Endpoints can be controlled using SGs. 
        - Instance > Resolve private endpoint DNS / Endpoint DNS > Interface Endpoint > AWS services. 

- When to use VPC endpoints
    - If the entire VPC is private with no IGW
    - If specific instance has no public IP/NATGW and needs to access public services
    - TO access resources restricted to specific VPCs or endpoints (private S3 bucket). 


IPv6
- It’s an option and not enabled by default.
- To use it, first request an IPv6 allocation.
- Allocated ::/56 CIDR range. 
- IGW fully support IPv4 and IPv6.
- IPv6 - every address you assign is publicly routable. 
- Limitations and considerations
    - DNS names are not allocated for IPv6
    - Elastic IPs are not 


Egress ONLY internet gateways
- Provide IPv6 instances with outgoing access to the public internet using IPv6 
- Prevent the instances being accessed from the internet
- NAT isn’t required with IPv6 and NATGW are NOT compatible with IPv6.
