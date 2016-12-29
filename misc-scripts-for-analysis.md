```bash
zcat -f /var/log/tomcat7/localhost_access_log.2016-12-* | grep /napeasy_api/ | grep -v /napeasy_api/api?key= | grep -v 193.61.202.8 | awk '{print $1 "\t" $4$5}' > ips.txt
```