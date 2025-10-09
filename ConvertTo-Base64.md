# ConvertTo-Base64

Converts a String into a base64 string

## Syntax

``` powershell
ConvertTo-Base64 [-TextString] <String> [-Encoding <Encoding>] [<CommonParameters>]
```

## Description

This function converts a string into its base64 representation.

## Examples

### Example 1

``` powershell
PS> ConvertTo-Base64 'Chuchichäschtli'
```
```
Q2h1Y2hpY2jDpHNjaHRsaQ==
```

### Example 2

``` powershell
PS> 'Chuchichäschtli' | ConvertTo-Base64 -Encoding ([System.Text.Encoding]::Unicode)
```
```
QwBoAHUAYwBoAGkAYwBoAOQAcwBjAGgAdABsAGkA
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

