# Format-Bytes

Formats a number to a byte size value

## Syntax

``` powershell
Format-Bytes [[-number] <Single>] [<CommonParameters>]
```

## Description

This function formats a number to a byte size value.

## Examples

### Example 1

``` powershell
PS >  Format-Bytes 2000
```

```
returns "1.95 KB"
```

### Example 2

``` powershell
PS >  2000 | Format-Bytes
```

```
returns "1.95 KB"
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

