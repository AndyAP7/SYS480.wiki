### Installing ADDS
* `Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`
* `Install-ADDSForest -DomainName andy.local -InstallDNS`
### Installing DNS
* `Install-WindowsFeature -Name DNS`
### Creating A and PTR Records
##### A Records
* `Add-DnsServerResourceRecordA -Name "vcenter.andy.local" -ZoneName "andy.local" -IPv4Address "10.0.17.3"`
* `Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "andy.local" -IPv4Address "10.0.17.2"`
* `Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "andy.local" -IPv4Address "10.0.17.100"`
##### PTR Records
* `Add-DnsServerResourceRecordPtr -Name "dc1" -ZoneName "255.in-addr.arpa" -PtrDomainName "10.0.17.4"`
* `Add-DnsServerResourceRecordPtr -Name "vcenter.andy.local" -ZoneName "255.in-addr.arpa" -PtrDomainName "10.0.17.3"`
* `Add-DnsServerResourceRecordPtr -Name "480-fw" -ZoneName "255.in-addr.arpa" -PtrDomainName "10.0.17.2"`
* `Add-DnsServerResourceRecordPtr -Name "xubuntu-wan" -ZoneName "255.in-addr.arpa" -PtrDomainName "10.0.17.100"`

### Enabling RDP via Powershell
* `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
* `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

### DHCP
* `Add-DhcpServerv4Scope -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0`
* `Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 -DnsServer 10.0.17.4 -Router 10.0.17.2`


