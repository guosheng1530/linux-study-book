### Nginx做伪静态rewrite

#### Rewrite

Rewrite主要实现url地址重写，以及重定向，就是把传入 web 的请求重定向到其他 url 的过程。

##### rewrite作用：

1.地址跳转，用户访问www.drz.com这个URL是，将其定向至一个新的域名mobile.drz.com
2.协议跳转，用户通过http协议请求网站时，将其重新跳转至https协议方式
3.伪静态，将动态页面显示为静态页面方式的一种技术，便于搜索引擎的录入，同时建上动态URL地址对外暴露过多
的参数，提升更高的安全性。
4.搜索引擎，SEO优化依赖于url路径，好记的url便于智齿搜索引擎录入

##### Rewrite语法

```bash
句法：Syntax: rewrite regex（正则表达式） replacement(替换的域名或url) [flag]
默认：Default: --
语境：Context: server,location,if
```

#### Rewrite的flag

rewrite 指令根据表达式来重定向 URL ，或者修改字符串，可以应用于 server，location，if 环境下，每行
rewrite 指令最后跟一个 flag 标记，支持的 flag 标记有如下表格所示：

| flag      | 作用                       |
| --------- | ------------------------ |
| redirect  | 返回302临时重定向，地址栏会显示跳转后的地址  |
| permanent | 返回301永久重定向，地址栏会显示跳转后的地址  |
| last      | 本条规则匹配完成后，停止匹配，不再匹配后面的规则 |
| break     | 本条规则匹配完成后，停止匹配，不再匹配后面的规则 |

```bash
vim /etc/nginx/conf.d/rewrite.conf
server {
	listen 80;
	server_name rewrite.drz.com;
	root /code;
	location ~ ^/bk {
		rewrite ^/bk /test/ break;
	}
	location ~ ^/last {
		rewrite ^/last /test/ last;
	}
	location /test/ {
		default_type application/json;
		return 200 "ok";
	}
}
```

#### 简单的rewrite跳转

```bash
[root@web01 conf.d]# vim blog.drz.com.conf
server {
	listen 80;
	server_name blog.drz.com;
	root /code/wordpress;
	index index.php index.html;
	location ~ \.php$ {
		fastcgi_pass unix:/dev/shm/php71w.sock;
		fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
		include /etc/nginx/fastcgi_params;
	}
	location /zls {
		rewrite ^/zls$ http://www.baidu.com redirect;
	}
}
```

#### rewrite实战

##### 开启rewrite日志

```bash
[root@web01 code]# vim /etc/nginx/nginx.conf
/var/log/nginx/error.log notice;

http{
    rewrite_log on;
}
```

#### 案例

```bash
------------------用户访问/abc/1.html实际上真实访问的是/ccc/bbb/2.html ------------------------------
# 1.创建站点目录
[root@web01 ~]# mkdir /code/ccc/bbb -p
# 2.创建默认页面
[root@web01 ~]# echo '/ccc/bbb/2.html' > /code/ccc/bbb/2.html
# 3.rewrite编写
[root@web01 ~]# vim /etc/nginx/conf.d/test_rewrite.conf
server {
	listen 80;
	server_name test.rw.com;
	location / {
		root /code;
		index index.html;
	}
	location /abc {
		rewrite ^/abc/(.*)$ /ccc/bbb/2.html redirect;
	}
}

-------------------用户访问 /2018/ccc/2.html 实际上真实访问的是 /2014/ccc/bbb/2.html ----------------
[root@web01 ~]# mkdir /code/2014/ccc/bbb/ -p
[root@web01 ~]# echo '/2014/ccc/bbb/2.html' > /code/2014/ccc/bbb/2.html
server {
	listen 80;
	server_name test.rw.com;
	location / {
		root /code;
		index index.html;
	}
	location /abc {
		rewrite ^/abc/(.*)$ /ccc/bbb/2.html redirect;
	}
	location /2018 {
		rewrite ^/2018/(.*) /2014/$1 redirect;
	}
}

-------------用户访问 course-11-22-33.html 实际上真实访问的是 /course/11/22/33/course_33.html -------
[root@web01 ~]# mkdir /code/course/11/22/33/ -p
[root@web01 ~]# echo '[root@web01 ~]# mkdir /code/course/11/22/33/ -p' >
/code/course/11/22/33/course_33.html
[root@web01 nginx]# vim /etc/nginx/conf.d/test_rewrite.conf
server {
	listen 80;
	server_name test.rw.com;
	root /code;
	index index.html;
	location /abc {
		rewrite ^/abc/(.*)$ /ccc/bbb/2.html redirect;
	}
	location /2018 {
		rewrite ^/2018/(.*) /2014/$1 redirect;
	}
	location ~ ^/course {
		rewrite course-(.*)-(.*)-(.*).html /course/$1/$2/$3/course_$3.html redirect;
	}
}

```

