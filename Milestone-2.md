### Installing ADDS
* `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName andy.local -InstallDNS`
### Installing DNS
* `Install-WindowsFeature -Name DNS -IncludeManagementTools`
### Creating A and PTR Records
* `Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "andy.local" -IPv4Address "10.0.17.3" -CreatePTR`
* `Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "andy.local" -IPv4Address "10.0.17.2" -CreatePTR`
* `Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "andy.local" -IPv4Address "10.0.17.100" -CreatePTR`
* `Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName “17.0.10.in-addr.arpa” -AllowUpdateAny -PtrDomainName "dc1.andy.local."`


### Enabling RDP via Powershell
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

### DHCP
* `Add-DhcpServerv4Scope -Name "first-scope"-StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0`
* `Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4 -Router 10.0.17.2`

## Creating Domain Admin User
* `$password = Read-Host "Enter PWD for user" -AsSecureString`
* `New-ADUser -Name andy-adm -AccountPassword $password -Passwordneverexpires $true`
* `Add-ADGroupMember -Identity "Domain Admins" -Members andy-adm`


