`ClickHouse.Client` supports connecting to "managed" ClickHouse instances in Yandex.Cloud. As Yandex.Cloud has its own [root certification authority](https://storage.yandexcloud.net/cloud-certs/CA.pem), its certificate needs to be installed in system before one can connect to managed instance using SSL

# Linux

```bash
sudo mkdir -p /usr/local/share/ca-certificates/Yandex && \
sudo wget "https://storage.yandexcloud.net/cloud-certs/CA.pem" -O /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt && \
sudo chmod 655 /usr/local/share/ca-certificates/Yandex/YandexInternalRootCA.crt
```
In RHEL, root certificates are located in `/etc/pki/tls/certs/` instead

# Windows

```powershell
mkdir -Force $HOME\.clickhouse;
(Invoke-WebRequest https://storage.yandexcloud.net/cloud-certs/CA.pem).RawContent.Split([Environment]::NewLine)[-31..-1] | Out-File -Encoding 
ASCII $HOME\.clickhouse\YandexInternalRootCA.crt;
Import-Certificate -FilePath  $HOME\.clickhouse\YandexInternalRootCA.crt -CertStoreLocation cert:\CurrentUser\Root
```

See [official documentation](https://cloud.yandex.com/en-ru/docs/managed-clickhouse/operations/connect#get-ssl-cert)