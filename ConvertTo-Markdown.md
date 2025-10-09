# ConvertTo-Markdown

Converts a PowerShell object to a Markdown table.

## Syntax

``` powershell
ConvertTo-Markdown [-InputObject] <PSObject[]> [<CommonParameters>]
```

## Description

This function converts a PowerShell object to a Markdown table format.

## Examples

### Example 1

``` powershell
PS >  Get-Process | Where-Object {$_.mainWindowTitle} | Select-Object ID, Name, Path, Company | ConvertTo-Markdown
```

```
This command gets all the processes that have a main window title, and it displays them in a Markdown table format with the process ID, Name, Path and Company.
```

### Example 2

``` powershell
PS >  ConvertTo-Markdown (Get-Date)
```

```
This command converts a date object to Markdown table format
```

### Example 3

``` powershell
PS >  Get-Alias | Select Name, DisplayName | ConvertTo-Markdown
```

```
This command displays the name and displayname of all the aliases for the current session in Markdown table format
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

