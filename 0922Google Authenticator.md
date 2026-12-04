## Google Authenticator

**概述:**Google Authenticator：谷歌二次认证，2fa，谷歌双向认证

​	通常我们直接通过ssh输入密码连接服务器，但这样很容易出现暴力破解情况，所以我们可以结合google的动态认证 +ssh密码，这样能够大大的提升登陆的安全。简单来说，就是当用户通过ssh登陆系统时，先输入google的随机验证 码，然后在输入服务器的ssh密码 
​	话不多说先展示我上家公司在用的双向认证，可以看得见我们有很多平台，都接入了 Google 的双向认证 

- giltab 
- jumpserver 
- 服务器 
- zabbix
-  ...

###双向认证部署

```bash
# 1.下载安装包
[root@backup ~]# wget http://test.driverzeng.com/other/1.04.tar.gz

# 2.解压
[root@backup ~]# tar xf 1.04.tar.gz

# 3.进入目录
[root@backup ~]# cd google-authenticator-libpam-1.04/

# 4.安装依赖
[root@backup google-authenticator-libpam-1.04]# yum install -y automake libtool pam-devel

# 5.执行bootstrap
[root@backup google-authenticator-libpam-1.04]# ./bootstrap.sh

# 6.生成
[root@backup google-authenticator-libpam-1.04]# ./configure

# 7.编译 && 安装
[root@backup google-authenticator-libpam-1.04]# make && make install

# 8.拷贝库文件到系统中
[root@backup google-authenticator-libpam-1.04]# cp /usr/local/lib/security/pam_google_authenticator.so /lib64/security/

# 9.配置谷歌认证
[root@backup google-authenticator-libpam-1.04]# google-authenticator
## 希望认证根据时间变化
Do you want authentication tokens to be time-based (y/n)  y
Do you want me to update your "/root/.google_authenticator" file? (y/n) y
your chances to notice or even prevent man-in-the-middle attacks (y/n) y
By default, a new token is generated every 30 seconds by the mobile app.
In order to compensate for possible time-skew between the client and the server,
we allow an extra token before and after the current time. This allows for a
time skew of up to 30 seconds between authentication server and client. If you
experience problems with poor time synchronization, you can increase the window
from its default size of 3 permitted codes (one previous code, the current
code, the next code) to 17 permitted codes (the 8 previous codes, the current
code, and the 8 next codes). This will permit for a time skew of up to 4 minutes
between client and server.
Do you want to do so? (y/n) y
If the computer that you are logging into isn't hardened against brute-force
login attempts, you can enable rate-limiting for the authentication module.
By default, this limits attackers to no more than 3 login attempts every 30s.
Do you want to enable rate-limiting? (y/n) y

## 在ssh配置文件中加入google认证
[root@backup google-authenticator-libpam-1.04]# vim /etc/pam.d/sshd
auth 			required 			pam_google_authenticator.so

## 修改ssh配置文件
[root@backup google-authenticator-libpam-1.04]# vim /etc/ssh/sshd_config
68 ChallengeResponseAuthentication yes   #打开
69 #ChallengeResponseAuthentication no   #关闭

## 重启ssh服务
[root@backup google-authenticator-libpam-1.04]# systemctl restart sshd
```

### 免交互脚本

```bash
# $language = "python"
# $interface = "1.0"
import hmac, base64, struct, hashlib, time,re

#获取当前脚本所在的tab对象
objTab = crt.GetScriptTab()
#objTab = crt.GetActiveTab()
objTab.Screen.Synchronous = True
objTab.Screen.IgnoreEscape = True
#获取终端名字
tabName=objTab.Caption
reIp=r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}'
hostIp=re.findall(reIp,tabName)[0]
secretKey="IIWNTXJGPF5FGSFBD4WJVANEJE"

def calGoogleCode(secretKey):
    #secreKey 需要是8的倍数
    t = int(time.time())//30
    lens = len(secretKey)
    lenx = 8 - (lens % 4 if lens % 4 else 4)
    secretKey += lenx * '='
    key = base64.b32decode(secretKey)
    msg = struct.pack(">Q", t)
    googleCode = hmac.new(key, msg, hashlib.sha1).digest()
    o = ord(str(googleCode[19])) & 15
    googleCode = str((struct.unpack(">I", googleCode[o:o+4])[0] & 0x7fffffff) % 1000000)
    return googleCode.zfill(6)
def get_string(objTab,szStart,szPrompt):
    objTab.Screen.WaitForStrings(szStart)
    return objTab.Screen.ReadString(szPrompt)
def send_string(objTab,waitString,strings,selfSleepTime=20):
    objTab.Screen.WaitForStrings(waitString)
    time.sleep(0.0001)
    for i in strings:
        crt.Sleep(5)
        objTab.Screen.Send(i)
    # time.sleep(0.0001)
    objTab.Screen.WaitForStrings(strings)
    if strings[-1] != '\r':
    	objTab.Screen.Send('\r')
    #msg(objTab.Screen.ReadString('[ q ]'))
    # time.sleep(0.0001)
def send_pass(objTab,waitString,strings):
    objTab.Screen.WaitForStrings(waitString)
    for i in strings:
        crt.Sleep(5)
        objTab.Screen.Send(i)
    if strings[-1] != '\r':
    	objTab.Screen.Send('\r')
    time.sleep(0.01)
    
#发送2fa
send_pass(objTab,'Verification code: ',calGoogleCode(secretKey))
## 发送密码
send_pass(objTab,'Password: ','0')
#发送登录ip
send_string(objTab,'Opt> ',hostIp)

#objTab.Screen.WaitForStrings("[MFA auth]: ","")
#if objTab.Screen.WaitForStrings("Opt> ",1):
# #发送登录ip 克隆会话,不需要二次验证码
# send_string(objTab,'Opt> ',hostIp)
#else:
# #发送2fa
# send_pass(objTab,'[MFA auth]: ',calGoogleCode(secretKey))
# #发送登录ip
# send_string(objTab,'Opt> ',hostIp)
```

