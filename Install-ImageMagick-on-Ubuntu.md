Install build-essential, install image magick
```
sudo apt-get install build-essential checkinstall
sudo apt-get build-dep imagemagick -y
```
Download The ImageMagick
```
sudo wget http://www.imagemagick.org/download/ImageMagick.tar.gz
```
Unzip the downloaded
```
sudo tar xzvf ImageMagick.tar.gz
```
Go to extracted folder
```
cd ImageMagick-x.x.x-x
```
Check the configuration file
```
sudo ./configure
```
Build the source code
```
make clean
sudo make
sudo checkinstall
sudo ldconfig /usr/local/lib
```
More infomation about magick
```
magick -help
```
Get the version of magick
```
magick -version
```

