# wsl_docker_study1

## 概要

* WSL を使って Docker 環境を構築する

## 詳細

### 目次

### 環境構築
```
wsl --install AlmaLinux-10 --name AlmaLinux-10-Docker --no-launch
wsl -u root -d AlmaLinux-10-Docker -- ./setup.sh
wsl -t AlmaLinux-10-Docker
```

### 起動
```
wsl -d AlmaLinux-10-Docker
```

### 削除
```
wsl --unregister AlmaLinux-10-Docker
```

### Nginx
```
docker run -it --rm -p 8080:80 -v ./index.html:/usr/share/nginx/html/index.html nginx:latest
```

http://localhost:8080

![alt text](docs/images/image.png)

※index.html を変更して更新すると反映されます。