#!/bin/bash
name=wiseapm-master.jar
log_name=`echo ${name} | awk -F "." '{print $1}'`
JDK_OPTS="
-server 
-Xms3000M 
-Xmx5000M 
-Xss512k 
-XX:NewSize=2250M 
-XX:MaxNewSize=2250M 
-XX:PermSize=128M 
-XX:MaxPermSize=256M 
-XX:+AggressiveOpts 
-XX:+UseBiasedLocking 
-XX:+DisableExplicitGC 
-XX:+UseParNewGC 
-XX:+UseConcMarkSweepGC 
-XX:+CMSParallelRemarkEnabled 
-XX:+UseCMSCompactAtFullCollection 
-XX:LargePageSizeInBytes=128m 
-XX:+UseFastAccessorMethods 
-XX:+UseCMSInitiatingOccupancyOnly 
-Duser.timezone=Asia/Shanghai 
-Djava.awt.headless=true  
-javaagent:/usr/local/wiseapmagent/wiseapm-javaagent.jar
-Dwise_clusterId=2 
-Dwise_clusterName=wiseapm-master-online"

PID=$(ps -ef | grep ${name} | grep -v grep | awk '{ print $2 }')
if [ -z "$PID" ]
then
    echo "${name} is already stopped"
else
    echo kill $PID
    kill -9 $PID
fi
sleep 2
nohup java -jar ${JDK_OPTS}  ${name}  >  ./logs/${log_name}.log &
ps -ef | grep ${name} | grep -v grep
exit 0