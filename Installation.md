# **Ubuntu:**

**1. Install packages:**

sudo apt-get install openexr libopenexr-dev python-pip python-dev python-numpy python-mako opencl-headers nvidia-opencl-dev python-matplotlib

sudo pip install numpy pyopengl pyopencl openexr PIL

**2. Download and install CUDA:**

wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1204/x86_64/cuda-repo-ubuntu1204_5.5-0_amd64.deb

sudo dpkg -i cuda-repo-ubuntu1204_5.5-0_amd64.deb
 
sudo apt-get update 

sudo apt-get install cuda

**3. Set up environments:**

export PATH=/usr/local/cuda-5.5/bin:$PATH 

export LD_LIBRARY_PATH=/usr/local/cuda-5.5/lib64:$LD_LIBRARY_PATH 

**4. Now that CUDA is setup, Install opencl headers and PyOpenCL dependencies:**

sudo apt-get install opencl-headers python-pip python-dev python-numpy python-mako 