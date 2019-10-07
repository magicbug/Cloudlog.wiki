Create a bash file on the command line with  `nano cloudlog.sh`

```bash
#!/bin/bash
cd <Full-Path-To-Cloudlog-Folder> && git pull
```
Allow the bash file to be excucted 

`chmod +x cloudlog.sh`

You can test it with `./cloudlog.sh`
