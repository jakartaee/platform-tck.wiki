## Create new Fedora VM/container:
`podman run -it fedora /bin/bash`

## Install some tools (including openjdk version "JDK 11")
`dnf install -y zip java-17-openjdk-devel wget vim git unzip maven`

## change into /tmp/ee11
```
mkdir /tmp/ee11
cd /tmp/ee11
```

## Download/extract Platform TCK nightly build
```
git clone https://github.com/jakartaee/platform-tck
cd platform-tck
mvn clean install
cd glassfish-runner/jpa-platform-tck
export WORKSPACE $PWD/jakartaeetck

mvn clean verify -Pstaging -Dts.home=$WORKSPACE/glassfish-runner/jpa-platform-tck/jakartaeetck -DexcludedGroups=tck-javatest
```

## set WORKSPACE=$PWD
`export WORKSPACE=$PWD`

## ensure Java is setup completely
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk/
export PATH=/usr/lib/jvm/java-17-openjdk/bin:$PATH
```

## specify nightly build of GlassFish to be used
# `export GF_BUNDLE_URL=https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip`

## update jakartaeetck/docker/run_jakartaeetck.sh to be executable
# `chmod +x jakartaeetck/docker/run_jakartaeetck.sh`

## Run samples tests (note that mail tests will fail since no mail server is running)
# `bash -x jakartaeetck/docker/run_jakartaeetck.sh samples 2>&1 | tee run_samples.log`

## Run a subset of tests under ejb30/lite/packaging/embed/provider
#`
# bash -x jakartaeetck/docker/run_jakartaeetck.sh ejb30/lite/packaging/embed/provider 2>&1 | tee tck.log
`

## Example of copying files from Podman container to local filesystem

Assuming the Podman container is called `gallant_shamir` which mine was randomly named, you could copy GlassFish server log + test output .jte file to your /tmp folder as follows:

`
podman cp gallant_shamir:/tmp/ee10/vi/glassfish7/glassfish/domains/domain1/logs/server.log /tmp
`

`
podman cp gallant_shamir:/tmp/ee10/jakartaeetck-work/ejb30_lite_packaging_embed_provider/com/sun/ts/tests/ejb30/lite/packaging/embed/provider/Client_customProvider_from_ejbembed.jtr /tmp
`