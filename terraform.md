Mandatory arguments for a VM: 
Authenticate to GCP with a Provider block, VPC network block, subnetwork with ip range, router block, NAT router block, firewall block, compute instance block

To output the internal and external IP address you need to use the output block with a description and value

Two non-required argument:
1. Backend.tf file is used to to configure a bucket that stores your terraform state file with the backend block
2. An output block isn't required but it allows the engineer to access config data without logging into the system to retrieve information.

If i had to create a vm with the centOS stream 10 image, the first thing I would do is go to the terraform registry website to get the correct formatting.

The name argument is an input argument used to identify the resource, while the ID is a unique identifier. The self link attribute provides the full path to the resource.

