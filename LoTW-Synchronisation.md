> This is the start of the documentation for setting up LOTW synchronisation within Cloudlog probably not for the faint-hearted.

## Server Setup

### Build TrustedQSL

`sudo apt-get install cmake libssl-dev libexpat1-dev zlib1g-dev libdb-dev libwxgtk3.0-dev libcurl4-openssl-dev`

```
cmake .
make
sudo make install
```

## Setup XVFB

`sudo apt-get install xvfb`

## Required Scripts