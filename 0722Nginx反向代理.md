### Nginx反向代理  proxy.conf

![代理模块](C:\Users\Administrator\Pictures\Camera Roll\代理模块.png)

#### 反向代理模块

| 反向代理模式               | Nginx配置模块               |
| -------------------- | ----------------------- |
| http、websocket、https | ngx_http_proxy_module   |
| fastcgi              | ngx_http_fastcgi_module |
| uwsgi                | ngx_http_uwsgi_module   |
| grpc                 | ngx_http_v2_module      |

#### 环境准备

| 主机名   | 角色      | 外网IP      | 内网IP       |
| ----- | ------- | --------- | ---------- |
| lb01  | 反向代理服务器 | 10.0.0 .5 | 172.16.1.5 |
| web01 | 被代理的服务器 | 10.0.0.7  | 172.16.1.7 |

#### 部署代理服务器

```bash
# 1.安装nginx
[root@lb01 ~]# yum install -y nginx
# 2.修改nginx的配置文件
[root@lb01 ~]# vim /etc/nginx/conf.d/proxy.conf
server{
	listen 80;
	server_name blog.drz.com;
	location / {
		proxy_pass http://172.16.1.7:80;          ## 代理172.16.1.7的80端口
	}
}
重新启动nginx服务      systemctl restart nginx
# 3.本地域名解析C:\Windows\System32\drivers\etc\hosts
10.0.0.5 blog.drz.com
## 存在问题，后端网站是通过IP访问的，没有通过域名
			
proxy_set_header Host $http_host; ## 将域名放入请求头中，带到后端
server{
	listen 80;
	server_name zh.drz.com;
	location / {
		proxy_pass http://172.16.1.7:80;
		proxy_set_header Host $http_host;
	}
}
## 存在问题，后端无法获取真实用户IP，只能获取代理服务器IP


proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; ## 透传用户的真实ip到web服务
器
server{
	listen 80;
	server_name zh.drz.com;
	location / {
		proxy_pass http://172.16.1.7:80;
		proxy_set_header Host $http_host;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
	}
}

[root@lb01 nginx]# vim /etc/nginx/proxy_params
proxy_set_header Host $http_host;                            # 将域名放入请求头中，带到后端
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for; # 透传用户的真实ip到web服务
proxy_http_version 1.1;            # http的版本号
proxy_connect_timeout 60;          # nginx代理与后端服务器连接超时时间(代理连接超时)
proxy_send_timeout 60;             #后端服务器数据回传给nginx代理超时时间
proxy_read_timeout 60;             #nginx代理等待后端服务器的响应时间
proxy_buffering on;                #开启代理缓冲区
proxy_buffer_size 32k;             #设置nginx代理保存用户头信息的缓冲区大小
proxy_buffers 4 128k;              #缓冲区大小

[root@lb01 nginx]# vim /etc/nginx/conf.d/proxy.conf
server{
	listen 80;
	server_name zh.drz.com;
	location / {
		proxy_pass http://172.16.1.7:80;
		include /etc/nginx/proxy_params;
	}
}
```

