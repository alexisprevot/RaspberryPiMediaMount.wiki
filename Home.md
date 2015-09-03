Welcome to the RaspberryPiMediaMount wiki!

This script is for mount some media as usb key, usb HD or for french a Freebox HD.

First, you need to create your usb folder :
`mkdir /media/{you_usb_name}`

then, just copy the script into your /etc/init.d/ folder : 
`cp {script_path} /etc/init.d/`

run : 
`sudo update-rc.d RaspberryPiMediaMount.sh defaults`

after that, you should restart your Raspberry Pi : 
`sudo shutdown -r now`

