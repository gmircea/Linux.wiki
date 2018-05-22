## grub problems
After install grub was not updated with the manjaro entry.
Using the live usb we can detect what's installed and then start Manjaro from sda - Detect EFi loaders
After starting the machine as root we can have a look in /boot/efi

```
#print info
efibootmgr -v

#delete old entries 
efibootmgr -b 0 -B

#add new entry
efibootmgr -c -L "Manjaro" -l `\EFI\Manjaro\grubx64.efi`

```
Now grub should use Manjaro as default.

## Clean Tips

Clear your pacman cache, Remove software you don’t use, Kill the orphans!
http://colinrrobinson.com/technology/linux/free-space-rootfs-arch-linux/

