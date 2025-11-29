# Ubuntu 22.10 not allowing SSH with a password

When someone tries to SSH to an Ubuntu server for Password based Authentication without a stored public key below error shows.
> Error-- Permission denied (publickey)

## Solution-
Go to Ubuntu machine and edit file **sshd_config** using vi/vim/nano with sudo priviledge.
```
sudo vim /etc/ssh/sshd_config
```

Then find PasswordAuthentication and make it yes
```
PasswordAuthentication yes
```

Add one line ChallengeResponseAuthentication with value yes
```
ChallengeResponseAuthentication yes
```

Keep KbdInteractiveAuthentication with value no
```
KbdInteractiveAuthentication no
```

After saving the changes Restart the SSH service
```
sudo systemctl restart sshd
```








