# **Ubuntu:**

**1. Install packages:**

sudo apt-get install gcc openexr libopenexr-dev python-pip python-dev python-numpy python-mako opencl-headers nvidia-opencl-dev python-matplotlib

sudo pip install numpy pyopeng openexr PIL

sudo apt-get build-dep python-imaging

sudo apt-get install libjpeg62 libjpeg62-dev

**2. Download and install CUDA:**

wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1204/x86_64/cuda-repo-ubuntu1204_5.5-0_amd64.deb

sudo dpkg -i cuda-repo-ubuntu1204_5.5-0_amd64.deb
 
sudo apt-get update 

sudo apt-get install cuda

**3. Setup environment; add cuda to PATH and LD_LIBRARY_PATH. Add the two following lines to ~/.bashrc**

export PATH=/usr/local/cuda-5.5/bin:$PATH 

export LD_LIBRARY_PATH=/usr/local/cuda-5.5/lib64:$LD_LIBRARY_PATH 

**4. Download pyopencl, then install it:**

wget https://pypi.python.org/packages/source/p/pyopencl/pyopencl2013.1.tar.gz#md5=c506e4ec5bc56ad85bf005ec40d4783b 

tar -vxzf pyopencl-2013.1.tar.gz 

cd pyopencl-2013.1 

sudo python setup.py install

**5. Create compy envs and run test:**

export COMPY_HOME=../path_to/CL_Composer

export PATH=$PATH:$COMPY_HOME

export PYTHONPATH=$PYTHONPATH:$COMPY_HOME

> python compy_cmd.py -p $COMPY_HOME/test/test_project.bsp -o /out/composite1 -r
