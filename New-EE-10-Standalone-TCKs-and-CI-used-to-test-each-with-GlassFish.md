

|TCKs | Jenkins job(s)  | Issues | comments | Status |
| ----------- | ----------- | ----------- | ------------ |------------ |
| [Faces](https://github.com/jakartaee/faces) TCK | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/ | https://github.com/eclipse-ee4j/glassfish/issues/23960 | New Service release of TCK https://download.eclipse.org/faces/jakartaee10/staged/eftl/jakarta-faces-tck-4.0.1.zip, All tests pass in JDK11 & JDK17  | Done |
| [Security](https://github.com/jakartaee/security) TCK |  https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/ | |  All tests pass in JDK11 & JDK17 | Done |
| [Authentication](https://github.com/jakartaee/authentication) TCK |   https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/ | Related issue : https://github.com/jakartaee/authentication/issues/166, PR https://github.com/jakartaee/authentication/pull/167 merged | Expecting new Service release of TCK, Reference jenkins job : https://ci.eclipse.org/authentication/job/2_authentication_run_tck_against_staged_build | Service release in progress |
| [Rest](https://github.com/jakartaee/rest) TCK |  https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run | | All tests pass in JDK11 & JDK17  | Done | 
| [JSONP](https://github.com/eclipse-ee4j/jsonp) TCK | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/  |   | | Done |
| [JSONB](https://github.com/eclipse-ee4j/jsonb) TCK |  https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/ |  TCK challenge at https://github.com/eclipse-ee4j/jsonb-api/issues/326 | | |
| [Concurrency](https://github.com/jakartaee/concurrency) TCK | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/  |  discussion link - https://www.eclipse.org/lists/glassfish-dev/msg01304.html, more work needs to be done at GF for concurrency 3.0 support, tracking issue link https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053  | | |
| [Batch](https://github.com/eclipse-ee4j/batch-tck) TCK |  https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/ |  |    | Done |



[Core Profile will be merged and setup to build via CI soon](https://github.com/eclipse-ee4j/jakartaee-tck/pull/966).  Will run jakarta-jsonp-tck-2.1.0.zip, jakarta-jsonb-tck-3.0.0.zip, jakarta-restful-ws-tck-3.1.0.zip, cdi-tck-4.0.1-dist.zip TCKs.