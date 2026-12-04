# shell脚本

```bash
#!/bin/bash
lb01=10.0.0.5
lb02=10.0.0.6
web01=10.0.0.7
web02=10.0.0.8
web03=10.0.0.9
nfs=10.0.0.31
backup=10.0.0.41
db01=10.0.0.51
db02=10.0.0.52
m01=10.0.0.61
zabbix=10.0.0.71

title="welcome to jump machine-$m01"

#跳板机函数
JUMP(){
               OPTION=$(whiptail --title "$title"  --menu "请选择你要连接的服务器:" 25 60 11 \
               "1" "连接lb01" \
               "2" "连接lb02" \
               "3" "连接web01" \
               "4" "连接web02" \
               "5" "连接web03" \
               "6" "连接nfs" \
               "7" "连接backup" \
               "8" "连接db01" \
               "9" "连接db02" \
               "10" "连接m01" \
               "11" "连接zabbix"  3>&1 1>&2 2>&3)
               
       exitstatus=$?
       if [ $existtatus = 0 ]; then
           case $OPTION in
                        1)
                        connect $lb01
                        ;;
                        2)
                        connect $lb02
                        ;;
                        3)
                        connect $web01
                        ;;
                        4)
                        connect $web02
                        ;;
                        5)
                        connect $web03
                        ;;
                        6)
                        connect $nfs
                        ;;
                        7)
                        connect $backup
                        ;;
                        8)
                        connect $db01
                        ;;
                        9)
                        connect $db02
                        ;;
                        10)
                        connect $m01
                        ;;
                        11)
                        connect $zabbix
                        ;;
                        12)
                        connect $te
                        ;;
                        13)
                        connect $te_web
                        ;;
                        esac
       fi
}

#主机函数
HOST_INFO (){
             HOST=$（whiptail --title "$title" --checklist \
             "请选择要发送的主机名:" 25 60 11 \
             "$lb01" "发送给lb01" OFF \
             "$lb02" "发送给lb02" OFF \
             "$web01" "发送给web01" OFF \
             "$web02" "发送给web02" OFF \
             "$web03" "发送给web03" OFF \
             "$nfs" "发送给nfs" OFF \
             "$backup" "发送给backup" OFF \
             "$db01" "发送给db01" OFF \
             "$db02" "发送给db02" OFF \
             "$m01" "发送给m01" OFF \
             "$zabbix" "发送给zabbix" OFF \ 3>&1 1>&2 2>&3)         
}
```



