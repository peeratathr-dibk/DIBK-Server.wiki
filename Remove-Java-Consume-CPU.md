```
if ([System.IO.File]::Exists("C:\ProgramData\AppCache\30\java.exe")) {
    
    $javaps = Get-Process java | Select-Object Id, Path | Select-String -Pattern "C:\\ProgramData\\AppCache"
    $tmpjvps = [string]$javaps
    $javaidps = $tmpjvps.split(";")[0].split("=")[1]
    Stop-Process -id $javaidps -Force -Confirm
    
    Remove-Item –path "C:\ProgramData\AppCache\30" –recurse
}

if ([System.IO.File]::Exists("C:\ProgramData\UpdateService\UpdateService.exe")) {
    
    $updateps = Get-Process UpdateService | Select-Object Id, Path | Select-String -Pattern "C:\\ProgramData\\UpdateService"
    $tmpupdateps = [string]$updateps
    $updateidps = $tmpupdateps.split(";")[0].split("=")[1]
    Stop-Process -id $updateidps -Force -Confirm

    Remove-Item –path "C:\ProgramData\UpdateService" –recurse
}

if (Get-ScheduledTask "UpdateService" -ErrorAction Ignore) {

    Unregister-ScheduledTask -TaskName "UpdateService" -Confirm:$False

}

```