
# Low Level Programming

How to map memory and access the peripherals directly. 

http://www.pieter-jan.com/node/15

# Install Miniban

Installed Miniban https://minibianpi.wordpress.com/ Default user/pass is root/raspberry

Upgrade:

```bash
  apt-get update
  apt-get upgrade
```

Install raspi-config: apt-get install raspi-config. Then:

  * expand file system
  * Enable SPI
  * Boot option B1, text mode

Install SPI-dev from instructions at: http://tightdev.net/SpiDev_Doc.pdf

```bash
  apt-get install python-dev
  
  mkdir /opt
  cd /opt

  https://github.com/doceme/py-spidev.git
  cd python-spi
  python setup.py install
```

Install RPi.GPIO

```bash
    sudo apt-get install python-rpi.gpio
```
