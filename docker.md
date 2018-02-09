## docker X509 驗證錯誤的終極解決辦法
- http://www.cnblogs.com/sting2me/p/5596222.html

Tested on UBUNTU 17.10
```
$ sudo echo -n | openssl s_client -showcerts -connect registry-1.docker.io:443 2>/dev/null | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > docker.crt
$ sudo cp docker.crt /usr/local/share/ca-certificates/
$ sudo update-ca-certificates
```

- registry-1.docker.io可能會改變, 就多做幾次