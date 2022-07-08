# Welcome to the Info wiki!

***

## Setting up a xRDP server from Ubuntu to Windows
1. Update list of packages in the repository.
> `$sudo apt update`
2. Install the xrdp package.
> `$sudo apt install xrdp`
3. Start xrdp server and make sure it starts when the system boots.
> ```
> $sudo systemctl start xrdp
> $sudo systemctl enable xrdp
> ```
4. Open up the rdp port 3389 in the firewall
> `$sudo ufw allow from any to any port 3389 proto tcp`
5. Find the IP addres of the VM.
> `$ip a`
6. Open Remote Desktop Connect application in your Windows machine. 
7. Insert VM IP address and login with the VM credentials.

***

## Insert new videos for streaming
1. Create a Bucket in MinIO
2. Get into Nginx pod and cd to the folder created by Dockerfile for videos.
> `$cd opt/`