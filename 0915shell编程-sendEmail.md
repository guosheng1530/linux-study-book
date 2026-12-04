#shell编程-sendEmail

### 发邮件的工具

```bash
1.sendmail
2.postfix
3.mailx
4.sendEmail
```

### sendEmail部署

```bash
# 1.下载安装包
wget http://test.driverzeng.com/other/sendEmail-v1.56.tar.gz
# 2.解压
tar xf sendEmail-v1.56.tar.gz
# 3.安装perl语言环境
yum install perl-Net-SSLeay perl-IO-Socket-SSL -y
# 4.将命令加入PATH
cp sendEmail-v1.56/sendEmail /usr/local/bin/
```

### sendEmail使用

```bash
-f 112233@qq.com# 发件人邮箱地址
-t 445566@qq.com# 收件人邮箱地址
-s smtp.qq.com# 发件人邮箱的smtp服务器地址
-u 'zls test email'# 邮件标题
-m 'test mail content'# 邮件内容
-a /tmp/data.txt /tmp/1.jpg#发送附件
-xu 112233# 发件人邮箱登录用户名
-xp fdnzuslqhshgkslxj# 发件人邮箱登录密码（QQ邮箱的授权码）
-cc 222222@qq.com# 抄送指定用户
-bcc 333333@qq.com# 加密抄送

仅支持HTML格式
-o message-content-type=html# 邮件内容格式为html
-o message-file=FILE# 指定某个文件内容作为邮件内容
-o message-charset=utf8# 邮件内容编码为utf8
-o tls=no#关闭tls握手
```

### 测试发邮件

```html
sendEmail \
-f 253097001@qq.com \
-t 133411023@qq.com \
-s smtp.qq.com \
-u '这里是邮件标题test' \
-xu 253097001 \
-xp pondpdmydschcafe \
-o message-file=test.html \
-o message-charset=utf-8 \
-o message-content-type=html \
-o tls=no
## 这么写的话会报错，因为，这个版本的sendEmail不支持刚才装的Perl TLS版本
## Perl TLS版本太新了，要么换低版本，要么，我们就不使用TLS握手
<table border=1px color=red>
  <tbody>
    <tr bgcolor="lightgreen">
	  <td colspan=7 align=center>曾老湿文件监控</td>
	</tr>
	<tr>
      <td align=center>文件名</td>
      <td align=center>文件位置</td>
      <td align=center>文件行号</td>
      <td align=center>操作动作</td>
      <td align=center>用户名</td>
      <td align=center>UID</td>
      <td align=center>GID</td>
	</tr>
	<tr>
      <td align=center>passwd</td>
      <td align=center>/etc/</td>
      <td align=center>31</td>
      <td align=center>删除用户</td>
      <td align=center>zls</td>
      <td align=center>1003</td>
      <td align=center>1003</td>
	</tr>
  </tbody>
</table>

```

```bash
sendEmail \
-f 464544265@qq.com \
-t 1442036512@qq.com \
-s smtp.qq.com \
-u '这是用sendEmail发送的一封邮件' \
-xu 464544265 \
-xp kzcotvrmmpzvbihg \
-o message-file=test.html \
-o message-charset=utf-8 \
-o message-content-type=html \
-o tls=no
```



