# Sheld
## Overview
Sheld is a open source solution of security.

## Devices(and Repository)
### Client device
* Client device use sheldwall (proxy) to access to other.

#### Sheld for Iot
* Sheld for Iot is the client device that is a IoT module to access with sheldwall.

### Sheldwall(Proxy + Firewall)
* Sheldwall is a HTTPS proxy server.
* It analytics and check packets with Shelrepo data to block danger packets.
* It has web site that show us analytics results and set up sheldwall config(Where ShelRepos use ?, What devices accept ?).

### ShelRepo(Git Repository)
* ShelRepo is a git repository that has danger packet data(like packet body and IP address) list.

## Network Chart  
```
                 ShelRepo
                     ↑
                     ↓
Client Device ←→ Sheldwall ←→ Other
```
Maybe I will update network chart after（ ＾ω＾）