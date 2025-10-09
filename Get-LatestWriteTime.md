# Get-LatestWriteTime

Retrieves the latest write time of files in subfolders

## Syntax

``` powershell
Get-LatestWriteTime [-path] <String> [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function retrieves the latest write time of files within a specified folder and its subfolders.

## Examples

### Example 1

``` powershell
PS >  Get-LatestWriteTime '.'
```

### Example 2

``` powershell
PS >  Get-LatestWriteTime '.' | Sort-Object DaysAgo -Descending | Out-GridView -OutputMode Single | Select-Object -ExpandProperty Folder | Set-Clipboard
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

System.Management.Automation.PSObject

