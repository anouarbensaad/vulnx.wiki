# Usage

    usage: photon.py [options]
    
      -u --url              url target to scan
      -D --dorks            search webs with dorks
      -o --output           specify output directory
      -t --timeout          http requests timeout
      -c --cms-info         search cms info[themes,plugins,user,version..]
      -e --exploit          searching vulnerability & run exploits
      -w --web-info         web informations gathering
      -d --domain-info      subdomains informations gathering
      -l, --dork-list       list names of dorks exploits
      --threads             number of threads

### Scan a single website

Option: `-u` or `--url`

Scanning the target you choose & auto cms detected.

    vulnx -u "http://example.com"

### Timeout

Option: `--timeout` | Default: 3

It is possible to specify a number of seconds to wait before considering the HTTP(S) request timed out.

    vulnx -u "http://example.com --timeout=4

### Run Exploits

Option: `--exploit` or `-e`

Scanning the vulnerability on this target & if vuln true: auto shell inject.

    vulnx -u "http://example.com --exploit

### CMS Informations Gathering

Option: `--cms-info` or `-c`

It is possible to specify the type of search example (version, themes, plugins, user or all)

    vulnx -u "http://example.com --cms-info all

### Subdomains & IP Informations Gathering

Option: `--domain-info` or `-d`

Scanning the subdomains & ips from of target.

    vulnx -u "http://example.com --domain-info

### Website Informations Gathering

Option: `--web-info` or `-w`

infromations gathering from url, like org, country , cloudflare ipaddress & more ...

    vulnx -u "http://example.com --web-info


### Searching dorks

Option: `--dorks` or `-D`

Searching url target from dorks.

    vulnx --dorks Blaze


### Listing table of dorks

Option: `--list-dorks` or `-l`

Searching name exploits available.

    vulnx `--list-dorks`

### Number of threads

Option: `--threads` | Default: 1

It is possible to make concurrent request to the target and -t option can be used to specify the number of concurrent requests to make.
While threads can help to speed up crawling, they might also trigger security mechanisms. A high number of threads can also bring down small websites.

    vulnx -u "http://example.com" -t 4
