#!bin/bash

function config(){
        serverConfig_57=/home/mw/weblogic/config/mbsServer/$num/tcpip-config.xml
        serverDao_57=/home/mw/weblogic/config/mbsServer/$num/application-dao.xml

        html5Config_57=/home/mw/weblogic/config/mbsHtmlServer/$num/tcpip-config.xml
        html5Dao_57=/home/mw/weblogic/config/mbsHtmlServer/$num/application-dao.xml

        manageConfig_57=/home/mw/weblogic/config/mbsManage/$num/tcpip-config.xml
        manageDao_57=/home/mw/weblogic/config/mbsManage/$num/application-dao.xml


        server_tcpip=/home/mw/weblogic/zipFile/mbsServer/WEB-INF/classes/tcpip-config.xml
        server_dao=/home/mw/weblogic/zipFile/mbsServer/WEB-INF/classes/application-dao.xml

        html5_tcpip=/home/mw/weblogic/zipFile/mbsHtmlServer/WEB-INF/classes/tcpip-config.xml
        html5_dao=/home/mw/weblogic/zipFile/mbsHtmlServer/WEB-INF/classes/application-dao.xml

        manage_tcpip=/home/mw/weblogic/zipFile/mbsManage/WEB-INF/classes/tcpip-config.xml
        manage_dao=/home/mw/weblogic/zipFile/mbsManage/WEB-INF/classes/application-dao.xml

}


function configReplace(){
        read -p "please input your choice { 57 | 49 }:" num

        if [[ $num == '57' || $num == '49' ]]
                then
                        config;
                        cp -f $serverConfig_57 $server_tcpip
                        cp -f $serverDao_57 $server_dao

                        cp -f $html5Config_57 $html5_tcpip
                        cp -f $html5Dao_57 $html5_dao

                        cp -f $manageConfig_57 $manage_tcpip
                        cp -f $manageDao_57 $manage_dao
        else
                echo "Usage: $0 { 57 | 49 }"
                exit 1
        fi


}
function warLocation(){

        war_file1=/home/mw/weblogic/zipFile/mbsServer
        war_file2=/home/mw/weblogic/zipFile/mbsHtmlServer
        war_file3=/home/mw/weblogic/zipFile/mbsManage

        appsUrl=/home/mw/weblogic/apps
        #删除 解压文件夹
        rm -rf $war_file1/*
        rm -rf $war_file2/*
        rm -rf $war_file3/*

        # 把war 包 解压到文件夹
        cd $appsUrl
        unzip MBSServer.war -d $war_file1 >/dev/null
        unzip MBSHtmlServer.war -d $war_file2 >/dev/null
        unzip MBSManage.war -d $war_file3 >/dev/null
        #文件替换
        configReplace;
        #cd file目录打war包
        cd $war_file1
                jar -cvfM0 MBSServer.war ./ >/dev/null
        cd $war_file2
                jar -cvfM0 MBSHtmlServer.war ./ >/dev/null
        cd $war_file3
                jar -cvfM0 MBSManage.war ./ >/dev/null
        #放回原始目录
        cp -f $war_file1/MBSServer.war $appsUrl/MBSServer.war
        cp -f $war_file2/MBSHtmlServer.war $appsUrl/MBSHtmlServer.war
        cp -f $war_file3/MBSManage.war $appsUrl/MBSManage.war
        sleep 1
                echo  -ne "                                           [  OK  ]\n"
        sleep 1
                echo  -ne "                                           [  OK  ]\n"
        sleep 1
                echo  -ne "                                           [  OK  ]\n"

}
function startProxy(){
        ps -ef |grep 'java -jar ESBProxy.jar'|grep -v grep|awk '{print $2}'|xargs kill -9

        nohup ./startESBProxy.sh &
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 2
        tail -500 nohup.out
}

function startWeblogic(){
        cd /home/mw/weblogic/Oracle/Middleware/user_projects/domains/mbs/bin

        netstat -anp|grep 7001|awk '{printf $7}'|cut -d/ -f1|xargs kill -9

        nohup ./startWebLogic.sh &
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 1
                echo -ne "                                           [  OK  ]\n"
        sleep 2
        cd /home/mw/weblogic/mbs/logs
        tail -f log_server.log
}

case "$1" in
        'replace' )
                warLocation
                ;;
        'proxy' )
                startProxy
                ;;
        'weblogic' )
                startWeblogic
                ;;
        * )
                echo "Usage: $0 { replace | proxy | weblogic }"
                exit 1
                ;;
esac
