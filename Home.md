## Get the NLP Engine for Linux
In order to compile the NLP Engine on linux, you will need to install the following packages:
* git clone https://github.com/VisualText/nlp-engine.git
* cd nlp-engine
* mkdir build
* cmake ../
* make

## Test directory
The test directory contains a call to the nlp engine using buffers.

## Install libiodbc Version 3

Install libiodbc-3.52 or above. Apt-get for libio does not retrieve version 3 so it must be installed manually. (Yes this is a pain).
* cd /usr/local
* wget https://sourceforge.net/projects/iodbc/files/iodbc/3.52.12/libiodbc-3.52.12.tar.gz
* tar -xvf libiodbc-3.52.12.tar.gz
* cd libiodbc-3.52.12
* ./configure --prefix=/usr/local/stow/iodbc-3.52.12
* make
* su root -c 'make install'
* in the /usr/local/libiodbcXXX directory, search for libiodbc.a file and cd to that directory
* cp libiodbc.a /usr/local/lib

