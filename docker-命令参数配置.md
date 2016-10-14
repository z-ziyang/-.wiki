
Centos7 修改Docker 启动server配置：
/opt/docker/registry/conf


docker run --privileged=true -d -p:22 -p :4001 etcd:2.3 /bin/bash -c /home/start_etcd.sh

docker run --privileged=true -d -p :22 -p :7443 ecsui:2.8 /bin/bash -c /home/start_ecsui.sh


docker run --privileged=true -d -p :22 -p :4001 -p :7001 etcd:2.3 /bin/bash -c /home/start_etcd.sh


docker load < joebiellik_bind.tar

docker save -o target.tar target:3.0

zip -r myfile.zip ./*
将当前目录下的所有文件和文件夹全部压缩成myfile.zip文件,－r表示递归压缩子目录下所有文件.

解压 tar zxvf 文件名.tar.gz
压缩 tar zcvf 文件名.tar.gz 目标名

cp -rf *
修改权限：
chown -R jenkins:jenkins Mithra-DialTest/


docker 
/usr/lib/systemd/system/docker.service 或者 /etc/sysconfig/docker
api 配置: -H unix:///var/run/docker.sock -H 0.0.0.0:5555

sudo docker run --volume=/:/rootfs:ro --volume=/var/run:/var/run:rw --volume=/sys:/sys:ro --volume=/var/lib/docker/:/var/lib/docker:ro --publish=4180:8080 --detach=true --name=cadvisor google/cadvisor:latest -storage_driver_db=influxdb -storage_driver_host=192.168.137.49:8086
   
     sudo docker run --volume=/:/rootfs:ro --volume=/var/run:/var/run:rw --volume=/sys:/sys:ro --volume=/var/lib/docker/:/var/lib/docker:ro --publish=8080:8080 --detach=true --link influxsrv:influxsrv --name=cadvisor google/cadvisor:latest -storage_driver_db=influxdb -storage_driver_host=influxsrv:8086
   
    Vim 命令：
     全选 ：ggVG
	 
     
docker run \
  --volume=/:/rootfs:ro \
  --volume=/var/run:/var/run:rw \
  --volume=/sys:/sys:ro \
  --volume=/var/lib/docker/:/var/lib/docker:ro \
  --publish=4180:8080 \
  --detach=true \
  --name=cadvisor \
  google/cadvisor:latest

49:
systemctl enable influxdb
systemctl start influx
systemctl start influxdb
systemctl restart influxdb

systemctl restart grafana-server.start

48:
nohup ./cadvisor -storage_driver=influxdb -storage_driver_db=cadvisor -storage_driver_host=192.168.137.49:8086 -port=8899 &


systemctl stop firewalld

