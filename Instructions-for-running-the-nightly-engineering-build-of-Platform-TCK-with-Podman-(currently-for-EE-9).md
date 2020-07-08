## Create new Centos VM/container As root user:
`podman run -it centos /bin/bash`

## Install some tools (including openjdk version "1.8.0_252")
`yum install -y zip maven ant java-1.8.0-openjdk-devel wget vim`

## change into /tmp/ee9
`mkdir /tmp/ee9`

`cd /tmp/ee9`

## Download/extract Platform TCK nightly build
`wget http://download.eclipse.org/ee4j/jakartaee-tck/jakartaee9/nightly/jakartaeetck-9.0.0.zip`

`unzip jakartaeetck-9.0.0.zip`

## set WORKSPACE=$PWD
`export WORKSPACE=$PWD`

## specify nightly build of GlassFish to be used
`export GF_BUNDLE_URL=https://www.eclipse.org/downloads/download.php?file=/ee4j/glassfish/glassfish-6.0.0-SNAPSHOT-nightly.zip`

## update jakartaeetck/docker/run_jakartaeetck.sh to be executable
`chmod +x jakartaeetck/docker/run_jakartaeetck.sh`

## Run samples tests (note that mail tests will fail since no mail server is running)
`bash -x jakartaeetck/docker/run_jakartaeetck.sh samples 2>&1 | tee run_samples.log`

