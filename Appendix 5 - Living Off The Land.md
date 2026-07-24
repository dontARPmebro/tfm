
# Bash Scripts

## ping sweep
```bash
#!/bin/bash
for ip in $(seq 1 254); do ping -c 1 10.10.10.$ip | grep "bytes from" | cut -d " " -f 4 | cut -d ":" -f 1 &
done
```

## scavenge PDFs

```bash
#!/bin/bash
# requires popplin-utils
find ~/pnpt -iname "*.pdf" -print0 | while IFS= read -r -d '' f; do
  hits=$(pdftotext "$f" - 2>/dev/null | grep -iE "password|pwd|username|login|credential|api[_-]?key|secret")
  if [ -n "$hits" ]; then
    echo "### $f ###"
    echo "$hits"
    echo
  fi
done
```
# PowerShell Scripts

## ping sweep
```powershell
1..254 | ForEach-Object { $ip = "172.16.10.$_"; [PSCustomObject]@{ IP = $ip; Responding = Test-Connection -ComputerName $ip -Count 1 -Quiet } }
```

## port scan

```
1..1024 | ForEach-Object {
    $result = Test-NetConnection -ComputerName "10.10.10.35" -Port $_ -InformationLevel Quiet
    if ($result) { [PSCustomObject]@{ Port = $_; Status = "Open" } }
}
```
# Command Prompt
## ping sweep

```cmd
for /L %i in (1 1 254) do ping 172.16.6.%i -n 1 -w 100 | find "Reply"
```
# Python Scripts

## working with venv

```bash
# setup the venv
python3 -m venv path/to/venv

# activate the venv
source ./path/to/venv/bin/activate
# Your terminal prompt will now show (venv) at the beginning of the line. 

# use the new venv
python -m pip install <package, -r requirements.txt>
```

## port scan

```python
import sys
import socket
from datetime import datetime
 
ascii_banner = "PORT SCANNER"
print(ascii_banner)
 
# Defining a target
if len(sys.argv) == 2:
    
    # translate hostname to IPv4
    target = socket.gethostbyname(sys.argv[1]) 
else:
    print("Invalid amount of Argument")

# Add Banner 
print("-" * 50)
print("Scanning Target: " + target)
print("Scanning started at:" + str(datetime.now()))
print("-" * 50)
 
try:
    
    # will scan ports between 1 to 65,535
    for port in range(1,65535):
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        socket.setdefaulttimeout(1)
        
        # returns an error indicator
        result = s.connect_ex((target,port))
        if result ==0:
            print("Port {} is open".format(port))
        s.close()
        
except KeyboardInterrupt:
        print("\n Exiting Program !!!!")
        sys.exit()
except socket.gaierror:
        print("\n Hostname Could Not Be Resolved !!!!")
        sys.exit()
except socket.error:
        print("\ Server not responding !!!!")
        sys.exit()
```