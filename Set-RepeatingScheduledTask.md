# Set-RepeatingScheduledTask

Creates or ReCreates a Scheduled Task which executes a pwsh script as interval.

## Syntax

``` powershell
Set-RepeatingScheduledTask [-ScriptFile] <FileSystemInfo> [[-ScriptParam] <String>] [-User] <String> [-Password] <SecureString> [[-TaskName] <String>] [[-TaskPath] <String>] [[-RepetitionInterval] <TimeSpan>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function creates or recreates a Scheduled Task which executes a PowerShell script at a specified interval.

## Examples

### Example 1

``` powershell
PS >  Set-RepeatingScheduledTask -ScriptFile (Get-Item '.\test.ps1') -User "$env:COMPUTERNAME\$env:USERNAME" -Password (Get-Secret 'localWS' $env:USERNAME)
```

### Example 2

``` powershell
PS >  $params = @{
    ScriptFile = Get-Item '.\test.ps1'
    ScriptParam = '-ALL'
    User = "$env:COMPUTERNAME\$env:USERNAME"
    Password = Get-Secret 'localWS' $env:USERNAME
    TaskName = 'test script'
    TaskPath = "\page\"
    RepetitionInterval = (New-TimeSpan -Hours 12)
}
```

```
Set-RepeatingScheduledTask @params
```

## Parameters

### Base64String <String>

- Required?: true
- Position?: 1
- Default value: 
- Accept pipeline input?: true (ByValue)
- Aliases: 
- Accept wildcard characters?: false

### Encoding <Encoding>

- Required?: false
- Position?: named
- Default value: [System.Text.Encoding]::Utf8
- Accept pipeline input?: false
- Aliases: 
- Accept wildcard characters?: false

### \<CommonParameters>
This cmdlet supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, WarningAction, WarningVariable,
OutBuffer, PipelineVariable, and OutVariable. For more information, see
about_CommonParameters (https://go.microsoft.com/fwlink/?LinkID=113216).

## Return Value



