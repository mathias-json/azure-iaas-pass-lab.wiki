**# Welcome to the azure-iaas-pass-lab wiki!**

_I made this repository, in my journey of understanding and learning about the cloud, to see how resources are created and used in cloud environments. Cloud Computing has really become a new found interest for me with IT, even though I am still studying cyber security; the concepts are as equally as important especially in computing I think; businesses would like to safely and efficient operate in a manor that allows them to work at scale and stay connected with their own resources constantly available to them._

_The aim for this small lab project is to use the the Azure platform to deploy an IaaS & PaaS that is operational._

---

I made an account on the azure portal site which is where i go to for managing everything to do with the cloud

I have also set myself budgets in the cost management settings; a big part of cloud also involves the cost of products used which is why companies need to know whether they need to scale up or scale down to match their needs

The next step within the azure console is to create an instance; these are just the specifications of the virtual machine that we be deployed for use as the server; the machine will also be a linux machine with very basic firewall rules

I have been able to configure and deploy an instance — I have also obtain the instance’s private key as well as open port 22 for:

- accessing network devices and the cloud instance
- pulling and pushing code to and from repositories
- routing other traffic through the tunnel

✅ **_Infrastructure as a Service has been deployed!_**

The next thing I needed to setup was an azure storage account with the resource group. The storage account is a very simple resources used for storing files and static content. I have applied it to the resource group, given it a unique name and region separate to the VM.

When deploying these cloud services, there is always an initialization and submission prior to the resources becoming active, ready for use; It is followed by a confirmation page of deployment and link to an overview of the resource.

From the storage account, I created a container and uploaded a copy of my resume to the storage.

✅ **_Platform as a Service has been deployed!_**