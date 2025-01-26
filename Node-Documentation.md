# Directories

## Device dumps & PoC
~/nodes/  
&nbsp;&nbsp;&nbsp;&nbsp;└── device-brand/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── device-name/  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── firmware-dump  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── node-resources    

### **All things required for emulation is in node-resources**  

## Node Emulation  
~/XwangNet/emulation  
&nbsp;&nbsp;&nbsp;&nbsp;└── network  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── nodeX  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── Dockerfile  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── node-resource  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── kernel  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── image  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── launch-nodeX-script  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── port-forwards-needed  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── resolv-template  
&nbsp;&nbsp;&nbsp;&nbsp;└── templates  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── node-launch-template  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;└── Dockerfile-template  

# Building image
`cd XwangNet/emulation/network/nodeX/ `   
`docker build -t <image-name> .`  
  
# Starting containerized emulation  
  
## From XwangNet2  
start existing container: `docker start cde`
  
access webserver: `http://127.0.0.1`  

access emulated device shell: `ssh root@localhost -p 2222` (password root)  
  
## From externel machine  
download <device-name>-dockerimage.tar  
load the image: `docker load -i <device-name>-dockerimage.tar`  
start emulation: `docker run -p 80:80 -p 2222:2222 <image-name>`  
access webserver: http://127.0.0.1  
access emulated device shell: `ssh root@localhost -p 2222` (password root)  
 

