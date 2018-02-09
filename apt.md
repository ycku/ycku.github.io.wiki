## Is it possible to have APT accept an “invalid” certificate?
- https://unix.stackexchange.com/questions/317695/is-it-possible-to-have-apt-accept-an-invalid-certificate

遇到 HSTS 的問題, 像是 docker.com, 無法 apt update
不清楚實際怎麼產生的, 但確定是可以信任的來源.
就直接關閉檢查.

/etc/apt/apt.conf.d/80sslexceptions
```
// Do not verify peer certificate
Acquire::https::Verify-Peer "false";
// Do not verify that certificate name matches server name
Acquire::https::Verify-Host "false";
```

如果只要對單一網站忽略的話
```
Acquire::https::repo.domain.tld::Verify-Peer "false";
Acquire::https::repo.domain.tld::Verify-Host "false";
```