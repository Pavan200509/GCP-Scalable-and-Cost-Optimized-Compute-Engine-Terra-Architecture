# Compute Engine
A Virtual Machine/Compute Engine is a basic and important block in Cloud Computing that is virtual representation of a physical computer. It is used to host websites, run applications, process data, run algorithms/logics, run databases, run tools etc. The basic components provided in VM are CPU, RAM, Storage, and Network.

# Hypervisor
Hypervisor is a software that sits between the physical server and virtual machines. This Hypervisor divides the resources of physical servers such as RAM, Storage, and CPU into multiple pieces and provides them to multiple virtual machines.

# Instance Template
It is a reusable VM configuration blueprint that contains the basic configuration data required to build a VM like OS type, Image/Boot Disk data, Machine Type, startup script, service accounts, Network, subnet, and firewall configurations.
Instead of creating similar VM's multiple times, with the help of Instance Template we can create the template once and reuse it multiple times. For example: Create 10 VM's with same configuration.

# MIG (Managed Instance Group)
How MIG plays a crucial role in Instance Template?
If an Instance Template is created, then to configure/manage VM's from it a MIG is mostly used. MIG is basically a VM lifecycle management service. It takes care of:
* building VM's
* maintaining VM count
* recreating destroyed VM's
* auto healing VM's
* rolling updates in VM's
* autoscaling VM's
* managing VM lifecycle
Suppose a startup script or image is updated in the Instance Template, then MIG can automatically replace the existing VM's with new updated VM's when Rolling Update is triggered.
MIG is also a managed service in Google Cloud Platform.
MIG also plays a great role in Load Balancer environments. MIG monitors the load, auto scales the VM's, auto heals the VM's, performs health checks, and helps the Load Balancer distribute traffic across healthy VM instances.

# Preemptible VM
In case if we want a VM for temporary use like batch processing, CI/CD runs, data processing, testing, or background jobs, then it is better to create and use a temporary VM that is cheaper rather than creating a normal VM and paying high cost for temporary use. This concept is called Preemptible VM (also called Spot VM in newer GCP terminology).
These VMs are much cheaper compared to normal VMs because Google can terminate/reclaim them anytime when resources are required elsewhere.
Usually Preemptible/Spot VM's are used together with MIG and Autoscaling because if one VM gets terminated, MIG can automatically recreate another VM and maintain the required instance count.

# Auto Scaling
One of the important concepts in Google Cloud Platform that is used to automatically increase/decrease the number of VM's according to metrics is called Auto Scaling.
This is mainly done with the help of:
* MIG (Managed Instance Group)
* Instance Template
* VM Instances
This concept is mostly used in Load Balancer environments.
When there is high traffic coming to the Load Balancer, then MIG manages the load by creating multiple VM's automatically using Auto Scaling, by taking the Instance Template as the basic building block for creating VM instances.
Actually metrics like:
* CPU utilization
* high network input/output traffic
* queue size
* memory utilization
* load balancer traffic
are monitored by the Autoscaler.
Based on these metrics, the Autoscaler works together with MIG to create/remove VM instances automatically, so that:
* application performance is maintained
* high availability is achieved
* cost-effective architecture is created.

# LAB (Instance Template + Preemptive VM + MIG + Auto Scaling + LB)

# About Lab

IN Load Balancer, It only take the responsiblility of distributing traffic, Routing. But for managing the scaling, healing, re built, Roling Updates a backend type is required. As we discuss MIG do all these VM management functionalities, So MIG is used as backend type of LB, But also there are alternatives like unmanaged Instaance Group (Auto scaling, healing, re building should be managed manually), Network Endpoint Group (NEG - without using VM's LB directly sends the traffic to pods, container, specific IP's, Cloud Runs), Server less Backend (LB directly sends traffic to cloud run/App Engine/Cloud Function). 

So now we configure Template Instance that creates Preemptive VM's, An LB with MIG as backend Type to Auto Scale.

# AIM -
To create an Architecture that is cost optimized and highly available behaviour for an Application.

# Flow
When a traffic reaches the Load Balancer (An entry point) with high load then it route the traffic and distribute them to all backend servers. At the same time the MIG will check the matrix like CPU/Memory over utilization or health check'f of backend VM's and Auto Scale by using pre configuered Instance Template. Also auto heal the failed VM's. So the application will be highly available and also as the VM's being used are preemptive the architecture is cost effective.
