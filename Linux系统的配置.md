折腾过openSUSE，ubuntu，mint，arch，kali之后，决定使用manjaro了

## 常用软件

- freetype https://sourceforge.net/projects/freetype/   https://www.freetype.org
- typora   markdown编辑器
- monaco   [monaco字体](https://github.com/fangwentong/dotfiles/raw/master/ubuntu-gui/fonts/Monaco.ttf)
- mpv      轻量级视频播放器
- ida-pro 6.4
- sublime `boxy theme、anaconda、emmet、markdowneditting、 omnimarkuppreviewer、sidebaremhancement、linter-php`
- chrome `wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb`
- virtualbox  顺带安装一下客户端增强功能的iso
- googlepinyin `sudo apt-get install fcitx fcitx-googlepinyin`
- vlc
- docker https://termilus.com/blog/2016/11/04/how-to-install-docker-on-kali-linux/
- xfce4-screenshooter-plugin 截图，apt安装
- scrot  命令行截图工具
- qpdfview  pdf查看器
- calibre 电子书管理
- franz 集成tg，wechat等等网页版的客户端聊天工具
- vnote 笔记管理工具，makrdown，本地
- gpick 取色器 `apt install gpick`

## jdk环境

```
sudo vim ~/.bashrc
　文件的末尾追加下面内容:

#set oracle jdk environment
export JAVA_HOME=/usr/lib/jvm/jdk1.7.0_60  ## 这里要注意目录要换成自己解压的jdk 目录
export JRE_HOME=${JAVA_HOME}/jre  
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib  
export PATH=${JAVA_HOME}/bin:$PATH  

　使环境变量马上生效source ~/.bashrc

设置系统默认jdk 版本

sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk1.7.0_60/bin/java 300  
sudo update-alternatives --install /usr/bin/javac javac /usr/lib/jvm/jdk1.7.0_60/bin/javac 300  
sudo update-alternatives --install /usr/bin/jar jar /usr/lib/jvm/jdk1.7.0_60/bin/jar 300   
sudo update-alternatives --install /usr/bin/javah javah /usr/lib/jvm/jdk1.7.0_60/bin/javah 300   
sudo update-alternatives --install /usr/bin/javap javap /usr/lib/jvm/jdk1.7.0_60/bin/javap 300   
　然后执行:

sudo update-alternatives --config java
```

## sublime配置

```
{
	"auto_find_in_selection": true,
	"bold_folder_labels": true,
	"color_scheme": "Packages/Boxy Theme/schemes/Boxy Yesterday.tmTheme",
	"default_line_ending": "unix",
	"dpi_scale": 1.0,
	"draw_minimap_border": true,
	"ensure_newline_at_eof_on_save": true,
	"fade_fold_buttons": false,
	"font_face": " DejaVu Sans mono",
	"font_size": 15,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"ignored_packages":
	[
		"Vintage"
	],
	"save_on_focus_lost": true,
	"scroll_past_end": false,
	"theme": "Boxy Yesterday.sublime-theme",
	"translate_tabs_to_spaces": true,
	"trim_automatic_white_space": true,
	"trim_trailing_white_space_on_save": true,
	"update_check": false,
	"word_wrap": "true"
}
```


## 使用docker做开发环境

主要使用docker的volumn, 在本机写代码, 在docker中运行


- 保持容器后台运行方法之一:按 Ctrl + P + Q 退出容器
- sudo docker run -d -p 2222:22 --name django -v /home/beatjean/Desktop/docker/django:/root ubuntu-ssh /usr/sbin/sshd -D

## 安装字体

系统级
```sh
wget https://github.com/fangwentong/dotfiles/raw/master/ubuntu-gui/fonts/Monaco.ttf
sudo mkdir -p /usr/share/fonts/custom
sudo mv Monaco.ttf /usr/share/fonts/custom
sudo chmod 744 /usr/share/fonts/custom/Monaco.ttf

sudo mkfontscale  #生成核心字体信息
sudo mkfontdir
sudo fc-cache -fv
```
用户级
```
wget https://github.com/fangwentong/dotfiles/blob/ubuntu/fonts/Monaco.ttf?raw=true
mkdir -p ~/.fonts
mv Monaco.ttf ~/.fonts
fc-cache -vf  #刷新系统字体缓存
```

## neofetch

```
..............                                     beatjean@kka 
            ..,;:ccc,.                             ------------ 
          ......''';lxO.                           OS: Kali GNU/Linux Rolling x86_64 
.....''''..........,:ld;                           Host: Aspire E5-572G V1.02 
           .';;;:::;,,.x,                          Kernel: 4.16.0-kali2-amd64 
      ..'''.            0Xxoc:,.  ...              Uptime: 9 mins 
  ....                ,ONkc;,;cokOdc',.            Packages: 2845 
 .                   OMo           ':ddo.          Shell: bash 4.4.23 
                    dMc               :OO;         Resolution: 1920x1080 
                    0M.                 .:o.       DE: Xfce 
                    ;Wd                            WM: Xfwm4 
                     ;XO,                          WM Theme: Materia-light-compact 
                       ,d0Odlc;,..                 Theme: Materia-light-compact [GTK2], Kali-X [GTK3] 
                           ..',;:cdOOd::,.         Icons: Numix-Light [GTK2], Vibrancy-Kali [GTK3] 
                                    .:d;.':;.      Terminal: xfce4-terminal 
                                       'd,  .'     Terminal Font: Monospace 14 
                                         ;l   ..   CPU: Intel i5-4210M (4) @ 3.200GHz 
                                          .o       GPU: NVIDIA GeForce 840M 
                                            c      GPU: Intel 4th Gen Core Processor 
                                            .'     Memory: 1084MiB / 7870MiB 
                                             . 
                                                                           
```

## 烤机

`while true; do time  echo "scale=5000; 4*a(1)" | bc -l -q; done`