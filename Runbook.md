
**RUNBOOK**

Purpose: The goal of this project is to configure a template vm that can be use to create multiple instances of the vm to scale in different region. This is to insure that the environment has high availability across different availability zones in the event of a failure. (99.999 uptime)

Prerequisites: VPC, Region,  Instance template

Step-By-Step-Instructions:

**Create Instance Template/ Autoscalling**
1. Under the compute engine drop down select **Instance template**
2. At the top of the screen select create  **Instance template**
- Name your template
- Location : Regional
- Firewall: Allow HTTP traffic
- Go to advance options ——> Networking
- Network Tags needs to say **http-server**
-  Make sure you are in your default vpc or a vpc of your choice
- Scroll down to management ——> Add a startup script under automation
- Hit create
### Now that we have a template we are going to create an instance from that template ### 
3. Go to create instance
- Select create VM from … at the top of the page
- Select  instance template and select the template you created
- Hit create
- Make sure you can SSH into your new server
- copy the external IP of your system and paste it into a browser 

####  You should now be able to see the the web page from the created template ####

If you want to deploy multiple instances of your VM template do this:

4. Go to compute from the menu bar on the left and select instance groups 
- Select create instance group
- Name your instance group and give a description
- select the template you created
- select the number of instances (Example: 3) 
- Select Location: Select multiple zones, select the region you want and the zones
- Target Distribution shape: Balanced
- VM instance lifecycle: Repair Instance
- Autohealing: Health check ————> Create a health-check
			- Name your health check
- Select regional, select region you want, turn on logs,  select save 
- Create

Verification: gcloud compute instance-groups managed list-instances [INSTANCE_GROUP_NAME] --zone [ZONE]
Rollback Plan: N/A