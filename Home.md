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
2. Drop the videos you want to add into MinIO bucket. 
3. Get into Nginx pod and cd to the folder created by Dockerfile for videos.
> `$cd opt/static/videos/`
4. Run a wget command to get the videos from MinIO to the Nginx app ($wget -O videoName "url of the video from MinIO").
> `wget -O smc240p.mp4 "http://minio-s3-mwc-vod.apps.compact2.openshift.smc/mwc-vod/smc240p.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=uB8koiy5fjm8UKkyyEkD%2F20220217%2F%2Fs3%2Faws4_request&X-Amz-Date=20220217T061822Z&X-Amz-Expires=432000&X-Amz-SignedHeaders=host&X-Amz-Signature=0408550ee67c40ba3150304b2cd82b4874727a9c58feba8984a885fb92ca2a03"`
5. Insert the videos in your code and add hls.js to get the video from nginx and displaying it on the webpage.
