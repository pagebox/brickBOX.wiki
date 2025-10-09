# Set-IniContent

Adds or updates key-value pairs in ini-files.

## Syntax

``` powershell
Set-IniContent [-payload] <Array> [-key] <String> [-value] <String> [[-section] <String>] [-uncomment] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function adds or updates key-value pairs in ini-files.

## Examples

### Example 1

``` powershell
PS >  $payload = Set-IniContent $payload 'color' 'red' 
sets the color=red in an ini-like content of $payload.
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

System.String

