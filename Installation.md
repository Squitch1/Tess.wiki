# Linux
## Archlinux
### Install with AUR
Link: https://aur.archlinux.org/packages/tess-git

You can use an AUR package manager as [yay](https://github.com/Jguer/yay) or [pamac](https://gitlab.manjaro.org/applications/pamac/) for example.

Example with yay:
```sh
yay -S tess-git
```

### Install with archive
Link: https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess-git-x86_64.pkg.tar.zst

Install wget to download:
```bash
pacman -S wget
```

Download and install the package:
```bash
wget https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess-git-x86_64.pkg.tar.zst && pacman -U ./tess-git-x86_64.pkg.tar.zst
```

## Debian-Ubuntu
### Install with Tess Debian repository
Install requirements:
```bash
apt install curl apt-transport-https gnupg2
```
Import GPG key:
```bash
curl -s https://apt.tessapp.dev/key.gpg | gpg --dearmor | tee /usr/share/keyrings/tess.gpg > /dev/null
```

Add the repository in `/etc/apt/sources.list.d/`:
```bash
echo 'deb [signed-by=/usr/share/keyrings/tess.gpg] https://apt.tessapp.dev stable main' >> /etc/apt/sources.list.d/tess-packages.list
```

Update repositories and install package:
```bash
apt update && apt install tess
```

### Install with deb package
Link: https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess_0.6.0-1_all.deb

Install wget to download:
```bash
apt install wget
```

Download the file:
```bash
wget https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess_0.6.0-1_all.deb
```

Install package:
```bash
apt install -f ./tess_0.6.0-1_all.deb
```

## RedHat-Fedora
### Install with Tess RPM repository
Install requirement:
```bash
yum install curl 
```

Add the repository in `/etc/yum.repos.d/`:
```bash
curl https://rpm.tessapp.dev/tess.repo > /etc/yum.repos.d/tess.repo
```

Update repositories and install package:
```bash
yum check-update && yum install tess
```

### Install with RPM package
Link: https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess-0.6.0-x86_64.rpm

Install wget to download:
```bash
yum install wget
```

Download the file:
```bash
wget https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess-0.6.0-x86_64.rpm
```

Install package:
```bash
rpm -Uvh ./tess-0.6.0-x86_64.rpm
```

## Snapcraft
Link: https://snapcraft.io/tess

Install Snap if you don't have it with this [tutorial](https://snapcraft.io/docs/installing-snapd).

Install package:
```bash
snap install tess --classic
```

# Windows
## Chocolatey
Start by installing Chocolatey, the installation information is available [here](https://chocolatey.org/install).

If you want to have informations about the package it's available [here](https://community.chocolatey.org/packages/tess/).

When all this is done you can now install the package:
```bash
choco install tess
```

## Winget
Start by installing Winget, the installation information is available [here](https://github.com/microsoft/winget-cli).

When this is done you can now install the package:
```bash
winget install Squitch.Tess
```


## Manually
Download and execute the setup.
<br>
Link: https://github.com/SquitchYT/Tess/releases/download/0.6.0/tess-setup.exe