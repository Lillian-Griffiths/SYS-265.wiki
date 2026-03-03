Useful Powershell commands for adding and deleting OUs:

`New-ADOrganizationalUnit -Name "Test OU" -Path "DC=lillian,DC=local"'

`Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=lillian,DC=local"`

Some OUs may be "protected from accidental deletion. If this is the case, you can change this attribute with the following command:
`Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=lillian,DC=local" -ProtectedFromAccidentalDeletion:$false`

To move objects to OUs, you can simply right click and select move, or drag and drop into the OU.

Searching the event log via Powershell can also be useful, and can be done with the following commands:

`Get-WinEvent -FilterHashTable @{LogName = 'xxx'; ID = xxx}`

Overall, this was a simple lab and I experienced no issues.