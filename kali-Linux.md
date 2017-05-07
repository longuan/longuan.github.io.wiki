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