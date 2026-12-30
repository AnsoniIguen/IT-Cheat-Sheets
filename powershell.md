# PowerShell Cheat Sheet

## Navigation & Files

```powershell
Get-Location                            # Current directory
Get-ChildItem -Recurse                  # List all files
Copy-Item -Recurse source dest          # Copy folder
Move-Item old new                       # Move / rename
Remove-Item -Recurse -Force folder      # Delete folder
Get-ChildItem -Filter "*.log" -Recurse  # Find files
Get-ItemProperty file                   # File details
```

## Active Directory

```powershell
Get-ADUser -Identity username                           # Get user info
Get-ADUser -Filter * -SearchBase "OU=Users,DC=dom"      # List OU users
New-ADUser -Name "Dupont" -SamAccountName "jdupont"     # Create user
Set-ADUser -Identity user -Enabled $true                # Enable account
Unlock-ADAccount -Identity username                     # Unlock account
Get-ADGroupMember -Identity "GroupName"                 # Group members
Add-ADGroupMember -Identity "Group" -Members "user"     # Add to group
Get-ADComputer -Filter * | Select Name                  # List computers
Search-ADAccount -LockedOut                             # Locked accounts
Search-ADAccount -PasswordExpired                       # Expired passwords
```

## Services & Processes

```powershell
Get-Service | Where Status -eq "Running"    # Running services
Start-Service -Name "ServiceName"           # Start service
Stop-Service -Name "ServiceName"            # Stop service
Restart-Service -Name "ServiceName"         # Restart service
Get-Process | Sort CPU -Descending          # Top CPU processes
Stop-Process -Id PID -Force                 # Kill process
```

## System Info

```powershell
Get-ComputerInfo                                    # Full system info
Get-CimInstance Win32_OperatingSystem               # OS info
Get-CimInstance Win32_LogicalDisk                   # Disk usage
Get-EventLog -LogName System -Newest 50             # Last 50 events
Get-EventLog -LogName Application -EntryType Error  # App errors
systeminfo                                          # Quick summary
```

## Network

```powershell
Get-NetIPAddress                        # IP addresses
Get-NetTCPConnection -State Listen      # Open ports
Test-Connection hostname -Count 4       # Ping
Test-NetConnection host -Port 443       # Test port
Resolve-DnsName hostname                # DNS lookup
Get-DnsClientCache                      # DNS cache
ipconfig /flushdns                      # Flush DNS
```

## Remote Management

```powershell
Enter-PSSession -ComputerName server        # Remote session
Invoke-Command -ComputerName server -ScriptBlock { Get-Service }
Get-WmiObject Win32_Service -ComputerName server    # Remote WMI
```

## Useful One-Liners

```powershell
# Export AD users to CSV
Get-ADUser -Filter * -Properties * | Export-Csv users.csv -NoTypeInformation

# Find large files (> 100MB)
Get-ChildItem -Recurse | Where Length -gt 100MB | Sort Length -Descending

# Check disk space on remote servers
"SRV01","SRV02" | ForEach { Get-CimInstance Win32_LogicalDisk -ComputerName $_ }
```
