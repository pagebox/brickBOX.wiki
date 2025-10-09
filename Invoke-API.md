# Invoke-API

Simplifies Invoke-RestMethod calls

## Syntax

``` powershell
Invoke-API [[-Method] <String>] [[-Uri] <String>] [[-Payload] <String>] [-NoOutput] [[-Headers] <Hashtable>] [[-ContentType] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function simplifies Invoke-RestMethod calls for REST APIs.

## Examples

### Example 1

``` powershell
PS> Invoke-API get "https://api.ipify.org?format=json"
```
```
ip
--
178.194.238.xxx
```

### Example 2

``` powershell
PS> Invoke-API post "https://httpbin.org/post" -Payload '{"Id": 12345 }'
```

### Example 3

``` powershell
PS> $PSDefaultParameterValues = @{
    "Invoke-RestMethod:Headers"= @{
        'Accept' = "application/json"
        'Authorization' = "Basic $([Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes("username:pa$$word")))"
    }
    "Invoke-RestMethod:ContentType"="application/json; charset=utf-8"
}
"Invoke-API post "https://reqres.in/api/users" -Payload @"
    {
        "name": "Julius User",
        "job": "leader"
    }
"@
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

System.Object

