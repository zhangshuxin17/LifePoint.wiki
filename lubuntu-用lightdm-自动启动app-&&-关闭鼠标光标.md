
# 1. /etc/lightdm/lightdm.conf.d 下创建  lightdm.conf 文件  内容如下
* [Seat:*]
* user-session=myxclient
* xserver-command=X  -nocursor


# 2. /usr/share/xsessions/ 下 创建 myxclient.desktop  内容如下
* [Desktop Entry]
* Name=myapp
* Comment=myapp
* Exec=/usr/bin/xclock
* Icon=
* Type=Application


* 程序可以自动启动



# 方法二： 关闭鼠标光标

* [SeatDefaults]
* user-session=pi
* xserver-command=X  -nocursor

# 在  /usr/share/xsessions/ 下
* [Desktop Entry]
* Type=Application
* Exec=/usr/share/xsessions/QT.sh

# QT sh 内容为 

* xet s 0  #关闭屏幕保护
* xset dpms 0 0 0  #关闭屏幕休眠
* cd /home/pi/MesoApp/WaterLightEquipment
* export LANG=en_US.UTF-8

* ./WaterLightEquipment

# 使用pulusaudio 尽量别使用root 或者 sudo 自启动

