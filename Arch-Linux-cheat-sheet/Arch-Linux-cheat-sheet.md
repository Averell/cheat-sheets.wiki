base installation
-----
Usefull tutorials:
* https://wiki.archlinux.de/title/Anleitung_f%C3%BCr_Einsteiger
* https://wiki.archlinux.de/title/Festplatte_verschl%C3%BCsseln
* https://wiki.archlinux.de/title/Arch_Linux_auf_Deutsch_stellen
* https://wiki.archlinux.org/index.php/Backlight

Basic package installation for a desktop system
-----
~~~bash
 pacman -Sy syslinux \
   zsh \
   sudo \
   networkmanager \
   vim \
   tlp \ # http://thinkwiki.de/TLP_-_Linux_Stromsparen
   acpid \
   ntp \
   dbus \
   avahi \
   cups \
   ntp \
   xorg-server \
   xorg-xinit \
   xorg-utils \
   xorg-server-utils \
   xf86-video-intel \
   i3-wm \
   ttf-font \
   ttf-dejavu \
   ttf-liberation \
   alsa-utils \
   chromium \
   firefox \
   firefox-i18n-de \
   flashplugin \
   icedtea-web-java7 \
   libmythes libreoffice-de hunspell-de hyphen-de mythes-de \
   calibre \
   mplayer \
   youtube-dl \
   pmount \
   rsync \
   powertop \
   python-pip \
   pm-utils \
   dmenu \
   terminator \
   arandr \
   i3lock \
   i3status \
   feh \
   git \
   gconf \
   qca-ossl \
   thunar-volman \
   pavucontrol \
   thunar-archive-plugin \
   thunar-media-tags-plugin \
   zip \
   unzip \
   unrar


pacman -S font-bh-ttf ttf-bitstream-vera  ttf-croscore ttf-dejavu ttf-droid ttf-roboto noto-fonts ttf-liberation ttf-ubuntu-font-family

yaourt ttf-ms-fonts
yaourt ttf-google-fonts-git
~~~