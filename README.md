# AD Learning Path 34 — Deploy and Validate Windows LAPS

## Objective
Deploy Windows LAPS so local administrator credentials on lab workstations rotate automatically, are backed up to Active Directory, and are governed by delegated access.

## Prerequisites
- Supported and patched domain controllers and clients
- Workstations OU
- Dedicated LAPS reader and reset groups
- Change and recovery plan

## Setup
1. Confirm Windows LAPS support and identify any legacy LAPS settings.
2. Update the AD schema.
3. Grant workstation computer objects permission to update their own LAPS attributes.
4. Delegate read and reset permissions to separate groups with narrow OU scope.
5. Configure a Windows LAPS GPO for the Workstations OU, including backup location, password age, length, complexity, managed account, and post-authentication behavior.
6. Refresh policy on `CL01` and invoke LAPS policy processing.
7. Validate password-backup metadata, delegated rights, rotation, and operational events.

```powershell
Import-Module LAPS
Update-LapsADSchema
Set-LapsADComputerSelfPermission -Identity 'OU=Workstations,DC=corp,DC=lab'
Set-LapsADReadPasswordPermission -Identity 'OU=Workstations,DC=corp,DC=lab' `
    -AllowedPrincipals 'CORP\GG-LAPS-Readers'
Set-LapsADResetPasswordPermission -Identity 'OU=Workstations,DC=corp,DC=lab' `
    -AllowedPrincipals 'CORP\GG-LAPS-Resetters'

# On CL01 after the GPO is configured
gpupdate.exe /force
Invoke-LapsPolicyProcessing
```

## Validation
```powershell
Find-LapsADExtendedRights -Identity 'OU=Workstations,DC=corp,DC=lab'
Reset-LapsPassword
Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 50
Get-ADComputer CL01 -Properties msLAPS-PasswordExpirationTime |
    Select-Object Name,msLAPS-PasswordExpirationTime
```
Use only an approved administrative interface for any recovery operation and never record the secret value in repository evidence.

## Evidence
Store schema-update confirmation, delegated-rights output, sanitized GPO settings, rotation timestamp, authorization test with all secrets redacted, LAPS events, troubleshooting, and final pass/fail status under `evidence/`.

## Troubleshooting
- No backup metadata: inspect policy processing, workstation self-permission, OS support, and LAPS events.
- Delegated access fails: refresh the operator token and review extended rights.
- Wrong local account is targeted: verify the managed-account policy and local account configuration.

## Security notes
Use separate reader and reset groups, limit the OU scope, audit recovery operations, and never place recovered credentials in Git, screenshots, tickets, or chat logs.

## Cleanup
Disable the policy only after implementing another local-account management method. Remove delegated rights through a documented change.

## References
- Microsoft Learn: Windows LAPS overview
- Microsoft Learn: Windows LAPS deployment

## Next activity
`AD-Learning-Path-35-Create-a-Fine-Grained-Password-Policy`
