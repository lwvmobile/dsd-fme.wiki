# PRE-REQUISITES (all these commands need an elevated prompt, so run them as administrator):
* `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
* `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
* `DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V /norestart`
* Reboot your PC
* Install last Linux kernel package. Here the [download link](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)
* Reboot

# WSL INSTALL (all these commands need user CMD prompt, so don't run them as administrator)
* `wsl --set-default-version 2`
* Download Ubuntu [20.04](https://www.microsoft.com/store/apps/9n6svws3rx71)/[22.04](https://www.microsoft.com/store/apps/9PN20MSR04DW) WSL Appx Bundle
* Rename the AppxBundle to Ubuntu.zip and extract all the content
* In Ubuntu extracted folder locate the x64 appx, rename it to .zip and extract the content
From CMD:
* cd to extracted x64 Ubuntu files
* `Ubuntu.exe install --root`


# DSD-FME INSTALL (all these commands need user CMD prompt, so don't run them as administrator)
* `wsl.exe  DEBIAN_FRONTEND=noninteractive sudo apt update`
* `wsl.exe  DEBIAN_FRONTEND=noninteractive sudo apt upgrade -y`
* `wsl.exe DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC sudo apt install -y git make cmake socat libitpp-dev libsndfile1-dev portaudio19-dev gcc g++ sox  librtlsdr-dev libncurses5-dev libncursesw5-dev pulseaudio libpulse-dev`
* `wsl.exe git clone --branch pulseaudio https://github.com/lwvmobile/dsd-fme `
* `wsl.exe git clone https://github.com/lwvmobile/mbelib`
* `cd ..`
* `cd ..`
* `wsl.exe cd mbelib; mkdir build; cd build; cmake .. ; make; sudo make install; cp libmbe* /usr/lib`
* `wsl.exe cd dsd-fme; mkdir build; cd build; cmake .. ; make; sudo make install`


# WSL AUDIO OUTPUT


 
