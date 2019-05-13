# How to use the cli

## Get the cli version
Current version ipfinder cli `-v` or `--version`
```bash
$ ipfinder -v
IPFinder Command Line Interface 1.0.0 by ipfinder.io Teams 

```
## Get help text
ipfinder cli help section `-h` or `--help`
```bash
$ ipfinder -h
[!]Website:: https://ipfinder.io
[!]PHP version::[ 7.3.4-1+ubuntu16.04.1+deb.sury.org+3 ]
[!]IPFinder cli version::[ 1.0.0 ]
[!]IPFinder Config file::[ /home/moha/.ipfindertoken.json ]
[!]uname::[ Linux mr-moha 4.13.0-43-generic #48~16.04.1-Ubuntu SMP Thu May 17 12:56:46 UTC 2018 x86_64]
[!]pwd ::[ /home/moha]
[!]Help::ipfinder --help

-h ,--help  This help text
-o ,--output  save to a given file
-u ,--update  App Code update
-a ,--auth   lookup your IP address information.
	[Example]:
		 $ ipfinder -a
-i ,--ip  fetching IP address information.
	[Example]:
		 $ ipfinder --ip 1.0.0.0
		 $ ipfinder -i 2c0f:fb50:4003::
		 $ ipfinder -i filename
-n ,--asn   fetching AS number information.
	[Example]:
		 $ ipfinder --ip 1.0.0.0
		 $ ipfinder -i 2c0f:fb50:4003::
		 $ ipfinder -i filename
-r ,--ranges fetching IP Address Ranges information.
	[Example]:
		 $ ipfinder --ip 1.0.0.0
		 $ ipfinder -i 2c0f:fb50:4003::
		 $ ipfinder -i filename
-f ,--firewall fetching firewall information supported format https://ipfinder.io/docs/?shell#firewall.
	[Example]:
		 $ ipfinder -f AS1 --format juniper_junos 
		 $ ipfinder --firewall DZ -m web_config_allow 
-s ,--status   Get information for your token.
	[Example]:
		 $ ipfinder -s
-g ,--config  Add your Token.
	[Example]:
		 $ ipfinder --config {Your_token_here}
-l ,--shell  Run interactively
```
## Lookup your IP address information
you can lookup with **argument** or **interactively** 
```bash
$ # with argument
$ ipfinder -a

| status                         | {!} ok 
| status_message                 | {!} Query was successful 
| ip                             | {!} 197.115.178.217 
| type                           | {!} IPV4 
| continent_code                 | {!} AF 
| continent_name                 | {!} Africa 
| country_code                   | {!} DZ 
| country_name                   | {!} Algeria 
| country_native_name            | {!} الجزائر 
| region_name                    | {!} Algiers 
| city                           | {!} Algiers 
--------------------------------------------------------------------------------
```
## Fetching IP address information
you can lookup with **argument** or **interactively** 
```bash
$ # with argument
$ ipfinder -i 1.0.0.0

| status                         | {!} ok 
| status_message                 | {!} Query was successful 
| ip                             | {!} 1.0.0.0 
| type                           | {!} IPV4 
| continent_code                 | {!} OC 
| continent_name                 | {!} Oceania 
| country_code                   | {!} AU 
| country_name                   | {!} Australia 
| country_native_name            | {!} Australia 
| region_name                    | {!} Queensland 
| city                           | {!} South Brisbane 
--------------------------------------------------------------------------------
```
## Fetching AS number information
you can lookup with **argument** or **interactively** 
```bash
$ # with argument
$ ipfinder -n as36947
| status                         | {!} ok 
| status_message                 | {!} Query was successful 
| asn                            | {!} AS36947 
| org_name                       | {!} Telecom Algeria 
| continent_code                 | {!} AF 
| continent_name                 | {!} Africa 
| country_code                   | {!} DZ 
| country_name                   | {!} Algeria 
| allocated                      | {!} 2007-04-27 
| registry                       | {!} afrinic 
| domain                         | {!} algerietelecom.dz 
| num_ips_ipv4                   | {!} 4,353,792 
| num_ips_ipv6                   | {!} 79228162514264337593543950336 
| as_name                        | {!} ALGTEL-AS 
| org_id                         | {!} ORG-TA23-AFRINIC 
| comany_type                    | {!} isp 
| ping                           | {!} 270.1 ms 
| download                       | {!} 10.97 ms 
| upload                         | {!} 0.79 ms 
| total_peers                    | {!} 4 
| 0                              | {!} AS12956 
| 1                              | {!} AS174 
| 2                              | {!} AS5511 
| 3                              | {!} AS6762 
| total_upstreams                | {!} 4 
| 0                              | {!} AS12956 
| 1                              | {!} AS174 
| 2                              | {!} AS5511 
| 3                              | {!} AS6762 
| total_downstreams              | {!} 3 
| 0                              | {!} AS327712 
| 1                              | {!} AS327931 
| 2                              | {!} AS33779 
| total_prefixes                 | {!} 258 
| 0                              | {!} 41.96.0.0/16 
| 1                              | {!} 41.96.0.0/13 
| 2                              | {!} 41.96.0.0/12 
| 3                              | {!} 41.97.0.0/16 
| 4                              | {!} 41.98.64.0/19 
| 5                              | {!} 41.98.96.0/19 
| 6                              | {!} 41.99.0.0/17 
| 7                              | {!} 41.99.128.0/17 
| 8                              | {!} 41.100.0.0/17 
| 9                              | {!} 41.100.128.0/18 
| 10                             | {!} 41.100.192.0/19 
| 11                             | {!} 41.100.224.0/19 
| 12                             | {!} 41.101.0.0/18 
| 13                             | {!} 41.101.64.0/18 
| 14                             | {!} 41.101.128.0/20 
| 15                             | {!} 41.101.144.0/20 
....
....
....
....
| 256                            | {!} 2c0f:f858:1::/48 
| 257                            | {!} 2c0f:f858::/32 
--------------------------------------------------------------------------------
```
## Get information for your token
API service information `-s` or `--status`
```bash
$ ipfinder -s
| apiKey                         | {!} free 
| queriesPerDay                  | {!} 4000 
| queriesLeft                    | {!} 3970 
| key_type                       | {!} free 
| key_info                       | {!} Free API 4.000 queries per day 
| status                         | {!} active 
--------------------------------------------------------------------------------
```
## Fetching IP Address Ranges information
you can lookup with **argument** or **interactively** 

```bash
$ ipfinder -r "Telecom Algeria"
| status                         | {!} ok 
| status_message                 | {!} Query was successful 
| org_name                       | {!} Telecom Algeria 
| continent_code                 | {!} AF 
| continent_name                 | {!} Africa 
| country_name                   | {!} Algeria 
| domain                         | {!} algerietelecom.dz 
| num_ranges                     | {!} 273 
| num_ipv4                       | {!} 4,419,584 
| num_ipv6                       | {!} 79,228,162,514,264,337,593,543,950,336 
| num_asn                        | {!} 3 
| asn                            | {!} 327712 
| OrgId                          | {!} ORG-TA23-AFRINIC 
| Total_prefix                   | {!} 12 
| Total_v4                       | {!} 65,792 
| Total_v6                       | {!} 0 
| asn                            | {!} 36947 
| OrgId                          | {!} ORG-TA23-AFRINIC 
| Total_prefix                   | {!} 261 
| Total_v4                       | {!} 4,353,792 
| Total_v6                       | {!} 79,228,162,514,264,337,593,543,950,336 
| asn                            | {!} 33774 
| OrgId                          | {!} ORG-TA23-AFRINIC 
| Total_prefix                   | {!} 0 
| Total_v4                       | {!} 0 
| Total_v6                       | {!} 0 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.0.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.0.0/16 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.1.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.2.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.4.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.5.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.6.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.7.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.11.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.251.0/24 
| asn                            | {!} 327712 
| prefix                         | {!} 154.121.252.0/22 
| asn                            | {!} 327712 
| prefix                         | {!} 213.140.59.0/24 
.....
....
..
.
| prefix                         | {!} 213.140.56.0/22 
```

## Fetching firewall information
you can lookup with **argument** or **interactively** 
[supported format](https://ipfinder.io/docs/?shell#firewall)
```bash
$ ipfinder -f as36947 --format apache_allow
# -------------------------------------------------------
# Source: https://ipfinder.io/
# -------------------------------------------------------
# _____ ______   __  _             _
#|_   _|| ___ \ / _|(_)           | |
#  | |  | |_/ /| |_  _  _ __    __| |  ___  _ __
#  | |  |  __/ |  _|| || '_ \  / _` | / _ \| '__|
# _| |_ | |    | |  | || | | || (_| ||  __/| |
# \___/ \_|    |_|  |_||_| |_| \__,_| \___||_|
#
#______  _                             _  _
#|  ___|(_)                           | || |
#| |_    _  _ __  ___ __      __ __ _ | || |
#|  _|  | || '__|/ _ \ \ /\ / // _` || || |
#| |    | || |  |  __/ \ V  V /| (_| || || |
#\_|    |_||_|   \___|  \_/\_/  \__,_||_||_|
# -------------------------------------------------------
# [Important] Please update this list every month
# May 13, 2019, 8:07 pm
# Total ips: 7,929,600
# Download by ASN: AS36947
# -------------------------------------------------------
allow from 105.100.0.0/16 
allow from 105.101.0.0/16 
allow from 105.102.0.0/18 
allow from 105.102.128.0/17 
allow from 105.102.64.0/19 
allow from 105.103.0.0/16 
allow from 105.104.0.0/17 
allow from 105.104.128.0/20 
allow from 105.104.144.0/21 
allow from 105.104.152.0/21 
allow from 105.104.160.0/19 
allow from 105.104.192.0/19 
allow from 105.104.224.0/19 
allow from 105.105.0.0/17 
allow from 105.105.128.0/18 
allow from 105.105.192.0/19 
allow from 105.105.240.0/20 
allow from 105.106.0.0/19 
allow from 105.106.128.0/18 
allow from 105.106.192.0/20 
allow from 105.106.208.0/20 
allow from 105.106.224.0/19 
allow from 105.106.32.0/20 
allow from 105.106.48.0/20 
allow from 105.106.64.0/19 
allow from 105.106.96.0/19 
allow from 105.107.0.0/17 
allow from 105.107.128.0/18 
allow from 105.108.0.0/16 
allow from 105.109.0.0/17 
allow from 105.109.192.0/18 
allow from 105.110.0.0/17 
allow from 105.110.128.0/18 
allow from 105.110.192.0/18 
allow from 105.111.128.0/18 
allow from 105.111.16.0/20 
allow from 105.111.48.0/20 
allow from 105.111.64.0/19 
allow from 105.111.96.0/19 
allow from 105.96.0.0/12 
allow from 105.96.0.0/17 
....
...
..
.

```
## Application config

```bash
$ ipfinder -g
Enter Your Api key:free
Enter your lang:en
```