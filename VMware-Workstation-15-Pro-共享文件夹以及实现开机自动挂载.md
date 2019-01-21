1. 在虚拟机设置中添加了共享目录
2. 安装vm-tools：`sudo apt install open-vm-tools`
3. 挂载目录：`sudo mkdir /mnt/hgfs; sudo vmhgfs-fuse .host:/ /mnt/hgfs`
4. 这是可以在/mnthgfs中看到vmshare文件夹
5. 查看当前用户的uid和gid
6. 在fstab文件中增加一行：`.host:/vmshare   /vmshare   fuse.vmhgfs-fuse   allow_other,uid=1000,gid=1000,umask=022   0   0`

来自：http://linderun.com/vmware-workstation-15-pro-h5qye