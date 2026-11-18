# keyboard
Small Windows application I made to remap keyboard natively without the use of AHK (which was only installed for this).

## Build
```bat
make         :: list the targets below
make all     :: stop, rebuild and start it
make build   :: build bin\keyboard.exe (stops it first if it has to relink)
make kill    :: stop the running keyboard.exe
make clean   :: stop it and remove build output
```

## Run on startup
### Simple: Startup folder
Press `Win + R`, type `shell:startup`, and put a shortcut to `keyboard.exe` in that folder.

Keys pressed inside apps running as administrator won't be remapped this way. Use the scheduled task below if you need that.

### Recommended: Scheduled task
Register a scheduled task that starts it at log on with highest privileges, so keys are also remapped inside apps running as administrator, without a UAC prompt.

Run this in an **administrator** PowerShell from the repository folder (point `-Execute` elsewhere if you keep `keyboard.exe` somewhere else):
```powershell
$action    = New-ScheduledTaskAction -Execute "$PWD\bin\keyboard.exe"
$trigger   = New-ScheduledTaskTrigger -AtLogOn -User "$env:USERDOMAIN\$env:USERNAME"
$principal = New-ScheduledTaskPrincipal -UserId "$env:USERDOMAIN\$env:USERNAME" -LogonType Interactive -RunLevel Highest
# Defaults would kill it after 3 days, skip it on battery and run it below normal priority.
$settings  = New-ScheduledTaskSettingsSet -ExecutionTimeLimit ([TimeSpan]::Zero) -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries -Priority 4
Register-ScheduledTask -TaskName keyboard -Action $action -Trigger $trigger -Principal $principal -Settings $settings
Start-ScheduledTask -TaskName keyboard
```

To remove it again:
```powershell
Unregister-ScheduledTask -TaskName keyboard -Confirm:$false
```

## Stopping it
Right-click its icon in the system tray and choose **Exit**.

When it runs elevated, `make kill` / `make all` need an administrator terminal too, since a normal one can't close it.
