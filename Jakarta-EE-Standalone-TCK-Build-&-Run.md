##This page is still under construction.

# Steps to build a Standalone TCK


## Step 1
    Set the following environment variables
         export BASEDIR=<local directory where Jakarta EE TCK bundle is checked out>
         export GF_HOME=<latest glassfish home directory> (GF_HOME is used in TCK build process to obtain API jars in the glassfish bunlde)
         export ANT_HOME=<Ant Home Path>
         export JAVA_HOME=<JDK 8>
         export PATH=$JAVA_HOME/bin:$ANT_HOME/bin/:$PATH
         export ANT_OPTS="-Djava.endorsed.dirs=${GF_HOME}/glassfish5/glassfish/modules/endorsed \
                                          -Djavax.xml.accessExternalStylesheet=all \
                                          -Djavax.xml.accessExternalSchema=all \
                                          -Djavax.xml.accessExternalDTD=file,http, https"
## Step 2
    Build the TCK jar and require library files
       ant -f $BASEDIR/install/<technology>/bin/build.xml -Ddeliverabledir=<technology> -Dbasedir=$BASEDIR/install/<technology>/bin/ clean.all build.all.jars

where  technology can be any of of the list:  jaxr, jsonp, jsonb, jaxrs, websocket, el, concurrency, connector, jacc, jaspic, caj, jms, jsp, jstl, jaxws, saaj, servlet, jsf, securityapi, jaxrpc, jpa, jta 

    For example, here is the command to build the TCK jars and required jars for Servlet
       ant -f $BASEDIR/install/servlet/bin/build.xml -Ddeliverabledir=servlet -Dbasedir=$BASEDIR/install/servlet/bin/ clean.all build.all.jars

## Step 3
    Compile all test files related to the technology
     ant -f $BASEDIR/install/<technology>/bin/build.xml -Ddeliverabledir=<technology> -Dbasedir=$BASEDIR/<technology>/bin/ -D<technology>.classes="<include the jars from glassfish folder>" -Dbasedir=$BASEDIR/install/$tck/bin -Djava.endorsed.dirs=$GF_HOME/glassfish5/glassfish/modules/endorsed build.all

    For example,

    ant -f $BASEDIR/install/servlet/bin/build.xml -Ddeliverabledir=servlet -Dbasedir=$BASEDIR/install/servlet/bin/ -Dservlet.classes="$GF_HOME/glassfish5/glassfish/modules/endorsed/javax.annotation-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar" -Djava.endorsed.dirs=$GF_HOME/glassfish5/glassfish/modules/endorsed build.all

     

    For different TCKs it might be required to add more jars from $GF_HOME/glassfsh5/glassfish/modules/ to the <technology>.classes parameter for compiling the test files. Below gives the jars for the TCKs that are built nightly.

        Servlet : -Dservlet.classes=$GF_HOME/glassfish5/glassfish/modules/endorsed/javax.annotation-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar

        JSF : -Djsf.classes=$GF_HOME/glassfish5/glassfish/modules/cdi-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet.jsp.jstl-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.inject.jar;$GF_HOME/glassfish5/glassfish/modules/javax.faces.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet.jsp-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.el.jar

        JSONP : -Djsonp.classes=$GF_HOME/glassfish5/glassfish/modules/javax.json.jar

        JSONB : -Djsonb.classes=$GF_HOME/glassfish5/glassfish/modules/javax.json.bind-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.json.jar;$GF_HOME/glassfish5/glassfish/modules/javax.inject.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar

        JAXRS : -Djaxrs.classes=$GF_HOME/glassfish5/glassfish/modules/javax.ws.rs-api.jar;$GF_HOME/glassfish5/glassfish/modules/jsonp-jaxrs.jar;$GF_HOME/glassfish5/glassfish/modules/endorsed/javax.annotation-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.json.jar;$GF_HOME/glassfish5/glassfish/modules/javax.json.bind-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.ejb-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.interceptor-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar;$GF_HOME/glassfish5/glassfish/modules/cdi-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.inject.jar;$GF_HOME/glassfish5/glassfish/modules/validation-api.jar;$GF_HOME/glassfish5/glassfish/modules/bean-validator.jar

        Websocket : -Dwebsocket.classes=$GF_HOME/glassfish5/glassfish/modules/javax.websocket-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.inject.jar;$GF_HOME/glassfish5/glassfish/modules/cdi-api.jar

        SecurityAPI : -Dsecurityapi.classes=$GF_HOME/glassfish5/glassfish/modules/endorsed/javax.annotation-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.inject.jar;$GF_HOME/glassfish5/glassfish/modules/javax.security.enterprise-api.jar;$GF_HOME/glassfish5/glassfish/modules/cdi-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.faces.jar;$GF_HOME/glassfish5/glassfish/modules/javax.security.auth.message-api.jar;$BASEDIR/glassfish5/glassfish/modules/javax.ejb-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.interceptor-api.jar

        JTA : -Djta.classes="$GF_HOME/glassfish5/glassfish/modules/javax.transaction-api.jar;$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar"
        JAXRPC:

TCK_SPECIFIC_PROPS="-Dendorsed.dirs=$GF_HOME/glassfish5/glassfish/modules/endorsed -Dall.test.dir=com/sun/ts/tests/jaxrpc,com/sun/ts/tests/signaturetest/jaxrpc -Dbuild.level=2 -Dlocal.classes=$GF_HOME/glassfish5/glassfish/modules/webservices-osgi.jar:$GF_HOME/glassfish5/glassfish/modules/javax.xml.rpc-api.jar:$GF_HOME/glassfish5/glassfish/modules/javax.servlet-api.jar:$GF_HOME/glassfish5/glassfish/modules/javax.mail.jar:$GF_HOME/glassfish5/glassfish/modules/jaxb-osgi.jar:$GF_HOME/modules/javax.ejb-api.jar"

DOC_SPECIFIC_PROPS="-propertyfile $BASEDIR/install/jaxrpc/bin/build.properties -Dts.home=$BASEDIR -Ddeliverable.version=1.1 -Ddeliverable.class=com.sun.ts.lib.deliverable.jaxrpc.JAXRPCDeliverable"

## Step 4 (only for JAXRPC)
# Copy ant-props library required to build JAXRPC
cp /net/slc12bad.us.oracle.com/scratch/CTS/spider/trunk/spider/lib/ant-props.jar $ANT_HOME/lib
sed -i "s#webserver\.home=.*#webserver.home=$GF_HOME/glassfish5/glassfish#g" $BASEDIR/install/$tck/bin/build.properties
sed -i "s#jaxrpc\.tool=.*#jaxrpc.tool=$GF_HOME/glassfish5/glassfish/bin/wscompile#g" $BASEDIR/install/$tck/bin/build.properties
cat $BASEDIR/install/$tck/bin/build.properties
ant -f $BASEDIR/install/$tck/bin/build.jaxrpc.xml -Ddeliverabledir=$tck -Dbasedir=$BASEDIR/install/$tck/bin $TCK_SPECIFIC_PROPS -Djava.endorsed.dirs=$BASEDIR/glassfish5/glassfish/modules/endorsed buildall

## Step 5
    Build the TCK bundle.
      ant -f $BASEDIR/release/tools/build.xml -Ddeliverabledir=<technology> -Dbasedir=$BASEDIR/release/tools -Dskip.createbom="true" -Dskip.build="true -D<technology>.classes=<include the jars from glassfish folder> <technology>

    For example jsonp, 
      ant -f $BASEDIR/release/tools/build.xml -Ddeliverabledir=jsonp -Dbasedir=$BASEDIR/release/tools -Dskip.createbom="true" -Dskip.build="true" jsonp

    For jsonp & jsonb TCKs it might be required to add more jars from ../glassfish/modules/ to the <technology>.classes parameter for compiling the test files.Other TCKs do not require <technology>.classes parameter.
        JSONP  -Djsonp.classes=$GF_HOME/glassfish5/glassfish/modules/javax.enterprise.deploy-api.jar
        JSONB  -Djsonb.classes=$GF_HOME/glassfish5/glassfish/modules/javax.enterprise.deploy-api.jar
