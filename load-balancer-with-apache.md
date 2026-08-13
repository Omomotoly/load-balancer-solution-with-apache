# Load Balancer Solution With Apache

## Introduction

# Apache Load Balancer Solution for High-Availability Web Architecture

## Project Overview & Core Concepts

Running a growing web application on a single server presents a significant operational risk. If user traffic spikes or that single instance experiences hardware failure, the entire application goes offline—resulting in downtime, degraded performance, and a poor user experience.

### Understanding Scalability

To handle increasing traffic demands, systems must scale:
* **Vertical Scaling (Scale Up):** Upgrading a single server with more CPU and RAM. However, this approach quickly hits physical hardware limits and costs.
* **Horizontal Scaling (Scale Out):** Distributing the workload across multiple web servers. This allows an infrastructure to expand almost indefinitely to handle peak loads.

---

### Everyday Analogy: The Bank Teller

Imagine walking into a busy bank with only a single open teller window. As a long line forms, wait times soar, and if that teller takes a break, all service halts. 

A **Load Balancer** acts like the bank's queue manager standing at the front door. Instead of letting everyone crowd one window, the manager smoothly routes waiting customers to multiple open teller windows as soon as one becomes free. This eliminates long queues, maximizes efficiency, and ensures operations continue seamlessly even if one teller steps away.

---

### What Was Built

In this project, an **Apache HTTP Server** was deployed on an Ubuntu EC2 instance to act as a Layer 7 Load Balancer. Key achievements include:

1. **Traffic Distribution:** Configured Apache to evenly route incoming HTTP requests across two RHEL (Red Hat Enterprise Linux) backend web servers hosting the Tooling application.
2. **Local DNS Mapping:** Simplified backend server management by leveraging the `/etc/hosts` file for internal name resolution instead of relying on raw IP addresses.
3. **Verification & Testing:** Validated active load balancing across both target instances, achieving fault tolerance, zero single points of failure (SPOF), and consistent high availability.

![alt text](images/architecture-diagram.png)

The diagrame below shows the architecture of the solution

## Goal

Deploy and configure an Apache Load Balancer for Tooling Website solution on a separate Ubuntu EC2 instance. Make sure that users can be served by Web servers through the Load Balancer.

## Prerequisites

Ensure that the following servers are installedd and configure already.

   * Two RHEL9 Web Servers
   * One MySQL DB Server (based on Ubuntu 26.04)
   * One RHEL9 NFS Server

## Step 1 - Configure Apache As A Load Balancer

1. Create an Ubuntu Server 24.04 EC2 instance and name it Project-8-apache-lb

![alt text](images/1.png)

2. Open TCP port 80 on Project-8-apache-lb by creating an Inbounb Rule in Security Group

![alt text](images/2.png)

3. Instal Apache Load Balancer on Project-8-apache-lb and configure it to point traffic coming to LB to both Web Servers.

### i. Install Apache2

Access the instance

```
ssh -i "mean-key.pem" ubuntu@ec2-13-222-65-22.compute-1.amazonaws.com
```

![alt text](images/3.png)

Update and upgrade Ubuntu

```
sudo apt update && sudo apt upgrade
```

![alt text](images/4.png)
![alt text](images/5.png)

Install Apache

```
sudo apt install apache2 -y
```

![alt text](images/6.png)

```
sudo apt install libxml2-dev
```

![alt text](images/7.png)

### ii. Enable the following modules

```
sudo a2enmod rewrite
sudo a2enmod proxy
sudo a2enmod proxy_balancer
sudo a2enmod proxy_http
sudo a2enmod headers
sudo a2enmod lbmethod_bytraffic
```

![alt text](images/8.png)

### iii. Restart Apache2 Service

```
sudo systemctl restart apache2
sudo systemctl status apache2
```

![alt text](images/9.png)

### Configure Load Balancing

i. Open the file 000-default.conf in sites-available

```
sudo vi /etc/apache2/sites-available/000-default.conf
```

ii. Add this configuration into the section <VirtualHost *:80> </VirtualHost>

```apache
<Proxy "balancer://mycluster">
BalancerMember http://172.31.29.216:80 loadfactor=5 timeout=1
BalancerMember http://172.31.18.110:80 loadfactor=5 timeout=1
ProxySet lbmethod=bytraffic
# ProxySet lbmethod=byrequests
</Proxy>

ProxyPreserveHost on
ProxyPass / balancer://mycluster/
ProxyPassReverse / balancer://mycluster/
```

![alt text](images/10.png)

iii. Restart Apache

```
sudo systemctl restart apache2
```

![alt text](images/11.png)

bytraffic balancing method with distribute incoming load between the Web Servers according to currentraffic load. The proportion in which traffic must be distributed can be controlled bt loadfactor parameter.

Other methods such as bybusyness, byrequests, heartbeat can also be adopted.

### 4. Verify that the configuration works

i. Access the website using the LB's Public IP address or the Public DNS name from a browser

![alt text](images/12.png)

Note: If in the previous project, /var/log/httpd was mounted from the Web Server to the NFS Server, unmount them and ensure that each Web Servers has its own log directory.

### ii. Unmount the NFS directory

Check if the Web Server's log directory is mounted to NSF

On each Web Servers, run:

```
mount | grep httpd
```

![alt text](images/13.png)
![alt text](images/14.png)

If you see something like this:

```
172.31.x.x:/mnt/logs on /var/log/httpd type nfs4 (...)
```

Then unmount it on both web servers:

```
sudo umount -f /var/log/httpd
```

If the directory is busy, the services using it needs to be stopped first.

```
sudo systemctl stop httpd
```

After that, restart Apache on each web server:

```
sudo systemctl restart httpd
```

iii. Open two ssh consoles for both Web Server and run the command:

```
sudo tail -f /var/log/httpd/access_log
```

Wbe Server 1 access_log

![alt text](images/15.png)

Wbe Server 2 access_log

![alt text](images/16.png)

iv. Refresh the browser page several times and ensure both Web Servers receive HTTP and GET requests. New records must apear in each web server log files. The number of request to each servers will be approximately the same since loadfactor is set to the same value for both servers. This means that traffic will be evenly distributed between them.

Web Server 1 access_log

![alt text](images/17.png)

Web Server 2 access_log

![alt text](images/18.png)

## Optional Step - Configure Local DNS Names Resolution

Sometimes it is tedious to remember and switch between IP addresses, especially if there are lots of servers to manage. It is best to configure local domain name resolution. The easiest way is use /etc/hosts file, although this approach is not very scalable, but it is very easy to configure and shows the concept well.

Configure the IP address to domain name mapping for our Load Balancer.

Open the hosts file

```
sudo vi /etc/hosts
```

Add two records into file with Local IP address and arbitrary name for the Web Servers

![alt text](images/19.png)

Update the LB config file with those arbitrary names instead of IP address

```
sudo vi /etc/apache2/sites-available/000-default.conf
```

```
BalancerMember http://Web1:80 loadfactor=5 timeout=1
BalancerMember http://Web2:80 loadfactor=5 timeout=1
```

![alt text](images/20.png)

Try to curl the Web Servers from LB locally

```
curl http://Web1
```

![alt text](images/21.png)

```
curl http://Web2
```

![alt text](images/22.png)

Remember, This is only internal configuration and also local to the LB server, these names will neither be 'resolvable' from other servers internally nor from the Internet.

## Conclusion

The mod_proxy_balancer module in Apache HTTP Server offers robust features for load balancing, including support for sticky sessions, health checks, and various load balancing algorithms. Properly configuring these options ensures high availability, scalability, and reliability for web applications.