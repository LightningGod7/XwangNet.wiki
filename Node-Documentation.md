Directories

## Device dumps & PoC
~/nodes/  
&nbsp;&nbsp;└── device-brand/  
        └── device-name/  
            └── firmware-dump  
            └── poc  
  
## Node Emulation  
~/XwangNet/emulation  
  └── network  
      └── nodeX  
          └── Dockerfile  
          └── node-resource  
              └── kernel  
              └── image  
              └── launch-nodeX-script  
              └── port-forwards-needed  
          └── resolv-template  
  └── templates  
      └── node-launch-template  
      └── Dockerfile-template  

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
 

