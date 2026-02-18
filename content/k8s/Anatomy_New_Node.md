---
title: "Anatomy of AKS Node Provisioning"
date: 2022-06-18T13:00:11+08:00
draft: false
---
Many of you have the experience of setting up a vanilla K8s cluster over your own infrastructure: Get the OS built, install kubeadm/kubelet, run kubeadm and finally setup CNI. Then to add more nodes, just run the generated "kubeadm" cmdline on each of them.  
On the contrary, will you be interested in how a node is built by a cloud provider? You will find it out in case of AKS in this article.

### Node creation
Our journey starts with the birth of a new node, provisioned during creation of a new node pool, via either a button click on the portal or azcli command. But behind the scenes, if you curiously examine the cluster's infrastructure resource group, you will see a new VMSS being created. And you will get a corresponding activity log entry as below:  
![VMSS Activity](/img/vmss_activity_create.png)  
and more which is not quite human-readable after you click open the activity entry and go to "JSON" tab:  
![VMSS Create Json](/img/vmss_create_json.png)  
Replacing '\\"' with plain double quote, we have a complete resource json for the VMSS being created:  

```
{
  "name": "aks-np2-39451173-vmss",
  ...
  "properties": {
    "virtualMachineProfile": {
      "osProfile": {
        ...
        "imageReference": {
          "id": "/subscriptions/109a5e88-712a-48ae-9078-9ca8b3c81345/resourceGroups/AKS-Ubuntu/providers/Microsoft.Compute/galleries/AKSUbuntu/images/1804gen2containerd/versions/2022.06.08"
        }
      },
      ...
      "extensionProfile": {
        "extensions": [
          {
            "name": "vmssCSE",
            "properties": {
              "autoUpgradeMinorVersion": true,
              "publisher": "Microsoft.Azure.Extensions",
              "type": "CustomScript",
          ...
```

Note the hint of CustomScript extension(CSE). Azure VM uses this extension to run configured scripts inside the OS. As for AKS nodes, this probably relates to K8s component initialization.

### Inside the OS
To dig more into the provisioning, we have to login to the node. You can access it through either a [nodeshell](https://kubernetes.io/docs/tasks/debug/debug-cluster/kubectl-node-debug/), or SSH with the ssh-key set when creating the cluster.  

#### cloud-init
It's always up to the syslog whenever we try to figure out what the OS does for booting. Looking into /var/log, not even starting with the journal file, you will surprisingly notice a trace of cloud-init:

```bash
~# ls /var/log | grep cloud-init
cloud-init-output.log
cloud-init.log
~# cat /var/log/cloud-init-output.log | grep provision | wc -l
2
~# cat /var/log/cloud-init-output.log | grep provisio
+ . /opt/azure/containers/provision_source.sh
+ . /opt/azure/containers/provision_source_distro.sh
```

So cloud-init does take its part in the node provisioning. It places those scripts under /opt/azure/containers. And under /opt/azure/containers will you find lots of provisioning scripts:

```bash
~# ls /opt/azure/containers
kubelet.sh  provision.complete  provision.sh  provision_cis.sh  provision_configs.sh  provision_installs.sh  provision_installs_distro.sh  provision_source.sh  provision_source_distro.sh  provision_start.sh
```

But who would run them?

#### WAAgent and CSE
Time to dive into syslog journals for more information and possible trace of the custome script extension. Note that the extension is actually run by Azure VM agent, and the service name of the agent may not quite go as xxx-agent.  
We do have CustomScript extension related records as below:  

```bash
Oct 10 03:13:03 aks-np2-39451173-vmss000000 python3[1401]: 2022-10-10T03:13:03.952233Z INFO ExtHandler [Microsoft.Azure.Extensions.CustomScript-2.1.7] Initializing extension Microsoft.Azure.Extensions.CustomScript-2.1.7
Oct 10 03:13:03 aks-np2-39451173-vmss000000 python3[1401]: 2022-10-10T03:13:03.953538Z INFO ExtHandler ExtHandler [CGI] Created /lib/systemd/system/azure-vmextensions-Microsoft.Azure.Extensions.CustomScript_2.1.7.slice
Oct 10 03:13:03 aks-np2-39451173-vmss000000 python3[1401]: 2022-10-10T03:13:03.954019Z INFO ExtHandler [Microsoft.Azure.Extensions.CustomScript-2.1.7] Update settings file: 1.settings
Oct 10 03:13:07 aks-np2-39451173-vmss000000 python3[1401]: time=2022-10-10T03:13:06Z version=v2.1.6/git@ad1546c-dirty operation=enable seq=1 event="creating output directory" path=/var/lib/waagent/custom-script/download/1
Oct 10 03:13:07 aks-np2-39451173-vmss000000 python3[1401]: time=2022-10-10T03:13:06Z version=v2.1.6/git@ad1546c-dirty operation=enable seq=1 event="executing command" output=/var/lib/waagent/custom-script/download/1
Oct 10 03:13:07 aks-np2-39451173-vmss000000 python3[1401]: time=2022-10-10T03:13:06Z version=v2.1.6/git@ad1546c-dirty operation=enable seq=1 event="executing protected commandToExecute" output=/var/lib/waagent/custom-script/download/1
```

Here you can see WAAgent initialize the extension first, then run the script specified in 1.settings, and output into the directory of /var/lib/waagent/custom-script/download/1.  
The output file inside that directory is "stdout" (Ref [custom-script-linux_troubleshooting](https://docs.microsoft.com/en-us/azure/virtual-machines/extensions/custom-script-linux#troubleshooting)). Cat the file and do a little formatting, it unveils the behavior, excerpt below:  

```bash
...
+ rm -f /etc/apt/apt.conf.d/99periodic
+ [[ UBUNTU == UBUNTU ]]
+ VALIDATION_ERR=0
+ API_SERVER_CONN_RETRIES=50
+ [[ lab-aks-cn-rg-eastus-9fc4a0-8253effb.hcp.eastus.azmk8s.io == *.privatelink.* ]]
+ [[ lab-aks-cn-rg-eastus-9fc4a0-8253effb.hcp.eastus.azmk8s.io =~ ^[0-9]+\\.[0-9]+\\.[0-9]+\\.[0-9]+$ ]]
+ API_SERVER_DNS_RETRIES=100
+ [[ lab-aks-cn-rg-eastus-9fc4a0-8253effb.hcp.eastus.azmk8s.io == *.privatelink.* ]]
+ apt_get_purge 20 30 120 apache2-utils
...
```

### So... who goes first?
As for what works are performed by the scripts for node initialization, this blog would be too humble to depict a full story, since there are too many scripts, each has hundreds of bash code. Please read and understand what they do by yourself.  
Still, it's easy to figure out if cloud-init or the extension runs first. Just examine the timestamp of the syslog part about CustomScript Extension, and then compare to the time inside cloud-init log under /var/log.  
The conclusion is: cloud-init runs beforehand while CSE then wraps up the process. It also makes logical sense, because those scripts need to be put in place first by cloud-init, before the extension can run them.  
