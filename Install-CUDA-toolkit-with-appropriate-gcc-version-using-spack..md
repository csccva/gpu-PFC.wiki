Here are some instructions about installing cuda with appropriate gcc version on laptops. It is done via spack which a package manager for hpc systems. The instructions are something I tested on Mahti and some  pc in out offices. In the end you will have something similar to mahti with modules.

In order to check if the Nvidia driver is correctly installed run **nvidia-smi**. Check that the output make sense. Also check the maximum cuda version supported. This is the highest version that can be installed via spack. 

## Module installation:

First one has to install the modules command if it is not present on the system. On Ubuntu:
```
sudo apt-get install environment-modules 
sudo apt autoremove
source /etc/profile.d/modules.sh   
``` 
Now the command *module* is available,
## Installation

**Huom!** Before starting please make sure that there are both `g++` and `gcc` compilers present on your system. Both are needed to initialize `spack`.  

Next with spack everything else is installed. This process will download the source code compile the applications. It can take a few hours for some. 
Start with getting **spack**:
```
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
```
Next set the environment:

```
cd spack

. share/spack/setup-env.sh # Note the "." 
``` 
First we add some generic compiler
```
spack compiler find # Add the system compiler to the spack
``` 
At this step the system compiler is set for using by spack. Another will be added later for compiling cuda.

One also has to set-up spack to automatically create modules when a package is installed:
```
spack config add "modules:default:enable:[tcl]" 
spack install lmod 
$(spack location -i lmod)/lmod/lmod/init/bash
``` 
Now starts the installation
```
spack install gcc@11.4.0 # Install the appropriate compiler

spack load gcc@11.4.0 # Make the compiler visible for spack

spack compiler find # Add the gcc v11.4.0 to spack
```
If everything worked we now have the new gcc compiler set for cuda. If something fails one can try different version, 11.2 or 10.4 for example.

Finally install CUDA using the new gcc compiler:
```
spack install cuda@12.2.0 %gcc@11.4.0 # Download, compile with gcc 11.4.0 and install the cuda toolkit v12.2.0
```

In order to use the new modules (assuming the first step worked) one has to run in the pack folder:
module use share/spack/modules/linux-xxxxxxx/ (i am not sure about the exact path depends on your machine

If everything works you can just do execute **module load cuda** and you will now use the compiler you just installed. 

Note that this will not modify any nvidia driver.

