## Git
修改或新增內容
- Windows: C:\ProgramData\Git\config
- Linux: ~/.gitconfig
```
[http]
	sslVerify = false
```

## CA certificates on Linux
- registry-1.docker.io:443 改成出錯的位址
- docker.crt 自行改名
```
$ sudo echo -n | openssl s_client -showcerts -connect registry-1.docker.io:443 2>/dev/null | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > docker.crt
$ sudo cp docker.crt /usr/local/share/ca-certificates/
$ sudo update-ca-certificates
```