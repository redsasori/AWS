Communication between VPC Across Regions.
![[Pasted image 20250805093729.png]]

## VPC Peering Steps:

**Single Region Connectivity with different AZ**
1) Create 2 VPC with different CIDR range in one region (North Virginia)
2) CIDR Range 1: 10.0.0.0/16(App Server), CIDR Range 2: 172.16.0.0/16(Web Server).
3) Configure security group for each VPC to allow all traffic from Anywhere IPV4(only for test ENV).
4) Create Instances for each VPC with their respective security groups.
5) Create a new VPC peering connection for App to Web Connection.
6) Change the route table for the App Server VPC add the peering connection to it with the respective server CIDR.

**Multi-Region Connectivity** 
1) Steps same as above.
2) Create a new VPC in Ohio Region
3) Name it as DB Server give it a CIDR range of 192.163.0.0/16
4)  Configure security group for the VPC to allow all traffic from Anywhere IPV4(only for test ENV).
5) Create Instances for the VPC with it's respective security group.
6) Create a new VPC peering connection for DB(Ohio) to App(North Virginia) Connection.
7) Change the route table for the DB Server VPC add the peering connection to it with the respective server CIDR.

![[Pasted image 20250805104221.png]]