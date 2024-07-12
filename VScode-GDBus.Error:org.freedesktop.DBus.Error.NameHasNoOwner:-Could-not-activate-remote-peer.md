## The Problem:
I recently hosed my development VM (CentOS 8) and decided to move to CentOS9.

My primary editor of choice is Vim, but I primarily use Visual Studio Code when I need a _real_ IDE.

The way I start VScode is from a terminal `[kgigiano@cent9-devbox ~]$ code`

VScode launches from my VM and is presented on my host machine.

During my initial setup, I attempted to open a folder to access all my checked out repositories.

![image](https://github.com/user-attachments/assets/776f7ee9-e910-4cd7-9bec-fa355fbfac9f)

Oddly, nothing would happen.

I also found nothing would happen when I would attempt to open a file.

Upon tailing the messages log, I found a strange message over and over again:

`GDBus.Error:org.freedesktop.DBus.Error.NameHasNoOwner: Could not activate remote peer`

After lots and lots of digging, I came to realize there is some kind of issue with `xdg-desktop-portal`

## The Workaround:
The fix is to basically remove GNOME.

VScode will work without issue after removing GNOME, but I figured I would add a GUI just in case.

I rarely use a GUI, so I picked XFCE.

### Remove GDM:
```
sudo dnf remove gdm -y
sudo dnf remove xdg-desktop-portal-gtk -y
sudo dnf remove xdg-desktop-portal -y
sudo init 6
```
### (Optional) Install XFCE and LightDM:
```
sudo dnf install epel-release -y
sudo dnf groupinstall base-x -y
sudo dnf groupinstall xfce-desktop -y
sudo dnf install lightdm -y
sudo systemctl enable lightdm -y
sudo systemctl start lightdm -y
```

I hope this helps someone else :)