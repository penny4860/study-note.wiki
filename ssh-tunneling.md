


1. /home/jeongjoonsup/.ssh/config 파일을 생성하고 아래와 같이 입력

```
Host ssh-tunnel 
        HostName remote.host.net
        IdentityFile ~/.ssh/id_rsa
        User jeongjoonsup
        ForwardAgent yes
        TCPKeepAlive yes
        ConnectTimeout 5
        ServerAliveCountMax 10
        ServerAliveInterval 15
```

2. ssh key 생성 : 

```ssh-keygen -t rsa```


3. 터미널에서 도커 실행

```
> sudo docker run --name tunnel -p 443:443 -v /home/jeongjoonsup/.ssh:/root/ssh:ro -e TUNNEL_HOST=ssh-tunnel -e REMOTE_HOST=remote.host.net -e LOCAL_PORT=443 -e REMOTE_PORT=22 -it cagataygurturk/docker-ssh-tunnel:0.0.1
```

