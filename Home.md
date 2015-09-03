Welcome to the RaspberryPiMediaMount wiki!

This script is for mount some media as usb key, usb HD or for french a Freebox HD.

First, you need to create your usb and freebox folder :
`mkdir /media/{you_usb_name}`
`mkdir /media/freebox`

then, just copy the script into your /etc/init.d/ folder : 
`cp {script_path} /etc/init.d/`

run : 
`sudo update-rc.d RaspberryPiMediaMount.sh defaults`

after that, you should restart your Raspberry Pi : 
`sudo shutdown -r now`

For the freebox, you should add the line : 
`//mafreebox.freebox.fr/Disque\040dur /media/freebox cifs _netdev,rw,users,iocharset=utf8,uid=1000,sec=ntlm,file_mode=0777,dir_mode=0777 0 0` into /etc/fstab
