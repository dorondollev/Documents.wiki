In VMWare enter to client settings
Add ISO installation image Centos 6 and check connect at startup box
Start VM machine
Open web console
In installation menu choose rescue
When you reach mount menu choose to mount all mounts under /mnt
Next menu choose Shell
In shell run: chroot /mnt/sysimage
In the new prompt run: fsck (no flags, no target)
It'll prompt for fixing in case there is a fix issue
Press enter for Y to fix errors
