# Weekly TCK results 



## Date : 2021-03-08

### Full Platform TCK results

CI Job: [eftl-jakartaeetck-run-910/24](https://ci.eclipse.org/jakartaee-tck/job/9.1/job/eftl-jakartaeetck-run-910/24) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1275/testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1275/pipeline/158 

Glassfish Bundle used:
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/glassfish/target/glassfish.zip

Result :

|Test group      |Failure count |Issue link(s) |
| ----------- | ----------- | ----------- |
| appclient | 12   |  |
| concurrency | 14   |  |
| ejb | 1,444   |  |
| ejb30/lite/packaging | 32   |  |
| ejb30/lite/tx | 163   |  |
| ejb30/sec | 87   |  |
| ejb30/timer | 2   |  |
| ejb30/webservice | 3   |  |
| ejb32 | 8   |  |
| integration | 6   |  |
| jacc | 40   |  |
| jaxrs | 46   |  |
| jbatch | 18   |  |
| jdbc_appclient | 1,193   |  |
| jdbc_ejb | 1,193   |  |
| jdbc_jsp | 1,193   |  |
| jdbc_servlet | 1,193   |  |
| jpa_appmanaged | 1,715   |  |
| jpa_appmanagedNoTx | 1,854   |  |
| jpa_pmservlet | 1,863   |  |
| jpa_puservlet | 1,852   |  |
| jpa_stateful3 | 1,715   |  |
| jpa_stateless3 | 1,865   |  |
| jstl | 121   |  |
| jta | 18   |  |
| samples | 3   |  |
| securityapi | 28   |  |
| servlet | 9   |  |
| signaturetest/javaee | 4   |  |
| webservices12 | 126   |  |
| webservices13 | 53   |  |
| xa | 45   |  |
|    |      |  |
| Total failure count | 17,918   |  |

Note: 
* Most Full Profile Platform TCK failures are due to derby classes, more details can be found with issue here - https://github.com/eclipse-ee4j/jakartaee-tck/issues/627 assembly,connector,ejb30/assembly,ejb30/bb,ejb30/lite/appexception,ejb30/lite/async,ejb30/lite/basic,ejb30/lite/ejbcontext,ejb30/lite/enventry,ejb30/lite/interceptor,ejb30/lite/lookup,ejb30/lite/naming,ejb30/lite/nointerface,ejb30/lite/singleton,ejb30/lite/stateful,ejb30/lite/view,ejb30/lite/xmloverride,ejb30/misc,ejb30/zombie,el,jaspic,javaee,javamail,jms,jsf,jsonb,jsonp,jsp,rmiiiop,websocket

### Web Profile TCK results 

CI Job: 
https://ci.eclipse.org/jakartaee-tck/job/9.1/job/eftl-jakartaeetck-run-web-910/5/ with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1272/testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1272/pipeline/107

Glassfish Web Bundle used: 
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/web/target/web.zip

Result : 

|Test group      |Failure count |Issue link(s) |
| ----------- | ----------- | ----------- |
| ejb30/lite/packaging | 31   |  |
| ejb30/lite/tx | 163   |  |
| ejb32 | 8   |  |
| jacc | 24   |  |
| jdbc | 2,386   |  |
| jpa | 1,878   |  |
| jstl | 121   |  |
| samples | 1   |  |
| securityapi | 28  |  |
| signaturetest/javaee |  2  |  |
|  |   |  |
| Total failure count | 4,642   |  |

Note: 
* Most Web Profile Platform TCK failures are due to derby classes, more details can be found with issue here - https://github.com/eclipse-ee4j/jakartaee-tck/issues/627 
* Below TCK's ran without any failure's : connector,ejb30/lite/appexception,ejb30/lite/async,ejb30/lite/basic,ejb30/lite/ejbcontext,ejb30/lite/enventry,ejb30/lite/interceptor,ejb30/lite/lookup,ejb30/lite/naming,ejb30/lite/nointerface,ejb30/lite/singleton/concurrency,ejb30/lite/singleton/dependson,ejb30/lite/singleton/lifecycle,ejb30/lite/stateful,ejb30/lite/view,ejb30/lite/xmloverride,el,jaspic,javamail,jaxrs,jsf,jsonb,jsonp,jsp,jta,servlet,websocket


### Standalone TCK job build/runs results

CI Job: https://ci.eclipse.org/jakartaee-tck/job/9.1/job/eftl-standalonetck-build-run-910/25/

CDITCK-Porting (CI Job): https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/119/

Glassfish Bundle used: 
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/glassfish/target/glassfish.zip

|Test group      |Failure count |Issue link(s) |
| ----------- | ----------- | ----------- |
| authentication-tck | 81   | https://github.com/eclipse-ee4j/glassfish/issues/23412 |
| authorization-tck | 31   | https://github.com/eclipse-ee4j/jakartaee-tck/issues/642 |
| pages-tck | 2   | https://github.com/eclipse-ee4j/jakartaee-tck/issues/624 |
| restful-ws-tck | 14   | https://github.com/eclipse-ee4j/jakartaee-tck/issues/640 |
| security-tck | 20   | https://github.com/eclipse-ee4j/glassfish/issues/23418 |
| servlet-tck | 2   | https://github.com/eclipse-ee4j/jakartaee-tck/issues/625 |
| tags-tck | 29   | https://github.com/eclipse-ee4j/jakartaee-tck/issues/631 |
| xml-ws-tck | 852   |  https://github.com/eclipse-ee4j/jakartaee-tck/issues/649 |
| cditck-porting | 7 | https://github.com/eclipse-ee4j/cditck-porting/issues/25 |
| 			 |    |  |
| Total failure count | 1038   |  |

Note: 
* Below TCK's ran without any failure's: 
annotations-tck,concurrency-tck,connectors-tck,expression-language-tck,faces-tck,jsonb-tck,jsonp-tck,messaging-tck,persistence-tck,transactions-tck,websocket-tck
* There is a total of 851 errors observed for xml-ws-tck.

### JAXB, DSOL, DI, BV TCK run results:

Glassfish Bundle Used: 
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/glassfish/target/glassfish.zip

JAXB-TCK (CI Job): https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/82/

DSOL-TCK (CI Job): https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/258/

DITCK-Porting (CI Job): https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/114/

BVTCK-Porting (CI Job): https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/108/

Result: All Tests Pass!

### Glassfish Bundle/latest commits used: 
```
commit 26bfe1ac26e7093d02e87b394e94e6ee72ed1345
Merge: f23c73484 17530e319
Author: Gaurav Gupta <gaurav.gupta@payara.fish>
Date:   Sat Mar 6 21:32:32 2021 +0530

    Merge pull request #23409 from arjantijms/subjectdn
    
    Replace the denigrated getSubjectDN by getSubjectX500Principal
```

Result: ...



# Past Results

Note that on a weekly basis, we will update this page and previous results will just appear below (with the latest results always at top).

