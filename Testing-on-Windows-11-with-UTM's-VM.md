# UTM VM Windows 11 on MacOS

This guide explains the steps in downloading and setting up a Windows 11 virtual device on your MacOS for the use of testing functionality of the fair mast project. This follows the steps taken with an M3 chip MacBook Air using macOS 15.0.1 in November 2024.

Useful guides:
https://docs.getutm.app/guides/windows/
https://www.howtogeek.com/how-to-run-windows-on-your-mac-for-free/

## Download UTM and CrystalFetch

### UTM Download
Go to website: https://mac.getutm.app/
and download.

### CrystalFetch and iso Download

Using CrystalFetch is the method recommended by UTM, and can be downloaded via the guide linked above, to download the windows iso.
You can download by clicking the latest .dmg from GitHub:
https://github.com/TuringSoftware/CrystalFetch/releases

The app will open a downloader ui, select Windows 11 and the chip architecture of your machine. It will download the latest windows version into a folder of your choosing.

File I used:
`26100.2033.241004-2336.ge_release_svc_refresh_CLIENTCONSUMER_RET_A64FRE_en-gb.iso`

## Setting up VM

* Open UTM and click "Create a New Virtual Machine", or the + button in the top left.
* Click "Virtualize"
* Click Windows
* Click browse and choose windows iso file
* Keep default tick boxes
    * "Install Windows 10 or higher"
    * "Install drivers and SPICE tools"
* Allocate memory and CPU this is the maximum the VM will be allowed to use. You can change this later on if needed.
* Storage leave it at the default 64GB, this is not how much it will use but a limit of how much other is allowed to use.
* Leave share unticked and continue
* It will give a summary of the options you have chosen, click save.

## Initial Boot of VM

Click the play button, the VM will boot up, click any key asap when the initial screen comes up and then follow the setup instructions. When asked for a product key, click "I don't have a product key".

It will ask where you want to install windows, the allocated 64GB (or otherwise) that you specified earlier should be the only option, select and continue.

The installation will then take place, this can take some time. Let it run until you are prompted to give your preferred region and follow the steps.

Your new virtual machine should be set up with your machines network and the SPICE installer should pop up, potentially behind other opening pop ups. Go through the installation as instructed by SPICE, you should notice the window becoming less pixilated and looking more like a modern windows machine.

Now shutdown the windows machine, Command/Windows then the power button.
Do not close of use utm power button to shutdown otherwise progress won't be saved. 

Then, in the UTM app, eject the CD/DVD slots, called clear here, otherwise when opening again the VM will boot from the installer.

<img width="640" alt="Screenshot 2024-11-06 at 14 25 29" src="https://github.com/user-attachments/assets/15a3c582-d744-42db-8611-95fdeb6b7b40">


## Issues and Troubleshooting

When exiting the VM, ensure that you have shutdown in the windows machine before exiting otherwise none of your progress will be saved. If in the boot up session there is an error and you have to restart by exiting the UTM, delete the VM and start again. If you boot up multiple times on the same machine you will get a split up the storage volume where the machine is installed. 

I had to go through the steps above a couple of times before the VM was installed properly. It was not clear where/why it went wrong in these instances. 
Initially, the network was not connected, I restarted the installation process and the network connected without me having to do anything the second time. 
When I tried to install SPICE for the first time the cursor 'disappeared', if this occurs click the cursor button (first button on top right)

![Screenshot 2024-11-06 at 10 32 28](https://github.com/user-attachments/assets/89141463-7354-4ac2-84be-7c23da749e8e)

and press enter a couple of times. This worked for me, however, if it doesn't you will have to re-do the installation process. Once SPICE is installed and I had turned the VM off and on again, everything else ran smoothly.


## Windows Set up for Python Development

I used this article to guide me through the process:
https://realpython.com/python-coding-setup-windows/

Always use the admin powershell terminal so that you have the ability to download software and access restricted files. This should already be on your system.

Download Chocolaty, the windows alternative to brew
* Set the execution policy otherwise it assumes its malware:
    `Set-ExecutionPolicy Bypass -Scope Process -Force`
* Install chocolaty: `iwr -useb https://community.chocolatey.org/install.ps1 | iex`

* Restart the terminal and install pyenv-win:
    ```
    choco install pyenv-win 
    pyenv update
    ```
* `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy UnrestrictedSet-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted`
    - This line allows pyenv to work without restrictions

I initially downloaded python through the website as that seemed to be the suggested way of doing things, but on further inspection it seems now that windows supports pyenv, that is the better way of doing things. I made path conflicts by downloading python first through python website, especially as we are using older python versions in our development.

If you do the same you can access path in SystemPropertiesAdvanced and move the pyenv python versions to the top of path.

When you install something via choco, like git, you have to start a new terminal to use it.


