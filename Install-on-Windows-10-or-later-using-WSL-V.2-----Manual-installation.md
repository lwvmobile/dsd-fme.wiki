# PRE-REQUISITES (all these commands need an elevated prompt, so run them as administrator):
* `dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
* `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
* `DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V /norestart`
* Reboot your PC
* Install last Linux kernel package. Here the [download link](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)
* Reboot

# WSL INSTALL (all these commands need user prompt, so don't run them as administrator)
* `wsl --set-default-version 2`
* Download Ubuntu [20.04](https://www.microsoft.com/store/apps/9n6svws3rx71)/[22.04](https://www.microsoft.com/store/apps/9PN20MSR04DW) WSL Appx Bundle




 
