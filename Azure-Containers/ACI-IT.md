# Useful Infrastructure Tools for Azure Container Instances (ACI)
_How to set up, configure and deploy infrastructure tools for Azure Container Instances_

## Overview
_Azure Container Instances_ (ACI) provide a way to run Docker containers easily and without the overhead of managing clusters or orchestration. You can run them singly or in groups. They are also inexpensive, since Azure charges for their use by the second. Finally, since they run on the Azure infrastructure, they don’t suffer from the cpu, memory and network limitations that comes with running docker on your own computer.

You can think of ACI as a tool for setting up “serverless” applications without the limitations that come with Azure’s own proprietary serverless offerings (i.e. _Functions_ and _Web Apps_). Since you can deploy ACI with any application work load, you aren’t restricted to the languages that _Functions_ supports. Since you can deploy groups of related ACI, you aren’t restricted, like _Web Apps_, to one container per application. You can use ACI in _Event Grid_ event driven work flows, since Azure has an ACI connector that can be used in _Flow_ or _Logic Apps_. On the other hand, you don’t get much of the infrastructure support built into these other offerings, such as autoscaling, load balancing, monitoring, security and the like. Hence you need to be thoughtful in deciding for which use cases they are most relevant.

[ACI documentation][1], like all of Microsoft Azure’s doco, is excellent, providing overviews, tutorials, guides and detailed reference. You should definitely spend the time reading it and playing with the examples. However there are always nuances and approaches that aren’t or can’t be covered in vendor documentation. Also, as with all new technology, there are various pitfalls along the way that only get discovered “in the field”. This Wiki folder will, over time, add entries that fill in these gaps and provide guidance on practical pitfalls and practices. We will try not to repeat information that you can find in the standard documentation, but rather supplement it. 

This specific entry will discuss the infrastructure you need to put in place in order to get the most out of ACI. Future entries will provide descriptions of other tools as well as detailed examples of relevant use cases for ACI and the particulars of building those cases. 

ACI is still a work in progress. We will try to keep this entry updated as ACI further develops. Keep in mind as well a good part of this infrastructure is also useful for other Azure container offerings, such as the above mentioned _Web Apps_ and _AKS_.  In fact, a good part of what is described here is not necessarily vendor specific and is useful for, and can be adapted to, other cloud vendors or in-house infrastructure.

## ACI Infrastructure
### `docker-machine`
Since ACI essentially runs Docker images, one of the most important tools you need is a place to create and test Docker images. Docker has easy tools for installation on your work machine of all the client and server tools you might need. So, if you haven’t already, install Docker on your local machine by following the instructions [here][2].

Unfortunately there are two problems with actually running the Docker host on your own local machine:
1. Unless your work machine is something like one of the new iMac Pros or some other high powered machine, you are likely to be annoyed by the performance hit required by giving up memory and CPU to run the Docker host.
2. As we will discuss below, once you create your Docker image, you are going to want to push it to a (private) registry. Unless your network upload speed is quite fast, you might encounter timeouts with your registry login (more on this below)

Fortunately, Docker has a nice solution for this called `docker-machine`. Essentially, this allows you to run Docker commands locally using the Docker client, but have the operations actually take place on a remote VM which runs the Docker host. Of course, you don’t need `docker-machine`to set up such a client-remote server architecture, but this command just makes it really simple to do so.

`Docker-machine` has drivers that allow it to work with all kind of remote providers, but since we are talking about using Docker images with ACI, we obviously will want our remote host to be running in Azure. There is an Azure driver that allows you to easily set up the Docker host on an Azure VM. With simple commands you can provision, deploy, stop and start an Azure VM that runs the Docker host and easily configure all the necessary definitions on your local machine so the client works with the remote host.

Before discussing the details of this command it is important to understand that you will be working with a standard Azure VM running Ubuntu Linux but with Docker pre-installed and configured properly. You will be required to update and maintain the underlying OS as well as manage security. You will also be charged standard Azure rates for all the resources the VM uses and for the VM itself. It would be quite useful therefore, if Microsoft Azure provided a driver for `docker-machine` that allowed you to run the Docker host directly inside an ACI. If you agree this is a good idea, you can vote for it [here][3] and [here][4].

Let’s look at an example of how you create a `docker-machine` on Azure (you can see the complete Azure documentation [here][5] and Docker documentation [here][6]). A sample command to create a machine we will call `mydockervm`looks like this (substitute your own name as you please):
```
docker-machine create -d azure --azure-location "westeurope" --azure-open-port 8888 --azure-open-port 80 --azure-static-public-ip --azure-subscription-id “<your-subscription-id-here>” mydockervm
```
The `-d` option tells us the particular driver to use, in this case Azure. We can then specify all the Azure-specific options we need. You can find the full list of these options [here][7]. Note that nearly all of the options you would normally set for creating a VM—resource group, VM size, vnet, subnet, etc.—have defaults. Hence you only need to specify options that are important to you. Actually the only required option (for obvious reasons) is your Azure subscription id!

In this example, most of the default options are reasonable for our use. We set the location closest to us (`westeurope`). We leave open the ports we need for testing the docker images we are going to deploy and run. Finally, we set a static IP, so we can use the same IP address even when we restart the VM. 

You can see how this command makes it almost trivial to configure and deploy a Docker host VM on Azure inside it’s own resource group with the network and network security group properly configured. Equally important, this command also configures your local machine to make it easy for the Docker client to access the remote Docker host. Inside the `~/.docker` directory, a sub-directory called `machine` is created, Here all the important configuration information about your machines are stored, including the ssh keys needed to connect to the VM (as opposed to storing them in the standard `~/.ssh` directory). 

Once the remote docker-machine is started, issue the command:
```
docker-machine env mydockervm
```
You will get a list of bash `export` commands that define the environment variables needed for the Docker client to access the remote host. You can add these to your .bashrc or follow the instructions provided by running the above command, viz. 
```
# Run this command to configure your shell: 
# eval $(docker-machine env mydockervm)
```
If you don’t add this to your `.bashrc`, you need to run this `eval`command every time you open a new bash terminal. On the flip side, the docker-machine needs to be running in order for the `env` command to work. So if you shut down your remote host when not using it, then the bash command will fail.

Another useful command is this:
```
docker-machine ssh mydockervm
```
This allows you to ssh into the VM (using the key stored in the directory mentioned above) and do maintenance like `apt upgrade` or check logs and the like.

To save money when the VM isn’t being used, you’ll want to be able to start and stop the VM. You can do that with this command:
```
# note other options incude stop or restart
docker-machine start mydockervm
```
However, here is an important message you get when you _stop_ the VM using the above command:
```
(mydockervm) NOTICE: Stopping an Azure Virtual Machine is just going to power it off, not deallocate.
(mydockervm) NOTICE: You should remove the machine if you would like to avoid unexpected costs.
```
In the Azure Resource Manager (ARM) world, if you don’t want to be charged for a VM’s compute resources, you need to deallocate the VM. Stopping the VM with the `docker-machine` command doesn’t do the deallocation. Apparently that is the equivalent to issuing this CLI command:
```
az vm stop -g docker-machine -n mydockervm
```
The correct command to run to deallocate a VM is:
```
az vm deallocate -g docker-machine -n mydockervm
```
Another good option is to use Azure’s VM auto-shutdown option. For those long evening/night hours when no one is likely to be using the remote host, auto-shutdown allows you to be sure the machine goes down without any of the developers having to remember to take it down. Auto-shutdown also deallocates, not just stops the VM.

In fact, since this is just a standard Azure VM, you get all the standard Azure tools for managing VMs. One thing to consider in terms of performance is that the `docker-machine` allocates one of the simplest VMs available. This may not meet your performance needs. You can always upgrade the VM. Keep an eye out for promotions, where more capable VMs are made available at a discount.

Once I have the Docker remote host working, I can run all standard docker commands on my local machine and they will be executed on the remote host. In particular you can build, create and run. You can even use `docker-compose`. One thing to keep in mind if you want to test an application in a container on the remote host: you need to bind the port you want exposed to all interfaces of the host VM (i.e. `0.0.0.0`). For example, if you want to run a Sagemath Jupyter notebook from a container you built that is available on the remote host, you would issue the command:
```
docker run -it -p 8888:8888 sagemath-jupyter 
```
Then you can attach to the notebook in your container in your browser, by using the assigned IP of the VM containing the remote Docker host (or the DNS name you associate with the VM) e.g. `http://40.115.53.89:8888`

Before we leave off, a couple of important tips. First, as noted above all the information you need to run the `eval` command so you can use the remote Docker host is found in the `machine`  subdirectory of the `~/.docker/` folder. Hence if you want to use the same remote host on another computer other than the one you originally created it, you need to copy over that subfolder to the new computer. Because the home directory might differ, you might have to edit the file `~/.docker/machine/machines/mydockervm/config.json ` to fix the path. You also will likely have to fix the permissions of the certificates in the`mydockervm` sub-directory with `chmod go-rw` since ssh will want those files hidden from `group` and `other`. You can see what files to change by looking at their permissions on your original computer. Once you’ve made these fixes, you can start up the remote VM and then run `eval` in the terminal.

Second, if you are familiar with _[Azure Cloud Shell][8]_ you might be aware that Docker is installed in the shell. However there is no Docker host running so the only way to actually use Docker is to set up a `docker-machine`.  If you already have one set up, you can copy over the `machine` subfolder to your cloud drive file share, using the instructions [here][9] to mount the drive to your local computer. Then you can move it over to the `~/.docker` directory and fix it as noted above. The one “gotcha” you need to be aware of is this: for some reason the command doesn’t realize you are in a `bash` shell. So when you run the eval command you have to do it like this:
```
eval $(docker-machine env mydockervm --shell bash)
```

### Azure Container Registry
As the documentation indicates, ACI gets the containers it runs from registries, either public or private. So in fact if I want to run the standard Sagemath Jupyter notebook I can just run the command:
```
az container create -g Experimental --name my-sage --image sagemath/sagemath-jupyter --ip-address public --ports 8888

```
ACI will pull the docker image from the `sagemath` registry and run it in an ACI container. Many times, however, you will want to run containers you create yourself. Hence you will need to follow the instructions [here][10] for creating an Azure Container Registry (ACR) and pushing your containers to that private registry.

What follows are some of the pitfalls you might encounter along with some useful tips and tricks. The discussion uses Sagemath Jupyter as an example, but it’s relevant for any container you might want to create. The first time I tried running the `az container` command using the public repository to deploy Jupyter I got an error and the deployment failed. To their credit, Azure support reported the problem upstream and now it works. But in the interim, I had to take a different tack. First I cloned the `sagemath-jupyter` [GitHub repository][11], and ran the following commands, which cover all the necessary steps to deploy a container to ACI:
```
# create a private ACR and enable admin user
az group create --name acrexp --location westeurope --admin-enabled true
# first go into the source directory which contains the Dockerfile needed to build 
# the Sagemath image
cd docker-images/sagemath-jupyter
# then build the Docker image and give it a name 
docker build --tag sagemath-jupyter .
# check the image built successfully
docker images
# give the image a name that indicates where in the private registry you want it 
# stored (in this case in a "folder" called dev inside the acrexp registry
docker tag sagemath-jupyter acrexp.azurecr.io/dev/sagemath-jupyter
# now push that directory into the private registry -- you need to login first
# az acr login authenticates with your azure AD credentials so you don't
# need to use the ACR access key
az acr login -n acrexp
docker push acrexp.azurecr.io/dev/sagemath-jupyter
```

When you push a Docker container image to a registry it gets uploaded in the separate layers it consists of. One of the Sagemath Jupyter image’s layers is several gigabytes in size, and uploading that layer takes a long time if you don’t have a wide upload bandwidth. As a consequence, the login to the registry timeouts and the upload fails. That’s one of the reasons I suggested using a remote host in the previous section. All the docker commands listed above work perfectly if you set up a `docker-machine`.

Again there is one small pitfall you need to be aware of if you use the Azure Cloud Shell. We noted above that there is no local Docker host available. For most Docker commands if you attempt to run them without setting up a remote host, you just get an error. But for some reason, you are blocked from running the `az acr login` at all. So to [authenticate][12] with the private registry you must run the following command:
```
docker login acrexp.azurecr.io -u acrexp
```
Note how when we created the ACR we enabled the admin user flag. The allows you to login to the registry using Docker CLI commands, not just the Azure CLI. Note the username for the ACR is the registry’s name. You will be prompted for the password which you can find in the Azure portal in the registry’s section under `Settings -> Access Keys`. You can also run the following Azure CLI command:
```
az acr credential show -n acrexp
```

If you put the ACR in the same region as the Docker VM, even with a very large container the push will go relatively quickly. Once the container has been successfully pushed to the ACR, you can run the following commands:
```
# deploy the container to an ACI from the image you just pushed to the ACR
az container create -g Experimental --name my-sage --image acrexp.azurecr.io/dev/sagemath-jupyter --ip-address public --ports 8888
# check to see when the deploy succeeded. You may need to run this command
# several times until you see a "Succeeded" status. The Json also lists the public 
# IP address of the container which you will need to access it in browser
az container show  -g Experimental -n my-sage
# once successfully deployed, check the logs. In the case of Sagemath the
# log will give you the token you need to login to the Jupyter notebook
az container logs  -g Experimental -n my-sage
# when you are finished using the container run the following
az container delete -g Experimental --name my-sage
```
Note that when you create the container, you will be prompted for the password for the private ACR registry. It’s the access key you used for the docker login.

Look at the ACI documentation for more options about how to deploy the container, e.g memory or cpu count.

## Related Links

Link | Description
---|---
[ACI documentation][13]| Full doco for _Azure Container Instances_(ACI)
[Docker Installation][14]| How to install Docker
[docker-machine Azure][15]| Azure doco for `docker-machine`
[docker-machine Docker][16] | Docker doco for `docker-machine`
[docker-machine Azure options][17] | Docker doco for Azure specific options
[Azure Cloud Shell][18] | Full doco for _Azure Cloud Shell_
[Azure Container Registry][19]| Full doco for _Azure Container Registry_(ACR)
[ACR Authentication][20] | Doco for ACR authentication options

[1]:	https://docs.microsoft.com/en-us/azure/container-instances/
[2]:	https://docs.docker.com/install/
[3]:	https://feedback.azure.com/forums/903958-azure-container-registry/suggestions/33389011-run-docker-machine-in-an-azure-container-instance
[4]:	https://feedback.azure.com/forums/602224-azure-container-instances/suggestions/33388915-run-docker-machine-in-an-azure-container-instance
[5]:	https://docs.microsoft.com/en-us/azure/virtual-machines/linux/docker-machine
[6]:	https://docs.docker.com/machine/
[7]:	https://docs.docker.com/machine/drivers/azure/
[8]:	https://docs.microsoft.com/en-us/azure/cloud-shell/overview
[9]:	https://docs.microsoft.com/en-us/azure/storage/files/storage-how-to-use-files-mac
[10]:	https://docs.microsoft.com/en-us/azure/container-registry/
[11]:	https://github.com/sagemath/docker-images
[12]:	https://docs.microsoft.com/en-us/azure/container-registry/container-registry-authentication
[13]:	https://docs.microsoft.com/en-us/azure/container-instances/
[14]:	https://docs.docker.com/install/
[15]:	https://docs.microsoft.com/en-us/azure/virtual-machines/linux/docker-machine
[16]:	https://docs.docker.com/machine/
[17]:	https://docs.docker.com/machine/drivers/azure/
[18]:	https://docs.microsoft.com/en-us/azure/cloud-shell/overview
[19]:	https://docs.microsoft.com/en-us/azure/container-registry/
[20]:	https://docs.microsoft.com/en-us/azure/container-registry/container-registry-authentication