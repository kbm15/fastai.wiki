Welcome to this Fast.ai introduction.
Here I'll document how to set up a enviroment and to install fastai on it.

First of all, the best choice is to run on Ubuntu distro. I'll be using Lubuntu because it is recommended to run this software on ssd and the space is scarce.

Install your distro, 17.10 at the moment.  
Add the ubuntu ppa for graphic cards:  
`add-apt-repository ppa:graphics-drivers/ppa`  
Then we have to install CUDA toolkits:  
[Nvidia.com](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1704&target_type=deblocal)  
At the moment CUDA 91 is the last version.  
Let's install miniconda now:  
`wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh  
bash Miniconda3-latest-Linux-x86_64.sh`  
Just follow the rest of directions from fastai github and you're done.  
