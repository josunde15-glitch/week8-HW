
**RUNBOOK**

Purpose: The goal of this project is to configure an application Loadbalancer that uses a Multiple Iinstance Group as a backend. Also configure a health check.

Prerequisites: VPC, Region,  Instance template, Instance template, MIG

Step-By-Step-Instructions:

Creating a Load Banlancer



######## Create Instance template before adding it to your load balancer #######

1. Create a global instance template
			
	- Name your template
	- Location : global
	- Firewall: Allow HTTP traffic
	- Go to advance options ——> Networking
	- Network Tags needs to say http-server
	-  Make sure you are in your default vpc or a vpc of your choice
	- Scroll down to management ——> Add a startup script under automation
	- (use superA startup script)
	- Hit create

### Now that we have a template we are going to create an instance from that template ### 

2. Go to create instance
	- Select create VM from … at the top of the page
	- Select  instance template and select the template you created
	- Hit create
	- Make sure you can SSH into your new server
	- copy the external IP of your system and paste it into a browser 

####  You should now be able to see the the web page from the created template ####


If you want to deploy multiple instances group of your VM template do this:


3. Go to compute from the menu bar on the left and select instance groups 
	- Select create instance group
		- Name your instance group and give a description
		- select the template you created
		- select the number of instances (Example: 3) 
		- Select Location: Select multiple zones, select the region you want and the zones
		- Target Distribution shape: Balanced
		- VM instance lifecycle: Repair Instance
		- Autohealing: Health check ————> Create a healthcheck
			- Name your health check
			- Select reginal, select region you want, turn on logs,  select save 
		- Create 

Load Banlancer

1. Search load balancer in the search bar
2. Select create a load balancer
3. Select Application load balancer (Layer 7) ————> NEXT
4. Select Publicly facing ——————> NEXT
5. Global or Regional: Select Global ———> Select NEXT
6. Load Balancing Generation: Select Global ———> CONFIGURE
7.  load balancer name:

8. Frontend configuration:  
		- Name 
		- Description
		- Protocol : http 
		- IP version: IPv4 
		- IP Address: Ephemeral
		- Port: 80     (In real life this port will be 443 https)
		- HTTP keep alive timeout: 30 seconds
		- Done

9. Backend configuration:
		- Select backend services
		- Create a backend service
			- Name 
			- Description
			- Backend type: Instance Group		
			- Protocol : http 
			- Named Port: http
			- Timeout: 30
			- IP Address Selection policy: only IPv4
			- Health Check: Create a health check
				- Name: 
				- Description:
				- Protocol : TCP
				- Port: 80
				- Turn logs ON
				- Health Criteria
					- Check Interval: 10 seconds
					- Timeout: 30 Seconds
					- Select Create
			- IP stack Type: IPv4
			- Select Instance Group (Create one if you don’t already have one)
			- Port Number: 80
			- Balancing mode: Utilization
			- Uncheck Cloud CDN
			- Cloud Armor (WAF) - Default Security Policy and leave everything default
			- Create
		- Create Backend Bucket
			- Name: 
			- Description:
			- Cloud Storage Bucket: Select one 
			- Cloud CDN (Uncheck)
			- Create
		- Routing Rules
			- Simple host and path rule
			- Host and Path Rules: Select Backend (you can remove one if error)
			- Review and Finalize ———————> Create

		- To access the load balancer type the LB IP-address into the browser : http://34.12.4.56/

		

Verification: gcloud compute instance-groups managed list-instances [INSTANCE_GROUP_NAME] --zone [ZONE]
Rollback Plan: N/A 