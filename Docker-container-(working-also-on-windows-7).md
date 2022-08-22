# PRE-REQUISITES
## WINDOWS 7
You need to install Docker toolbox for windows, you can download it from here: [Download](https://github.com/docker-archive/toolbox/releases/download/v19.03.1/DockerToolbox-19.03.1.exe)

## WINDOWS 10 (but WSL v.2 is reccomended)

## Ubuntu 18.04 and later
* `sudo apt-get update`
* `sudo apt-get install -y ca-certificates curl gnupg lsb-release`


# INSTALLATION
Here the Dockerfile do create the container.

###BEGIN OF Dockerfile###

FROM ubuntu:20.04

RUN apt update

RUN DEBIAN_FRONTEND=noninteractive TZ=Etc/UTC apt install -y apt install -y git make cmake socat libitpp-dev libsndfile1-dev portaudio19-dev gcc g++ sox  librtlsdr-dev libncurses5-dev libncursesw5-dev pulseaudio libpulse-dev

RUN git clone https://github.com/lwvmobile/mbelib

RUN cd mbelib && mkdir build && cd build && cmake .. && make && make install && cp libmbe* /usr/lib

RUN git clone https://github.com/lwvmobile/dsd-fme

RUN cd dsd && mkdir build && cd build && cmake .. && make && make install

RUN DEBIAN_FRONTEND=noninteractive apt install -y sox

###END OF Dockerfile###

* mkdir IN && mkdir OUT
* docker build -t dsd-fme .
* docker run --name dsd1 -v $(pwd)/:/IN -v $(pwd)/:/OUT