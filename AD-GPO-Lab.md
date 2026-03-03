Useful Powershell commands for adding and deleting OUs:

`New-ADOrganizationalUnit -Name "Test OU" -Path "DC=lillian,DC=local"'

`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=lillian,DC=local"`

To move objects to OUs, you can simply right click and select move, or drag and drop into the OU.

Searching the event log via Powershell can also be useful, and can be done with the following commands:

`Get-WinEvent -FilterHashTable @{LogName = 'xxx'; ID = xxx}`