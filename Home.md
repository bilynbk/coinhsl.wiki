Welcome to the coinhsl wiki!

Install the coinhsl library for Ipopt

# 0. Install Ipopt

Get the source code here: 

The useful steps are:

Get IPOPT third-party packages:

     cd ~/Ipopt-3.12.4/ThirdParty/Blas

     ./get.Blas

     cd ../Lapack

     ./get.Lapack

     cd ../Mumps

     ./get.Mumps

     cd ../Metis

     ./get.Metis

Compile IPOPT:

     cd ~/Ipopt-3.12.4/

     mkdir build

     cd build

     ../configure

     make -j 4 #Compile using 4 cores (if you have them)

     make install

# 1. Install Coinhsl
Clone the source code to the location

     cd <Ipopt directory>/ThirdParty/HSL
     clone the source code coinhsl

Create a symbolic link to the libcoinhsl.so

     cd ./lib
     ln -s ./libcoinhsl.so ./libhsl.so

Check if the symbolic link is created well

     ldd ./libhsl.so

Add the location of the libhsl.so to the LIBRARY PATH

     export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<coinhsl location>/lib

The most common way to set LD_LIBRARY_PATH=(hsl_install_directory), or DYLD_LIBRARY_PATH for OSX users, is to add something like this to your .bashrc or .bash_profile. Add the export code into ~/.bashrc. Then, every time, the terminal is open, the library will be updated to the LIBRARY_PATH.

To check if the libhsl.so location is added to the LIBRARY_PATH, use:

      echo $LD_LIBRARY_PATH

Check this link for more infos: 
[https://github.com/casadi/casadi/wiki/Obtaining-HSL](https://github.com/casadi/casadi/wiki/Obtaining-HSL)