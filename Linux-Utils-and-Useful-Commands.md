# Ubuntu

## Install AnyDesk
```curl -o /tmp/anydesk.deb https://download.anydesk.com/linux/anydesk_5.1.2-1_amd64.deb && sudo dpkg -i /tmp/anydesk.deb```
#### Note
Before a session is closed- touch the mouse on the remote machine (otherwise sometimes it gets stuck).

## Install Common Packages
```sudo apt install -y gnome-tweak-tool openssh-server samba```

## Install Development Packages
```
sudo snap install --classic code
sudo snap install --classic sublime-text
sudo snap install --classic --beta github-desktop
```

## Enable Samba
```
sudo sh -c "cat > /etc/samba/smb.conf <<EOF
[user]
    comment = Samba on Ubuntu
    path = /home/user
    read only = no
    browsable = yes
EOF"
sudo service smbd restart
sudo ufw allow samba
sudo smbpasswd -a $USER
```

# Raspberry-Pi

## Flash Raspbian SD-card

1. Download and install latest [balenaEtcher](https://www.balena.io/etcher/):

2. Download latest [raspbian_desktop](https://www.raspberrypi.com/software/operating-systems/) image:

3. Flash the raspbian_desktop image into the SD-card using balenaEtcher.

4. Before removing the SD-card, creat an empty file named "ssh" in its /boot partition.
	 You can copy the file from this folder as well.

5. Eject the card and insert it into Raspberry-Pi with a connected screen and power it up.

6. Remotly connect to the Raspberry-Pi shell via ssh (its IP address is printed to the screen):
	 ```ssh pi@192.168.1.108``` -> password: "raspbian"

## Install AnyDesk
```curl -o /tmp/anydesk.deb https://download.anydesk.com/rpi/anydesk_5.1.2-1_armhf.deb && sudo dpkg -i /tmp/anydesk.deb```

## Add WiFi Network
```sudo raspi-config nonint do_wifi_ssid_passphrase wifi_name wifi_pass```

## Run Desktop Over SSH
```startlxde-pi```
