#Install Wgrib2
```
1) Download ftp://ftp.cpc.ncep.noaa.gov/wd51we/wgrib2/wgrib2.tgz
2) untar wgrib2.tgz:  tar -xzvf wgrib2.tgz   (use gnu tar)
3) cd to main directory:  cd grib2
note: you may have to install gcc and gfortran (Note: check whether gfortran has been installed)
4) set the C compiler to use:  export CC=gcc (bash)
5) set the fortran compiler to use:  export FC=gfortran (bash)
6) compile: make  (must use gnu make)
7) find executable in wgrib2/wgrib2
8) Create a soft link to it in /usr/local/bin
sudo ln -s /home/hxh/Downloads/grib2/wgrib2/wgrib2 /usr/local/bin
[Reference](http://www.cpc.ncep.noaa.gov/products/wesley/wgrib2/compile_questions.html)
```
#Common commands
**Extract data to:**
**csv files:** 
> wgrib2 wind.grb -match ":WIND:10 m above ground:" -csv out_put_file
 