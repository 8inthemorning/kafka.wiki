### 개발환경
macOS High Sierra 10.13.5

java 10.0.2

/usr/local/Cellar/zookeeper/3.4.12: 242 files, 32.9MB

 /usr/local/Cellar/kafka/2.0.0: 160 files, 46.8MB


Centos 7
http://mirror.kakao.com/centos/7/isos/x86_64/ > CentOS-7-x86_64-DVD-1804.iso

설치참고 : http://ccm3.net/archives/23382

네트워크 설정 - 고정아이피로 설정
/etc/sysconfig/network-scripts/ifcfg-enp0s3


네트워크 재시작
systemctl restart network


### 1. 주키퍼 설치
- peter-zk001, peter-zk002, peter-zk003 3대의 주키퍼 설치
hostname 변경
> hostnamectl set-hostname {변경이름}

- zookeeper.apache.org
  
> brew install zookeeper

- 설치 경로 : /usr/local/Cellar/zookeeper/3.4.12
- zoo.cfg : /usr/local/etc/zookeeper/zoo.cfg
- data : /usr/local/var/run/zookeeper/data

### 2. 주키퍼 실행
mac
> /usr/local/Cellar/zookeeper/3.4.12/bin/zkServer {start|start-foreground|stop|restart|status|upgrade|print-cmd}
> /usr/local/Cellar/zookeeper/3.4.12/bin/zkServer start
> /usr/local/Cellar/zookeeper/3.4.12/bin/zkServer stop

centos
> /usr/local/zookeeper/bin/zkServer.sh start
> /usr/local/zookeeper/bin/zkServer.sh stop

systemd 등록(zookeeper-server.service)
> /etc/systemd/system/zookeeper-server.service

systemd 재시작
> systemctl daemon-reload

주키퍼 실행
> systemctl start zookeeper-server.service
> systemctl stop zookeeper-server.service
> systemctl restart zookeeper-server.service
> 
주키퍼 서비스를 서버가 부팅할 때 자동 실행 허용
> systemctl enable zookeeper-server.service

실행 상태 확인
> systemctl status zookeeper-server.service

### 3. 카프카 다운로드
> brew install kafka

- 설치 경로 : /usr/local/Cellar/kafka/2.0.0
- config : /usr/local/Cellar/kafka/2.0.0/libexec/config

### 4. 카프카 실행 - 백그라운드실행(&, --daemon)
> /usr/local/Cellar/kafka/2.0.0/bin/kafka-server-start /usr/local/Cellar/kafka/2.0.0/libexec/config/server.properties &
> /usr/local/Cellar/kafka/2.0.0/bin/kafka-server-stop