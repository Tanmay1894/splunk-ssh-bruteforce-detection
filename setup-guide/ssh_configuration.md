# SSH Server Configuration

Install SSH server on Ubuntu.

```
sudo apt update
sudo apt install openssh-server
```

Start the service.

```
sudo systemctl start ssh
sudo systemctl enable ssh
```

Verify status.

```
sudo systemctl status ssh
```

Authentication logs are stored in:

```
/var/log/auth.log
```
