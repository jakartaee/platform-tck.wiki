## How to generate the signature files for technologies in Jakartaee-TCK using the combined API jar with JDK11.

### Setup:

*      Download https://repo1.maven.org/maven2/jakarta/platform/jakarta.jakartaee-api/9.0.0-RC1/jakarta.jakartaee-api-9.0.0-RC1.jar at   /tmp/modules 
*      Download http://download.eclipse.org/jakartaee/platform/8/jakarta-jakartaeetck-8.0.2.zip and extract it as /tmp/cts_work/jakartaeetck  
*      Copy the src/com/sun/ts/tests/signaturetest directory, lib/sigtest.jar, lib/sigtestdev.jar from https://github.com/eclipse-ee4j/jakartaee-tck.git " to /tmp/cts_work/jakartaeetck
*      set JAVA_HOME to Jdk11 
*      jimage extract $JAVA_HOME/lib/modules to JDK11_CLASSES

### Environment variables:

*     TS_HOME=/tmp/jakartaeetck
*     AS_HOME=/tmp/modules
*     pathsep=:
*     JDK11_CLASSES=$JAVA_HOME/extract/classes
*     sigtest_classes="${TS_HOME}/lib/sigtest.jar:${TS_HOME}/classes:${JDK11_CLASSES}"
*     s1as_modules="${AS_HOME}/modules"
*     sigTestClasspath=${pathsep}${s1as_modules}/jakarta.jakartaee-api-9.0.0-RC1.jar${pathsep}${JDK11_CLASSES}/java.base${pathsep}${JDK11_CLASSES}/java.logging${pathsep}${JDK11_CLASSES}/java.xml${pathsep}${JDK11_CLASSES}/java.desktop${pathsep}${JDK11_CLASSES}/java.instrument${pathsep}${JDK11_CLASSES}/java.transaction.xa${pathsep}${JDK11_CLASSES}/java.naming${pathsep}${JDK11_CLASSES}/java.sql${pathsep}${JDK11_CLASSES}/java.rmi${pathsep}${JDK11_CLASSES}/java.management


### Commands :

*     cp ${TS_HOME}/install/jakartaee/bin/sig-test_se8.map ${TS_HOME}/install/jakartaee/bin/sig-test_se11.map (creating new map file based on se8 map file) and change se8 to se11 in the map file, & javax to jakarta.
*     cd ${TS_HOME}/src/com/sun/ts/tests/signaturetest
*     ant -find record-build.xml -Dsig.source="${sigtest_classes}${pathsep}${sigTestClasspath}" -Dmap.file=${TS_HOME}install/jakartaee/bin/sig-test_se11.map  -Drecorder.type=sigtest record.sig.batch


The ${TS_HOME}/src/com/sun/ts/tests/signaturetest/signature-repository will have the new signature files with _se11 suffix.

The signature files for individual TCKs can also be generated using the .map file in ${TS_HOME}/install/{tck}/bin

The similar steps can be used to generate the signature files for JDK8 using sig-test_se8.map file. with a change in sigTestClasspath=${pathsep}${s1as_modules}/jakarta.jakartaee-api-9.0.0-RC1.jar${pathsep}${JAVA_HOME}/jre/lib/rt.jar${pathsep}${JAVA_HOME}/jre/lib/jce.jar
