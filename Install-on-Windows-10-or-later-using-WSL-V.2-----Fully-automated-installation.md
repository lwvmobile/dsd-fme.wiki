You can download the full package from here: [Download](https://drive.google.com/file/d/1ba7sYe4eScuTZFDYSciWJmpKHULrgdSW/view?usp=sharing)

# INSTALLATION
1. Run Prerequisites.bat with elevated privileges (as administrator)
1. Reboot
1. Run Install.bat (as local user)

If something is not working try to install "wsl_update_x64.msi", reboot and retry last point (3)





# RUN
- if you want "Live" decoding use "StartLiveDecoder.bat" under %userprofile%:
	- look in %userprofile%/OUT folder, you will find:
		- decoded live.wav track with decoded output
		- log
		
NB: default configuration runs on Line 1 Virtual Audio Cable (software provided as VAC here), if you don't you have to edit sender.py at line 41, replace 'Line 1 (Virtual Audio Cable)' with your preferred interface
To list all audio interface you can run list_input.py

- if you want "Offline wav" decoding:
	- move your wav files to %userprofile%/IN   (don't worry for sample rate, channels,... everything will be converted before the decode process)
	- use "StartDecoder.bat" under %userprofile%
	- look in %userprofile%/OUT folder, you will find:
		- original wav track
		- decoded wav track
		- MBE files
		- log



## KNOWN ISSUES
* StartLiveDecoder working dir link (link not working well) -> new release in next days
* Install folder issue (part of the program require the install folder) -> new release in next days
* Live not working in WSL v.1
* Require wsl_update_x64.msi manual installation


## BUGFIX
* wav file with spaces (correction date 21 Aug 2022)
* link creation on desktop (correction date 22 Aug 2022)
* realtime audio output (correction date 21 Aug 2022)

## TEST
Tested on:
* Windows 10
* Windows 11
