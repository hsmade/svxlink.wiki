== Installing SvxLink on Arch Linux using the AUR ==
To be written...

////
pacman -S sudo expac yajl wget binutils make gcc perl fakeroot
export PATH=$PATH:/usr/bin/core_perl
mkdir /tmp/AUR
cd /tmp/AUR
wget https://aur.archlinux.org/packages/co/cower/cower.tar.gz
wget https://aur.archlinux.org/packages/pa/pacaur/pacaur.tar.gz
tar xvzf cower.tar.gz
tar xvzf pacaur.tar.gz
( cd cower && makepkg -is )
( cd pacaur && makepkg -is )
////
