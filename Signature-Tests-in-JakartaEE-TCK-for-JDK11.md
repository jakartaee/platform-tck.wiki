## How to generate the signature files for all Jakartaee-TCKs using the Java EE RI (GlassFish) with JDK11.

### Setup:

*      Download & extract Glassfish 5.1.0 as /tmp/glassfish5 
(Get the glassfish RI bundle with the latest jars integrated) 
*      Checkout Jakarta EE TCK master branch "git clone https://github.com/eclipse-ee4j/jakartaee-tck.git " as /tmp/cts_work/jakartaee-tck 
which will have the signature file generation scripts and the latest sigtest.jar & sigtestdev.jar in lib/ (YTD : update the sigtest.jar & sigtestdev.jar in the jakartaee-tck repo).
*      set JAVA_HOME to Jdk11 
*      jimage extract $JAVA_HOME/lib/modules to JDK11_CLASSES

### Environment variables:

*     TS_HOME=/tmp/jakartaee-tck
*     AS_HOME=/tmp/glassfish5/glassfish
*     pathsep=:
*     JDK11_CLASSES=$JAVA_HOME/extract/classes
*     sigtest_classes="${TS_HOME}/lib/sigtest.jar:${TS_HOME}/classes:${JDK11_CLASSES}"
*     s1as_modules="${AS_HOME}/modules"
*     sigTestClasspath=${pathsep}${s1as_modules}/javax.batch-api.jar${pathsep}${s1as_modules}/jakarta.security.enterprise-api.jar${pathsep}${s1as_modules}/jakarta.json.bind-api.jar${pathsep}${s1as_modules}/jakarta.xml.bind.jar${pathsep}${s1as_modules}/jakarta.activation-api-1.2.2.jar${pathsep}${s1as_modules}/jakarta.json.jar${pathsep}${s1as_modules}/jakarta.batch-api.jar${pathsep}${s1as_modules}/jakarta.interceptor-api.jar${pathsep}${s1as_modules}/stax2-api.jar${pathsep}${s1as_modules}/jakarta.enterprise.concurrent-api.jar${pathsep}${s1as_modules}/jakarta.websocket-api.jar${pathsep}${s1as_modules}/jakarta.jms-api.jar${pathsep}${s1as_modules}/jakarta.enterprise.deploy-api.jar${pathsep}${s1as_modules}/jakarta.faces.jar${pathsep}${s1as_modules}/bean-validator.jar${pathsep}${s1as_modules}/endorsed/jakarta.annotation-api.jar${pathsep}${s1as_modules}/endorsed/jaxb-api-osgi.jar${pathsep}${s1as_modules}/endorsed/webservices-api-osgi.jar${pathsep}${s1as_modules}/jakarta.xml.rpc-api.jar${pathsep}${s1as_modules}/jakarta.ws.rs-api.jar${pathsep}${s1as_modules}/jakarta.ejb-api.jar${pathsep}${s1as_modules}/jakarta.xml.registry-api.jar${pathsep}${s1as_modules}/jakarta.mail.jar${pathsep}${s1as_modules}/jakarta.persistence.jar${pathsep}${s1as_modules}/jakarta.management.j2ee-api.jar${pathsep}${s1as_modules}/jakarta.resource-api.jar${pathsep}${s1as_modules}/jakarta.security.jacc-api.jar${pathsep}${s1as_modules}/jakarta.security.auth.message-api.jar${pathsep}${s1as_modules}/jakarta.servlet-api.jar${pathsep}${s1as_modules}/jakarta.el.jar${pathsep}${s1as_modules}/jakarta.servlet.jsp-api.jar${pathsep}${s1as_modules}/jakarta.servlet.jsp.jar${pathsep}${s1as_modules}/jakarta.servlet.jsp.jstl-api.jar${pathsep}${s1as_modules}/jakarta.transaction-api.jar${pathsep}${s1as_modules}/weld-osgi-bundle.jar${pathsep}${JDK11_CLASSES}/java.base${pathsep}${JDK11_CLASSES}/java.logging${pathsep}${JDK11_CLASSES}/java.xml${pathsep}${JDK11_CLASSES}/java.desktop${pathsep}${JDK11_CLASSES}/java.instrument${pathsep}${JDK11_CLASSES}/java.transaction.xa${pathsep}${JDK11_CLASSES}/java.naming${pathsep}${JDK11_CLASSES}/java.sql${pathsep}${JDK11_CLASSES}/java.rmi${pathsep}${s1as_modules}/jakarta.inject.jar${pathsep}${s1as_modules}/cdi-api.jar${pathsep}${JDK11_CLASSES}/java.management${pathsep}${s1as_modules}/endorsed/jaxb-api.jar

Note : jakarta.activation-api-1.2.2.jar can be downloaded separately from https://repo1.maven.org/maven2/jakarta/activation/jakarta.activation-api/1.2.2/jakarta.activation-api-1.2.2.jar to resolve classnotfoundexception, 

### Commands :

*     cp ${TS_HOME}/install/jakartaee/bin/sig-test_se8.map ${TS_HOME}/install/jakartaee/bin/sig-test_se11.map (creating new map file based on se8 map file) and change se8 to se11 in the map file, & javax to jakarta.
*     cd ${TS_HOME}/src/com/sun/ts/tests/signaturetest
*     ant -find record-build.xml -Dsig.source="${sigtest_classes}${pathsep}${sigTestClasspath}" -Dmap.file=${TS_HOME}install/jakartaee/bin/sig-test_se11.map  -Drecorder.type=sigtest record.sig.batch


The ${TS_HOME}/src/com/sun/ts/tests/signaturetest/signature-repository will have the new signature files with _se11 suffix.

The signature files for individual TCKs can also be generated using the .map file in ${TS_HOME}/install/{tck}/bin
