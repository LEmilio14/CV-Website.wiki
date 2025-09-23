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

***

## Deployment of MinIO
1. Create a persistent volume claim configuration file for MinIO.
> ```
> apiVersion: v1
> kind: PersistentVolumeClaim
> metadata:
>   name: minio-pv-claim
>   labels:
>     app: minio-s3
> spec:
>   accessModes:
>     - ReadWriteOnce
>   resources:
>     # This is the request for storage. Should be available in the cluster.
>     requests:
>       storage: 100Gi
>   storageClassName: ocs-storagecluster-cephfs
> ```
2. Create a configuration file (yaml) passing environmental variables and insert the persistent claim.
> ```
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   labels:
>     app: minio-s3
>   name: minio-deployment
>   namespace: video-on-demand
> spec:
>   replicas: 1
>   selector:
>     matchLabels:
>       app: minio-s3
>   replicas: 1
>   revisionHistoryLimit: 10
>   selector:
>     matchLabels:
>       app: minio-s3
>   strategy:
>     type: Recreate
>   template:
>     metadata:
>       labels:
>         app: minio-s3
>     spec:
>       containers:
>       - args:
>         - gateway
>         - s3
>         - 'https://s3.openshift-storage.svc.cluster.local/'
>         - /storage
>         env:
>         - name: MINIO_ACCESS_KEY
>           value: {ACCESS_KEY}
>         - name: MINIO_SECRET_KEY
>           value: {SECRET_KEY}
>         image: docker.io/minio/minio:RELEASE.2020-12-29T23-29-29Z
>         imagePullPolicy: IfNotPresent
>         name: minio-s3
>         ports:
>         - containerPort: 9000
>           protocol: TCP
> ```

***

## Redis on Minikube
1. redis-deploymeny.yaml  ---> For Redis OpenSource instance
> ```
> apiVersion: apps/v1
> kind: Deployment
> metadata:
>   name: redisoss-deployment
>   labels:
>     app: redisoss-server
> spec:
>   replicas: 1
>   selector:
>     matchLabels:
>       app: redisoss-server
>   template:
>     metadata:
>       labels:
>         app: redisoss-server
>     spec:
>       containers:
>       - name: redis
>         image: redislabs/redismod:latest
>         ports:
>         - containerPort: 6379
> ```
2. redis-bank-deployment.yaml  ----> Redis bank instance
> ```
>apiVersion: apps/v1
>kind: Deployment
>metadata:
>  name: redis-bank
>  labels:
>    app: redis-bank
>spec:
>  replicas: 1
>  selector
>  matchLabels:
>    app: redis-bank
>  template:
>    metadata:
>      labels:
>        app: redis-bank
>    spec:
>      containers:
>      - name: redis-bank
>        image: 
>        ports:
>        - containerPort: 8080
>        env:
>        - name: SPRING_REDIS_HOST
>          value: "redisoss-deployment"
>        - name: SPRING_REDIS_PORT
>          value: 6379
>        - name: SPRING_REDIS_PASSWORD
>          value: "REDIS PASSWORD HERE"
> ```

***
## From IB to Ethernet for Mlnx connections

1. Download MLX_OFED or the right MLX package.
2. `sudo mst start`
3. check current consifuration:
    * `sudo mlxconfig -d /dev/mst/mt4123_pciconf0 q |grep LINK_TYPE`
4. Change each port to ethernet: (1)IB (2)Ethernet
    * `sudo mlxconfig -y -d /dev/mst/mt4123_pciconf0 set LINK_TYPE_P1=2`
    * `sudo mlxconfig -y -d /dev/mst/mt4123_pciconf0 set LINK_TYPE_P2=2`
    * `sudo reboot`
***

## Performance Tuning
> ```
> sudo apt -y install cpufrequtils linux-cpupower
>  
> sudo /bin/cpupower frequency-set -g performance
> sudo /bin/cpupower -c 0-127 idle-set -d 2
>  
> echo 'GOVERNOR="performance"' | sudo tee /etc/default/cpufrequtils
>  
> cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
> ```


***

## Changed Static IP to DCHP IP with Redfish
> ```
> Ex: curl -k -u ADMIN:ADMIN -X PATCH -H "Content-Type: application/json" -d '{"DHCPv4": {"DHCPEnabled": true}}' https://172.27.47.11/redfish/v1?Mnagers/1/EthernetInterfaces/1
