# Welcome to the Threat-Analysis-using-XDR---Wazuh wiki!

## Installation of WAZUH

1.Click import appliance.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/842bf10d-8c58-4062-a02d-140dfed37af9)

2.Choose the wazuh.ova file and finish import process.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/cf919b09-1405-44d0-bc64-72899836111f)

3.Import finished.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/cca0b779-b33c-4d75-8201-2256c04156b7)

4.Start the WAZUH. And search for ip addresss.

`ipaddr `

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/087d1b40-8a0c-4f62-aaf1-a62b5d1a9a81)

5.Open browser and insert the ip address of wazuh and access the servers webpage.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/f991e967-e874-4707-9bea-8b6460319b52)

6.Enter the credentials.

`Username:admin `
`Password:admin`

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/2f219c4b-f12b-42fc-b5e2-0eb1b509dc2f)

7.Open the agents machine, here I am using kali linux. And click add agent.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/4e56ef9d-a4da-42b2-a9ab-46e14e9fa41c)

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/0c4a9fe0-762c-4499-80c1-38921215a629)

8.Copy the command and run it in kali linux terminal.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/168929b4-eaf9-4b1e-9cf9-7248e64c9b00)

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/b2a1bb80-ef2a-4929-9533-f66c992d4991)

9.Start the WAZUH agent.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/50772490-2f84-42ef-b919-64a5be54a691)

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/1c655125-4573-473f-98a2-75523fbec260)

Successfully we added an agent to the wazuh dashboard.

10.To get the log files of kali click Select Agents>Security Events>Events.

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/f539b387-23bd-47a8-b36e-4b01eb59d233)

## Configuring and running scans Permalink to this headline

Running vulnerability scans in Wazuh requires enabling the Vulnerability Detector module and setting the configuration for the scan. The Wazuh server has the Vulnerability Detector module disabled by default when you install it, while the Wazuh agent has Syscollector enabled by default. The following steps show how to configure the vulnerability detection components: Add the following block of settings to your [shared agent configuration file](https://documentation.wazuh.com/current/user-manual/reference/centralized-configuration.html). You can find the file at /var/ossec/etc/shared/default/agent.conf on the Wazuh server. You can also configure these options in each agent ossec.conf configuration file:

`<wodle name="syscollector">
   <disabled>no</disabled>
   <interval>1h</interval>  
   <os>yes</os>
   <packages>yes</packages>
   <hotfixes>yes</hotfixes>
</wodle> `

Enable the Vulnerability Detector module in the Wazuh server [configuration file](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/index.html) at /var/ossec/etc/ossec.conf. Set the value for the tag to yes for the Vulnerability Detector module and every operating system you intend to scan. We have added a sample below:

``
<vulnerability-detector>
   <enabled>yes</enabled>
   <interval>5m</interval>
   <min_full_scan_interval>6h</min_full_scan_interval>
   <run_on_start>yes</run_on_start>

   <!-- Ubuntu OS vulnerabilities -->
   <provider name="canonical">
      <enabled>yes</enabled>
      <os>trusty</os>
      <os>xenial</os>
      <os>bionic</os>
      <os>focal</os>
      <os>jammy</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Debian OS vulnerabilities -->
   <provider name="debian">
      <enabled>yes</enabled>
      <os>buster</os>
      <os>bullseye</os>
      <os>bookworm</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- RedHat OS vulnerabilities -->
   <provider name="redhat">
      <enabled>yes</enabled>
      <os>5</os>
      <os>6</os>
      <os>7</os>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Amazon Linux OS vulnerabilities -->
   <provider name="alas">
      <enabled>yes</enabled>
      <os>amazon-linux</os>
      <os>amazon-linux-2</os>
      <os>amazon-linux-2023</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- SUSE Linux Enterprise OS vulnerabilities -->
   <provider name="suse">
      <enabled>yes</enabled>
      <os>11-server</os>
      <os>11-desktop</os>
      <os>12-server</os>
      <os>12-desktop</os>
      <os>15-server</os>
      <os>15-desktop</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Arch OS vulnerabilities -->
   <provider name="arch">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- AlmaLinux OS vulnerabilities -->
   <provider name="almalinux">
      <enabled>yes</enabled>
      <os>8</os>
      <os>9</os>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Windows OS vulnerabilities -->
   <provider name="msu">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>

   <!-- Aggregate vulnerabilities -->
   <provider name="nvd">
      <enabled>yes</enabled>
      <update_interval>1h</update_interval>
   </provider>
</vulnerability-detector>* 
***


``
# Restart the manager to apply the changes.

``
systemctl restart wazuh-manager

``

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/4185a8a4-b0d1-4444-9c76-f23646154aa5)


Try to fetch logs by installing simple application.


![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/15c0ce32-c052-42d4-a6c5-c34481972016)


![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/39a96e29-eb08-40aa-9005-73ca57c32d0c)



***

**Detecting vulnerabilities**

For detecting vulnerabilities, we have used both windows and Ubuntu 16 (vulnerable version).

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/74ec02ba-5573-49cf-be85-b17426dc5258)

![image](https://github.com/RagulKrishnan21/Threat-Analysis-using-XDR---Wazuh/assets/140303514/364c9d9a-4e20-4847-9d0e-a9fc024492b8)

 



