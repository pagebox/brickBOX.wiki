# Clear-Secret

Removes secure strings from hkcu.

## Syntax

``` powershell
Clear-Secret [-projectName] <String> [[-Name] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function removes secure strings from the Windows registry under the HKCU hive.

## Examples

### Example 1

``` powershell
PS >  Clear-Secret 'myProject' 'myPassword'
Removes the 'myPassword' secret form the registry
```

### Example 2

``` powershell
PS >  Clear-Secret 'myProject'
Removes the whole project 'myProject' with all its secret form the registry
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



