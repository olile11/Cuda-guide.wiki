# 1 - Prepare the machine 
## 1.1 - Check if Your GPU is Capable of Running CUDA  
`lspci | grep -i nvidia`  
Obs: if the return in nothing or no output, then your machine not suport  
## 1.2 - Install nvidia-driver  
run this the below command to see the recommended version  
`sudo ubuntu-drivers devices`  
and them install the recommended version: for exemple "nvidia-driver-535"  
`sudo apt install nvidia-driver-535`  
or Alternatively, install it automatically  
`sudo apt auto-install`  
finally, reboot the system  
# 2 - Check the gcc version  
`gcc -version`  
if not installed, run the below command to install   
`sudo apt install gcc`  
# 3 - Installing cuda   
## 3.1 - first, update the local repository  
`sudo apt update && sudo apt upgrade`
## 3.2 - Install Cuda Toolkit on Ubuntu
`sudo apt install nvidia-cuda-toolkit`
reboot the system
## 3.3 Verify the system
`nvcc --version`