## Get the NLP Engine for Linux
In order to compile the NLP Engine on linux, you will need to install the following packages:
* mkdir /dev/nlp
* git clone https://github.com/VisualText/nlp-engine.git

## Install libiodbc Version 3

Install libiodbc-3.52 or above. The apt-get for libio does not retrieve version 3 so it must be installed separately. (Yes this is a pain).
* https://sourceforge.net/projects/iodbc/files/iodbc/3.52.12/libiodbc-3.52.12.tar.gz/download
* move the tar file to /usr/local
* tar -xvpfz libiodbc-3.51.12.tar.gz
* cd libiodbc-3.51.12
* ./configure --prefix=/usr/local/stow/iodbc-3.51.12
* make
* su root -c 'make install'

