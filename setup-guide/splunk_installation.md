# Splunk Installation

Download Splunk Enterprise.

```
wget https://download.splunk.com/products/splunk/releases/9.0.1/linux/splunk-9.0.1-82c987350fde-linux-2.6-amd64.deb
```

Install package.

```
sudo dpkg -i splunk*.deb
```

Start Splunk.

```
sudo /opt/splunk/bin/splunk start
```

Access the web interface.

```
http://<server-ip>:8000
```

## Add Log Monitoring

```
sudo /opt/splunk/bin/splunk add monitor /var/log/auth.log
```

Restart Splunk.

```
sudo /opt/splunk/bin/splunk restart
```
