**Load Balancer** 
 
 **How does load balancing contribute to Fault tolerance? What about high availability?**

Load balancing contributes to fault tolerance by ensuring servers aren't overloaded with requests and does periodic health checks. It also contributes to high availability by ensuring servers aren't overwhelmed with request which ensures server availability.

**Do global load balancers decrease latency for end users? Why or why not?**

Yes, because the global load balancer distributes loads world wide while the traditional load balancer distributes loads only to one data center.

**What are LB health checks for? Do we always need them? Is a LB different from a reverse proxy?**

Health checks insures load balancers aren't sending traffic to bad/unresponsive nodes. Yes, a load balancer and reverse proxy have different goals. Load balancer distributes traffic while a reverse proxy manages and controls secure traffic. 

**What are LB routing rules and URL maps for? Give an example or two of them in use.**

URL maps determines where web requests should go based on the content of the URL. Routing rules live within URL maps and define specific actions taken when a match is found. Examples:In a microservices setup, you might have different teams managing the "Checkout" service and the "Product Catalog" service. You use a URL map to split traffic based on the URL path. If you operate globally, you might use different hostnames for different regions. The URL map can look at the "Host" header to decide which regional backend handles the request.

 **Explain what an anycast IP address is used for in the context of a global load balancer.**

An Anycast IP address is a routing methodology where a single IP address is assigned to multiple physical servers located in different geographic regions. Instead of routing traffic to a specific destination, it directs the user's request to the closest node based on the network topology.


**Cloud Armor**

**What does cloud armor offer? Why is it used in the first place?

Google Cloud Armor is a network security service that provides DDoS protection and a Web Application Firewall to safeguard your applications and websites from web-based threats before they ever reach your backend.

 **What layer in the OSI model does it operate at? Why is this important and how is this firewall different from VPC firewall rules?**

It operates on layer 7 (application) of the OSI model. It provides defense against DDoS attacks. This protects against web (layer7) traffic while firewall rules protects against access into layer 3 & 4(network and transport layer).

**** What are rate based rules for?****

Rate based rules act as a digital speed limit. Their primary purpose is to protect your applications and infrastructure from being overwhelmed by a high volume of requests from a single source.

**What is reCAPTCHA and how does it relate to rate based rules?**

reCAPTCHA is a security service from Google designed to distinguish between human users and automated bots. By combining the rate based rule with reCAPTCHA you create a dynamic defense system.

**Cloud CDN**

**What are POPs used for?**

POP (Point of Presence) is a physical location or data center designed to sit between a user and the origin server where a website is actually hosted.

**What kind of files are served with Cloud CDN?**

CDS serves Static Web Assets, Media and Video, Dynamic Content

**What services can be used with cloud CDN for the source of content (the origin)?**

Google Cloud Storage is the most common use case for static content. Compute Engine if you are running a web server on a VM.

**Does Cloud CDN help protect against any types of malicious actors or cyberattacks? Explain.**

Yes, it protects against DDoS attacks. When an attacker floods a site with traffic, a CDN absorbs that volume across its entire global infrastructure rather than letting it hit a single origin server. Without a CDN, your server's IP address is often publicly visible. Malicious actors can use this to launch direct attacks.


**Should an enterprise always use cloud CDN? Why or why not?**

It depends on if it meets the need of that organization based on cost. Using one when you don’t need it can add unnecessary cost and architectural complexity.


**What is TTL and how does it control content “freshness”?**

Time to Live acts as an expiration timer for data. It tells a system exactly how long a piece of information should be considered valid before it needs to be refreshed or discarded.