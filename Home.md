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

- T1570 Lateral Tool Transfer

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

## Wazuh Rules

In Wazuh go to Management > Rules. If you click on `Custom rules` you should only see one. Create the following custom rules in there:

DetectFileHash.xml:

```xml
<group name="APT1, malware">
  <rule id="110002" level="13">
    <if_sid>554, 550</if_sid>
    <list field="md5" lookup="match_key">etc/lists/malware-hashes</list>
    <description>File with known malware hash detected: $(file)</description>
    <mitre>
      <id>T1204.002</id>
    </mitre>
  </rule>
</group>
```

PsExecRule.xml:

```xml
<group name="windows,sysmon">
  
  <rule id="110006" level="10">
    <if_group>windows,sysmon</if_group> 
    <field name="win.eventdata.targetObject" type="pcre2" >HKLM\\\\System\\\\CurrentControlSet\\\\Services\\\\PSEXESVC</field>
    <field name="win.eventdata.eventType" type="pcre2" >^SetValue$</field>
    <field name="win.eventdata.user" type="pcre2" >NT AUTHORITY\\\\SYSTEM</field>
    <options>no_full_log</options> 
    <description>PsExec service running as $(win.eventdata.user) has been created on $(win.system.computer)</description>
      <mitre>
        <id>T1543.003</id>
      </mitre>
  </rule>  
  
  <rule id="110007" level="10">
    <if_group>windows,sysmon</if_group> 
    <field name="win.eventdata.targetObject" type="pcre2" >HKLM\\\\System\\\\CurrentControlSet\\\\Services\\\\PSEXESVC</field>
    <field name="win.eventdata.eventType" type="pcre2" >^DeleteKey$</field>
    <field name="win.eventdata.user" type="pcre2" >NT AUTHORITY\\\\SYSTEM</field>
    <options>no_full_log</options>
    <description>PsExec service running as $(win.eventdata.user) has been deleted on $(win.system.computer)</description>
      <mitre>
        <id>T1543.003</id>
      </mitre>
  </rule>
  
  <rule id="110008" level="10">
    <if_group>windows,sysmon</if_group> 
    <field name="win.eventdata.eventType" type="pcre2" >CreatePipe</field>
    <field name="win.eventdata.image" type="pcre2" >\\\\PSEXESVC.exe</field>
    <match type="pcre2">(?i)(PSEXESVC|stdin|stdout|stderr)</match>
    <field name="win.eventdata.user" type="pcre2" >NT AUTHORITY\\\\SYSTEM</field>
    <options>no_full_log</options> 
    <description>PsExec named pipe running as $(win.eventdata.user) has been found on $(win.system.computer)</description>
      <mitre>
        <id>T1570</id>
      </mitre>
  </rule>

</group>
```

MimikatzRules.xml

```xml
<group name="security_event, windows,">
  <rule id="110015" level="12">
    <if_sid>61600</if_sid>
    <field name="win.system.eventID" type="pcre2">17|18</field>
    <field name="win.eventdata.PipeName" type="pcre2">\\PSEXESVC</field>
    <options>no_full_log</options>
    <description>PsExec service launched for possible lateral movement within the domain</description>
  </rule>
  
  <rule id="110016" level="12">
    <if_sid>61612</if_sid>
    <field name="win.eventdata.TargetImage" type="pcre2">(?i)\\\\system32\\\\lsass.exe</field>
    <field name="win.eventdata.GrantedAccess" type="pcre2">(?i)0x1010</field>
    <description>Suspicious Process accessing LSASS.EXE</description>
  </rule>
  
</group>
```

## Simulating the attack

1- Download This [Sample](https://github.com/cyber-research/APTMalware/blob/master/samples/APT%201/90072aabe5a0438f0e58bce82b4cc294655887465573d934f7c03b5851c0676e.zip) and save the extracted file to the Desktop. This should generate something like this:

![image](https://user-images.githubusercontent.com/90108325/235335115-fbf16858-dc03-4fbb-b0b3-26fc21813a7b.png)

2- The privilege escalation can be done using the `PsExec64.exe` from Sysinternals suite:
```
PsExec64.exe -s -i cmd.exe
```
Which will generate the following alert:
![image](https://user-images.githubusercontent.com/90108325/235335189-48fa8057-a4e3-4f14-b0bf-015b53b5aa01.png)

3- Dumping credentials from lsass can be done using `mimikatz` as APT1 used it and they even used for other techniques that was not covered in my project:

```
.\mimikatz
# privilege::debug
# token::elevate
# sekurlsa::logonpasswords
```

This will generate the following alert:
![image](https://user-images.githubusercontent.com/90108325/235335241-c88725ba-e7b9-45f3-b98e-aedfa61be57c.png)

4- Lateral movement using `PsExec64.exe`. From WKS2 execute the following command:

```
PsExec64.exe \\<wks1-IP> cmd.exe
```

This will generate the following alert:
![image](https://user-images.githubusercontent.com/90108325/235335308-95c6f449-c915-479b-8a13-f48821fc520a.png)


## References

- https://www.mandiant.com/resources/reports/apt1-exposing-one-chinas-cyber-espionage-units
- https://www.mandiant.com/sites/default/files/2021-09/mandiant-apt1-report.pdf
- https://github.com/cyber-research/APTMalware/tree/master/samples/APT%201
- https://cyware.com/blog/apt1-a-nation-state-adversary-attacking-a-broad-range-of-corporations-and-government-entities-around-the-world-3041
- https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite
- https://www.praetorian.com/blog/threat-hunting-how-to-detect-psexec/
- https://attack.mitre.org/techniques/enterprise/
- https://wazuh.com/blog/detecting-and-responding-to-malicious-files-using-cdb-lists-and-active-response/
- https://documentation.wazuh.com/current/user-manual/ruleset/custom.html
- https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html
- https://wazuh.com/blog/using-wazuh-to-monitor-sysmon-events/
- https://otx.alienvault.com/pulse/57e8993d88f82a1da07c6191
