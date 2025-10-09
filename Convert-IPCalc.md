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
PS> Convert-IPCalc 10.10.100.5/24
```
```
Address   : 10.10.100.5
Address32 : 168453125
Netmask   : 255.255.255.0
Wildcard  : 0.0.0.255
Network   : 10.10.100.0/24
Broadcast : 10.10.100.255
HostMin   : 10.10.100.1
HostMax   : 10.10.100.254
Hosts/Net : 254
```

### Example 2

``` powershell
PS> Convert-IPCalc -IPAddress 10.100.100.1 -NetMask 255.255.255.0
```
```
Address   : 10.100.100.1
Address32 : 174351361
Netmask   : 255.255.255.0
Wildcard  : 0.0.0.255
Network   : 10.100.100.0/24
Broadcast : 10.100.100.255
HostMin   : 10.100.100.1
HostMax   : 10.100.100.254
Hosts/Net : 254
```

### Example 3

``` powershell
PS> Convert-IPCalc 192.168.0.1/24 -IncludeBinaryOutput
```
```
Address         : 192.168.0.1
Address32       : 3232235521
Netmask         : 255.255.255.0
Wildcard        : 0.0.0.255
Network         : 192.168.0.0/24
Broadcast       : 192.168.0.255
HostMin         : 192.168.0.1
HostMax         : 192.168.0.254
Hosts/Net       : 254
AddressBinary   : 11000000101010000000000000000001
NetmaskBinary   : 11111111111111111111111100000000
WildcardBinary  : 00000000000000000000000011111111
NetworkBinary   : 11000000101010000000000000000000
HostMinBinary   : 11000000101010000000000000000001
HostMaxBinary   : 11000000101010000000000011111110
BroadcastBinary : 11000000101010000000000011111111
```

### Example 4

``` powershell
PS> Convert-IPCalc 192.168.0.1/24 -IncludeHostList
```
```
Address   : 192.168.0.1
Address32 : 3232235521
Netmask   : 255.255.255.0
Wildcard  : 0.0.0.255
Network   : 192.168.0.0/24
Broadcast : 192.168.0.255
HostMin   : 192.168.0.1
HostMax   : 192.168.0.254
Hosts/Net : 254
HostList  : {192.168.0.1, 192.168.0.2, 192.168.0.3, 192.168.0.4…}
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

