# Set-Secret

Saves secure strings to hkcu in a secure way.

## Syntax

``` powershell
Set-Secret [-projectName] <String> [-Name] <String> [[-Secret] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function saves a secure string to the Windows registry under the HKCU hive. It can either take a plain text secret as input or prompt the user to enter it securely. 
The secret is stored in an encrypted format using PowerShell's ConvertFrom-SecureString cmdlet.

## Examples

### Example 1

``` powershell
PS >  $password = Set-Secret 'myProject' 'SecretName' 'myPassword'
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



