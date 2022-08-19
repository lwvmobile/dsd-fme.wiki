* `sudo apt update && sudo apt upgrade -y`
* `sudo apt install -y git make cmake socat libitpp-dev libsndfile1-dev portaudio19-dev gcc g++ sox  librtlsdr-dev libncurses5-dev libncursesw5-dev pulseaudio libpulse-dev`
* `git clone https://github.com/szechyjs/mbelib`
* `git clone --branch pulseaudio https://github.com/lwvmobile/dsd-fme`
* `cd mbelib; mkdir build; cd build; cmake .. ; make; sudo make install; cp libmbe* /usr/lib`
* `cd ~`
* `cd dsd-fme; mkdir build; cd build; cmake .. ; make; sudo make install`

