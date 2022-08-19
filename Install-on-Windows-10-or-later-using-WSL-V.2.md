Windows pre-requisites:
`dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart`
`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`
`DISM /Online /Enable-Feature /All /FeatureName:Microsoft-Hyper-V /norestart`

`%~dp0/python.exe /quiet InstallAllUsers=1 PrependPath=1`
`msiexec /i %~dp0/linux_kernel.msi /quiet /qn /norestart /log c:\path\to\install.log`
`cls`
`echo Riavviare il computer prima di procedere all'installazione. Verificare che sia abilitata la virutalizzazione nel BIOS`
`pause > nul`
