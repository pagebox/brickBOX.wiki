# Get-BasicAuthForHeader

Creates Basic Auth Header Value

## Syntax

``` powershell
Get-BasicAuthForHeader [-username] <String> [-password] <SecureString> [<CommonParameters>]
```

## Description

This function creates the content of the value for the 'Authorization' Property.

## Examples

### Example 1

``` powershell
PS >  Get-BasicAuthForHeader -username 'username' -password (ConvertTo-SecureString "password" -AsPlainText -Force)
```

```
returns "Basic dXNlcm5hbWU6cGFzc3dvcmQ="
```

### Example 2

``` powershell
PS >  $PSDefaultParameterValues = @{
    "Invoke-RestMethod:Headers"= @{
        'Authorization' = Get-BasicAuthForHeader -username 'username' -password (ConvertTo-SecureString "password" -AsPlainText -Force)
    }
}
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

