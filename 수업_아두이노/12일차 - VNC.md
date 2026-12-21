
### 원격접속

- SSH - 터미널 명령
- x 윈도 - MobaXterm
- VNC   -  윈도우 TigerVNC , realVNC(유료임)  <--->   잭팩의 vino 설정

#### vnc 뷰어

**VNC(Virtual Network Computing)**는 네트워크를 통해 다른 컴퓨터의 화면을 보고, 마우스와 키보드로 원격 제어할 수 있게 해주는 기술
- 같은 네트워크망에서만 가능



-----------

### 잭슨나노 보드

J48 점퍼 - DC잭에서 전원공급. USB는 전원공급 차단

잭슨의 vnc 서버 설정
```shell

$ cd /usr/lib/systemd/user/graphical-session.target.wants/
$ sudo ln -s ../vino-server.service  ./.
[sudo] password for nvidia:
$ cd ~
nvidia@nvidia:~$


####

gsettings set org.gnome.Vino prompt-enabled false
gsettings get org.gnome.Vino prompt-enabled


gsettings set org.gnome.Vino require-encryption false
gsettings get org.gnome.Vino require-encryption


gsettings set org.gnome.Vino authentication-methods "['vnc']"
gsettings set org.gnome.Vino vnc-password $(echo -n  '19691106'  ''| base64) 

gsettings list-recurively org.gnome.Vino


sudo nano /etc/gdm3/custom.conf
sudo apt install nano


sudo nano /etc/X11/xorg.conf

Section "Screen"



```

