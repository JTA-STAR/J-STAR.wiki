Welcome to the J-STAR wiki!

### How do I synchronize network time?

```
sudo apt install -y ntpdate
sudo ntpdate -u pool.ntp.org
date
```

### How do Reinstall “make” in Raspberry Pi 5B Bookworm version?

Reinstall “make”

```
sudo mv /var/lib/dpkg/info/pixflat-icons.list /var/lib/dpkg/info/pixflat-icons.list.old
sudo dpkg --clear-avail
sudo apt update
sudo apt remove make
#sudo apt autoremove
sudo apt install -y make
```