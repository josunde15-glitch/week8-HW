**What is the difference between high availability and fault tolerance?**

Hi availability is keeping 99.99% uptime, ensuring system infrastructure remains in operation 24-7. Falt tolerance is basically redundancy within our infrastructure system, example: having multiple NIC cards on a VM in the event one fail would be an example of fault tolerance. I think high availability should be the goal because it encompasses fault tolerance within it.

**Explain the difference between autoscaling and elasticity. What is vertical and horizontal autoscaling? Is one better? Are they feasible on prem?** 

Autoscaling and elasticity are very similar but the goal is different. Autoscaling is adding and subtracting resources based on need while elasticity focuses on optimizing cost. Horizontal autoscaling basically adds more machines while vertical scaling adds more resources to a single system like more CPU's or RAM. Neither is better than the other, it just depends on what your goal is. Not as feasible on prem with physical devices because hardware devices need to purchased and installed to increase capacity.

**Explain what the difference between managed and unmanaged instance groups?**

Managed instances scale automatically and are highly available while unmanaged instances vary in machine types and doesn't offer autoscaling or healing.

**Explain the different use cases for health checks used by applications (in instance groups) and health checks used by load balancers. Can they be the same? Are they different API calls? Should they be the same?**

Health checks in instance groups are for repairing damaged instances and replacing them with new instances. Health checks in load balancers direct traffic from unhealthy nodes. The concepts are the same but the functions are different. They do use the same api calls. 

**Explain in a few sentences what the 3 tier architecture is and how it relates to what you are learning?

A three tier architecture consists of a presentation, application and data tier. Presentation is what the user sees on the screen and can interact with the application through inputs. Application layer processes data from the user and the database in tier three. The data tier consists  of a database that houses the application information
