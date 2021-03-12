## Optional setup of podman container

podman run -it centos /bin/bash
yum install -y zip java-11-openjdk-devel wget vim git unzip

## Required steps to run the Platform TCK test (you can replace `/tmp` with a different folder)

export JDK_HOME=$JAVA_HOME
export JDK=JDK11
export PATH=$JDK_HOME/bin:$PATH

mkdir -p /tmp/ee9
cd /tmp/ee9

export WORKSPACE=$PWD

#ensure ant is setup
[ -z "$ANT_HOME" ] && wget https://archive.apache.org/dist/ant/binaries/apache-ant-1.10.6-bin.zip && unzip -o apache-ant-1.10.6-bin.zip &&  rm -f apache-ant-1.10.6-bin.zip && export ANT_HOME=$PWD/apache-ant-1.10.6 && export PATH=$ANT_HOME/bin

#verify that jdk11 is configured
echo "Please ensure that JDK11 is in use"

export GF_BUNDLE_URL=https://download.eclipse.org/ee4j/glassfish/glassfish-6.1.0-SNAPSHOT-nightly.zip

#[ ! -d "glassfish6" ] && wget $GF_BUNDLE_URL &&  unzip glassfish-6.1.0-SNAPSHOT-nightly.zip
#cd glassfish6/glassfish
#export JAVAEE_HOME_RI=$PWD
#cd ../javadb
#export DERBY_HOME=$PWD

[ ! -d "jakartaeetck" ] && wget https://download.eclipse.org/ee4j/jakartaee-tck/jakartaee9-eftl/staged-910/jakarta-jakartaeetck-9.1.0.zip && unzip jakarta-jakartaeetck-9.1.0.zip && wget https://download.eclipse.org/ee4j/jakartaee-tck/jakartaee9-eftl/staged-910/jakarta-jakartaeetckinfo.txt
chmod +x jakartaeetck/docker/run_jakartaeetck.sh

echo "copy the jdk11 ts.jte.jdk11 over the ts.jte"
cp jakartaeetck/bin/ts.jte.jdk11 jakartaeetck/bin/ts.jte

bash -x ./jakartaeetck/docker/run_jakartaeetck.sh ejb30/assembly/appres/appclientejb 2>&1 | tee tck.log
