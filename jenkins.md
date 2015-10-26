# Jenkins


## インストール

まずはjdkを入れる必要があるが割愛

    # sudo wget -O /etc/yum.repos.d/jenkins.repo http://pkg.jenkins-ci.org/redhat/jenkins.repo
    # sudo rpm --import http://pkg.jenkins-ci.org/redhat/jenkins-ci.org.key
    # sudo yum install jenkins

### 環境変数

    # vi /etc/profile.d/jdk.sh
    # export JAVA_HOME=/usr/java/default
    # export PATH=$PATH:$JAVA_HOME/bin
    # export CLASSPATH=.:$JAVA_HOME/jre/lib:$JAVA_HOME/lib:$JAVA_HOME/lib/tools.jar


### 起動スクリプト

    # vi /etc/init.d/jenkins
    # chmod a+x /etc/init.d/jenkins
    # chkconfig jenkins on
    # chkconfig --list jenkins
    jenkins         0:off   1:off   2:on    3:on    4:on    5:on    6:off


### ポートを変えたい場合

    # vi /etc/sysconfig/jenkins
    JENKINS_PORT="8081"