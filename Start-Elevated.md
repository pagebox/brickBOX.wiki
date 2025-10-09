# Start-Elevated

Executes a PowerShell script or command with elevated rights

## Syntax

``` powershell
Start-Elevated [-Command] <String> [-NoExit] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function executes a PowerShell script or command with elevated rights.

## Examples

### Example 1

``` powershell
PS> Start-Elevated 'notepad.exe'
```
```
Runs notepad as administrator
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



