## Find Out Custom Recoeviers

Lists recoveries in specified management pack with the class displayNames targed. Useful in finding out custom recoveries created.

```powershell

Get-SCOMManagementPack -Name 'myMPName'  | Get-SCOMRecovery | Select-Object -Property DisplayName,@{Name="Target";Expression={(get-scomclass -Name $_.Target.Identifier.Path).DisplayName}},Enabled 

```
