# Project 3 - Threat Hunting

## Introduction

In my project I focused on detecting and emulating APT1 TTPs. The first thing we need to learn about is who is APT1. APT1 or also known as Unit 61398 is a Chinese advanced persistent threat (APT) group that was active back in 2006. APT1 according to many resources referred to them as a group part of the Chinese military. In my opinion it does make sense, because some of the group member retired from their jobs to be part of that group. Which leads to the point that they were getting funded by the Chinese government. APT1 focused on stealing intellectual property, secrets, and sensitive data. According to Mandiant report they targeted many industries, but here is some of them:

- Government agencies
- Telecommunications
- Energy
- Healthcare

One of the famous incident that is related to APT1 is the New York Times breach back in 2013.

## TTPs

Execution:

- T1204.002  User Execution: Malicious File

Privilege escalation:

- T1068 Privilege Escalation
- T1543.003 Create or Modify System Process: Windows Service

OS Credential Dumping:

- T1003.001 OS Credential Dumping: LSASS Memory

Lateral Movement:

- Lateral Tool Transfer

# Host Configuration

This section will cover what I configured on each host. In the case of network configuration, it shouldn't be hard to do. All I did is importing all the VMs to VMWare, and set the network to NAT. You can also set it to a private/custom network, but you will have to add a firewall machine like a pfsense to get internet access to the rest of the network. You will only need one CentOS VM and two windows VMs

## 1- WKS2 (Windows VM)

In the case of this VM all you need to do is import it to VMWare, and set the network to `NAT`, then you might as well download the Sysinternals Tools from here:

- https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite

This VM will be used to emulate the Lateral Movement TTPs. You can also use it to access Wazuh dashboard.

## 2- Wazuh (CentOS VM)

You can download CentOS iso image from [here](https://www.centos.org/download/). You just have to import it to VMWare and do the basic installation process of a new system. The cool thing about CentOS is that you can add a new user during the installation which is what I did (added the user `mohammed`). If you didn't get that option, you can create one using the `adduser` command and then add it to the sudoers group using the following command:

```bash
# usermod -aG wheel <username>
```

After that I installed `net-tools` and updated the system:

```
$ sudo yum install net-tools -y
$ sudo yum update -y
```

### Wazuh configuration

To install Wazuh use the following command:

```bash
$ curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

After the command successfully complete you should be able to access the Wazuh dashboard using the following URL:

https://<YourIP>

In the Wazuh dashboard go to Management > Groups. In there create a new group called `Windows`:

![image](https://user-images.githubusercontent.com/90108325/235327849-e4006f47-db19-41ed-a55c-e1c70f915c49.png)

## 3- WKS1 (Windows VM)

Import it to VMWare, and set the network to `NAT`. We will first install the Wazuh Agent. Go to Wazuh > Agents, then click on `Deploy new agent` this should open a window were you are able to select the OS which in our case will be `Windows` and set the Wazuh server ip address, and the group. You should end up with a powershell command that looks like this:

```powershell
Invoke-WebRequest -Uri https://packages.wazuh.com/4.x/windows/wazuh-agent-4.3.11-1.msi -OutFile ${env:tmp}\wazuh-agent-4.3.11.msi; msiexec.exe /i ${env:tmp}\wazuh-agent-4.3.11.msi /q WAZUH_MANAGER='192.168.67.191' WAZUH_REGISTRATION_SERVER='192.168.67.191' WAZUH_AGENT_GROUP='Windows' 
```

Before starting the agent we will modify a the configuration file. Go to `C:\Program Files (x86)\ossec-agent` and open `ossec.conf` in notepad. Add the following to the file:

**Note:** You will notice that this will only check for the `IEUser` desktop. You can change it to check all directories, but I set it to this just for performance.

```
<ossec_config>
  <syscheck>
    <disabled>no</disabled>
    <directories check_all="yes" realtime="yes">C:\Users\IEUser\Desktop</directories>
  </syscheck>
</ossec_config>
```

Make sure you also have the following:

```
<ossec_config>
  <localfile>    
    <location>Microsoft-Windows-Sysmon/Operational</location>
    <log_format>eventchannel</log_format>
  </localfile>
</ossec_config>
```

Download Sysmon from [here](https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon), then run the following commands in powershell:

```
> wget https://wazuh.com/resources/blog/detecting-process-injection-with-wazuh/sysmonconfig.xml -O sysmonconfig.xml

> .\sysmon.exe -accepteula -i sysmonconfig.xml
```

You should be all set to start the Wazuh service:

```
> NET START WazuhSvc
```