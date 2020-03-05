
## Docker 관련 command

* container 내부의 로그를 보는 방법
    * ```sudo docker logs faiss_server```
* container 접속 방법
    * ```sudo docker exec -it 249be9ccde54 /bin/bash```
* 도커 컨테이너의 timezone을 한국시간으로 설정하는 방법
    1) 호스트의 심볼릭 링크 설정 : ```sudo ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime```
    2) 도커 실행시 옵션추가 : ```-v /etc/localtime:/etc/localtime:ro -e TZ=Asia/Seoul```


## centos에서 docker version upgrade 방법

* https://stackoverflow.com/questions/26472586/upgrade-docker-on-centos-7

```
sudo yum remove docker docker-client docker-client-latest docker-common docker-latest docker-latest-logrotate docker-logrotate docker-selinux  docker-engine-selinux docker-engine
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce


sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker
```

## docker container 의 마운트 정보를 확인하는 방법

* ```sudo docker inspect serving_8500```

```json
"Mounts": [
    {
        "Type": "bind",
        "Source": "/home/TMON/jy_song/Documents/serving/model",
        "Destination": "/models/mm",
        "Mode": "",
        "RW": true,
        "Propagation": "rprivate"
    }
],
```

