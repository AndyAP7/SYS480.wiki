### Preparation
#### On xubuntu-wan: 

![image](https://github.com/user-attachments/assets/4cb29067-17ab-4339-a343-4cbf1d808236)
* Change DNS server IP to 10.0.17.4
* Change search domain to andy.local

#### Adding Entry for /etc/hosts
* sudo vi /etc/hosts
* Write a line in: 192.168.2.223 super23

#### ESXi Host Settings
* Make sure settings look like this 

![image](https://github.com/user-attachments/assets/fff4051a-57cf-460b-ae7b-d3b701942093)
* NTP Server: pool.ntp.org and set to Start/Stop with Host
* NTP Daemon service is running

### xubuntu-wan
* Make sure VCSA ISO is mounted and connected to your VM

![image](https://github.com/user-attachments/assets/3dff6288-74ba-46e6-8031-b77b282a8f8a)
* Go to /media/user/VMWare/VCSA/vcsa-ui-installer/lin64 
* Run ./installer

### Installing VCenter
* Datastore: Enable Thin Disk Mode for Thin Provisioning
#### VCenter Deployment Target
* ESXi Host: 192.168.3.223
* Deployment Size: Tiny (Default)
#### Network Settings
* Network: 480-WAN
* IP Address: 10.0.17.3
* Subnet: /24
* Default Gateway: 10.0.17.2
* DNS: 10.0.17.4