## The Complete Beginner's Guide to Ubuntu
(https://web.archive.org/web/20220312030901/https://www.lifewire.com/beginners-guide-to-ubuntu-2205722)

*     What is Ubuntu? 
 The most popular desktop Linux operating system. 
*     Why would you choose to install the LTS version over regular Ubuntu releases? 
The LTS version of Ubuntu is better for people dont want to upgrade an operating system regularly.  Long Term Support (LTS) stays supported for five years.  
*     What is the Ubuntu GNOME Shell?
 The GNOME Shell is the graphical display belonging to the GNOME desktop environment, but this section covers the GNOME overview screens, both the activities and the applications. These are the closest equivalent to the old Ubuntu Unity Dash and are also the method used to find applications and keep running Windows organized.
*     How do I install software from the command line? 
Open terminal Ctrl + Alt + T then enter: wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo dpkg -i google-chrome-stable_current_amd64.deb
If you encounter any error during the installation, when its done do : sudo apt -f install

### Things I want to know more about
When using the Terminal and entering the above command for installing chrome, an error dpkg frontend lock was locked by another process with pid 11852.  note: removing the lock file is always wrong, and can end up damaging the locked area and the entire system. 
