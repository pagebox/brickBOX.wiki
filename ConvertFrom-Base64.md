# ConvertFrom-Base64

Reverts a base64 string into text

## Syntax

``` powershell
ConvertFrom-Base64 [-Base64String] <String> [-Encoding <Encoding>] [<CommonParameters>]
```

## Description

This function reverts a base64 encoded string back into its original text form.

## Examples

### Example 1

``` powershell
PS> ConvertFrom-Base64 'Q2h1Y2hpY2jDpHNjaHRsaQ'
```
```
Chuchichäschtli
```

### Example 2

``` powershell
PS> 'QwBoAHUAYwBoAGkAYwBoAOQAcwBjAGgAdABsAGkA' | ConvertFrom-Base64 -Encoding ([System.Text.Encoding]::Unicode)
```
```
Chuchichäschtli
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

