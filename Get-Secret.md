# Get-Secret

Reads secure strings from hkcu.

## Syntax

``` powershell
Get-Secret [-projectName] <String> [-Name] <String> [-AsPlainText] [<CommonParameters>]
```

## Description

This function retrieves a secure string from the Windows registry under the HKCU hive.

## Examples

### Example 1

``` powershell
PS >  $password = Get-Secret 'myProject' 'myPassword'
Gets the password earlier saved from the registry and sets $password as SecureString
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



