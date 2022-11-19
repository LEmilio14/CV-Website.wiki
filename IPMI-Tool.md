## Enable NTP (for that time zone setting to work)
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN ipmi oem x10cfg ntp state enable; done`

## Set BMC time zone
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN ipmi oem x10cfg ntp timezone -0800; done`

## Set BMC NTP server
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN ipmi oem x10cfg ntp primary 172.24.123.65; done`

## Enable daylight saving
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN ipmi oem x10cfg ntp daylight yes; done`

## Get/Set BMC SEL time
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN sel time; done`

## Set IPMI host name
> ```
> ./SMCIPMITool 192.34.123.76 ADMIN ADMIN ipmi oem sethostname example01-ipmi
> ./SMCIPMITool 192.34.123.77 ADMIN ADMIN ipmi oem sethostname example02-ipmi
> ```

## Clear SEL
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN sel clear; done`

## Verify Clear SEL
> `for i in $(seq 76 77); do ./SMCIPMITool 192.34.123.${i} ADMIN ADMIN sel list; done`