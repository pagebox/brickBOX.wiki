# Convert-IPCalc

Calculate IP subnet information

## Syntax

``` powershell
Convert-IPCalc [-IPAddress] <String> [[-Netmask] <String>] [-IncludeBinaryOutput] [-IncludeHostList] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## Description

This function calculates the IP subnet information based upon the entered IP address and subnet. 
It can accept either CIDR notation or a subnet mask in dotted decimal format. 
The output includes details such as the network address, broadcast address, host range, and the number of hosts per subnet. 
Optional parameters allow for the inclusion of binary representations of the IP addresses and a list of all possible host addresses within the subnet.

## Examples

### Example 1

``` powershell
PS >  Convert-IPCalc 10.10.100.5/24
```

### Example 2

``` powershell
PS >  Convert-IPCalc -IPAddress 10.100.100.1 -NetMask 255.255.255.0
```

### Example 3

``` powershell
PS >  Convert-IPCalc 192.168.0.1/24 -IncludeBinaryOutput
```

### Example 4

``` powershell
PS >  Convert-IPCalc 192.168.0.1/24 -IncludeHostList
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

System.Management.Automation.PSObject

