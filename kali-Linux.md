## 设置开机启动字符界面

问：系统里没有 /etc/inittab 这个文件，试过改 /etc/default/grub 也没用

答：如果是 systemed 的话，通过 systemctl set-default multi-user.target ，也就是相当于原本的 /etc/inittab 里面设置为 init 3 level 。

## 64位兼容32位

- dpkg --add-architecture i386
- apt-get update
- apt-get install lib32z1 lib32ncurses5

## 安装node与npm

- apt-get install nodejs
- apt-get install nodejs-legacy
- git clone git://github.com/npm/npm.git
- cd npm
- make install 

## 安装monaco字体

- wget https://github.com/cstrap/monaco-font/blob/master/install-font-ubuntu.sh
- chmod +x install-font-ubuntu.sh
- sudo ./install-font-ubuntu.sh http://www.gringod.com/wp-upload/software/Fonts/Monaco_Linux.ttf


## neofetch

```
Theme: Adwaita [GTK2], Kali-X [GTK3]
Icons: ElementaryXubuntu-dark [GTK2], Vibrancy-Kali [GTK3]
Terminal: xfce4-terminal
Terminal Font: Monospace 14
Default Font: Sans
Window Manager Title Font: DejaVu Sans Bold
```