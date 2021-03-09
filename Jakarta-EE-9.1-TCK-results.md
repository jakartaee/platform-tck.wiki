# Weekly TCK results 



## Date : 2021-03-08

### Full Platform TCK 

CI Job: [eftl-jakartaeetck-run-910/24](https://ci.eclipse.org/jakartaee-tck/job/9.1/job/eftl-jakartaeetck-run-910/24) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1275/testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1275/pipeline/158 

Glassfish Bundle used:
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/glassfish/target/glassfish.zip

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


Glassfish Bundle/latest commits used: 
```
commit 26bfe1ac26e7093d02e87b394e94e6ee72ed1345
Merge: f23c73484 17530e319
Author: Gaurav Gupta <gaurav.gupta@payara.fish>
Date:   Sat Mar 6 21:32:32 2021 +0530

    Merge pull request #23409 from arjantijms/subjectdn
    
    Replace the denigrated getSubjectDN by getSubjectX500Principal
```

Result : ...

### Web Profile 

CI Job: 

Glassfish Web Bundle/commits used: 


Result : 


### Standalone TCK job build/runs 

CI Job: https://ci.eclipse.org/jakartaee-tck/job/9.1/job/eftl-standalonetck-build-run-910/25/

Glassfish Bundle used: 
https://ci.eclipse.org/jakartaee-tck/job/build-glassfish/lastSuccessfulBuild/artifact/appserver/distributions/glassfish/target/glassfish.zip

|Test group      |Failure count |Issue link(s) |
| ----------- | ----------- | ----------- |
| authentication-tck | 81   |  |
| authorization-tck | 31   |  |
| pages-tck | 2   |  |
| restful-ws-tck | 14   |  |
| security-tck | 20   |  |
| servlet-tck | 2   |  |
| tags-tck | 29   |  |
| xml-ws-tck | 852   |  |
| 			 |    |  |
| Total failure count | 1031   |  |

Note: There are total 851 errors observed for xml-ws-tck.

# Past Results

Note that on a weekly basis, we will update this page and previous results will just appear below (with the latest results always at top).

