## How to generate the signature files using the Java EE RI (GlassFish) with JDK11.

### Setup:

*      Download & extract Glassfish 5.1.0 as /tmp/cts_work/glassfish5 (http://download.eclipse.org/glassfish/glassfish-5.1.0.zip) 
*      Checkout Jakarta EE TCK master branch "git clone https://github.com/eclipse-ee4j/jakartaee-tck.git " as /tmp/cts_work/jakartaee-tck which will have the signature file generation scripts and the latest sigtest.jar & sigtestdev.jar in lib/
*      set JAVA_HOME to Jdk11 
*      jimage extract $JAVA_HOME/lib/modules to JDK11_CLASSES

### Environment variables:

*     TS_HOME=/tmp/cts_work/jakartaee-tck
*     AS_HOME=/tmp/cts_work/glassfish5/glassfish
*     pathsep=:
*     JDK11_CLASSES=$JAVA_HOME/extract/classes
*     sigtest_classes="${TS_HOME}/lib/sigtest.jar:${TS_HOME}/classes:${JDK11_CLASSES}"
*     s1as_modules="${AS_HOME}/modules"
*     sigTestClasspath=${pathsep}${s1as_modules}/javax.batch-api.jar${pathsep}${s1as_modules}/javax.security.enterprise-api.jar${pathsep}${s1as_modules}/javax.json.bind-api.jar${pathsep}${s1as_modules}/javax.security.auth.message-api.jar${pathsep}${s1as_modules}/javax.xml.bind.jar${pathsep}${s1as_modules}/javax.activation-api-1.2.0.jar${pathsep}${s1as_modules}/javax.json.jar${pathsep}${s1as_modules}/javax.batch-api.jar${pathsep}${s1as_modules}/javax.interceptor-api.jar${pathsep}${s1as_modules}/stax2-api.jar${pathsep}${s1as_modules}/javax.enterprise.concurrent-api.jar${pathsep}${s1as_modules}/javax.websocket-api.jar${pathsep}${s1as_modules}/javax.jms-api.jar${pathsep}${s1as_modules}/javax.xml.registry-api.jar${pathsep}${s1as_modules}/javax.enterprise.deploy-api.jar${pathsep}${s1as_modules}/javax.faces.jar${pathsep}${s1as_modules}/bean-validator.jar${pathsep}${s1as_modules}/endorsed/javax.annotation-api.jar${pathsep}${s1as_modules}/endorsed/jaxb-api-osgi.jar${pathsep}${s1as_modules}/endorsed/webservices-api-osgi.jar${pathsep}${s1as_modules}/javax.xml.rpc-api.jar${pathsep}${s1as_modules}/javax.ws.rs-api.jar${pathsep}${s1as_modules}/javax.ejb-api.jar${pathsep}${s1as_modules}/javax.xml.registry-api.jar${pathsep}${s1as_modules}/javax.mail.jar${pathsep}${s1as_modules}/javax.persistence.jar${pathsep}${s1as_modules}/javax.management.j2ee-api.jar${pathsep}${s1as_modules}/javax.resource-api.jar${pathsep}${s1as_modules}/javax.security.jacc-api.jar${pathsep}${s1as_modules}/javax.security.auth.message-api.jar${pathsep}${s1as_modules}/javax.servlet-api.jar${pathsep}${s1as_modules}/javax.el.jar${pathsep}${s1as_modules}/javax.servlet.jsp-api.jar${pathsep}${s1as_modules}/javax.servlet.jsp.jar${pathsep}${s1as_modules}/javax.servlet.jsp.jstl-api.jar${pathsep}${s1as_modules}/javax.transaction-api.jar${pathsep}${s1as_modules}/weld-osgi-bundle.jar${pathsep}${JDK11_CLASSES}/java.base${pathsep}${JDK11_CLASSES}/java.logging${pathsep}${JDK11_CLASSES}/java.xml${pathsep}${JDK11_CLASSES}/java.desktop${pathsep}${JDK11_CLASSES}/java.sql${pathsep}${JDK11_CLASSES}/java.instrument${pathsep}${JDK11_CLASSES}/java.transaction.xa${pathsep}${JDK11_CLASSES}/java.naming${pathsep}${JDK11_CLASSES}/java.sql${pathsep}${JDK11_CLASSES}/java.rmi${pathsep}${s1as_modules}/javax.inject.jar${pathsep}${s1as_modules}/cdi-api.jar${pathsep}${JDK11_CLASSES}/java.management${pathsep}${s1as_modules}/endorsed/jaxb-api.jar

Note : javax.activation-api-1.2.0.jar was downloaded separately to resolve classnotfoundexception, 

### Commands :

*     cp ${TS_HOME}/bin/sig-test_se8.map ${TS_HOME}/bin/sig-test_se11.map (creating new map file based on se8 map file) and change se8 to se11 in the map file.
*     cd ${TS_HOME}/src/com/sun/ts/tests/signaturetest
*     ant -find record-build.xml -Dsig.source="${sigtest_classes}${pathsep}${sigTestClasspath}" -Dmap.file=${TS_HOME}/bin/sig-test_se11.map  -Drecorder.type=sigtest record.sig.batch

 

The /tmp/cts_work/jakartaee-tck/src/com/sun/ts/tests/signaturetest/signature-repository will have the new signature files with _se11 suffix.

