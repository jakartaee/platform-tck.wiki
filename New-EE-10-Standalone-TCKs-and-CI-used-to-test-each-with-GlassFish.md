1. [Faces](https://github.com/jakartaee/faces) TCK : 

CI job from jakartaee-tck to run Faces TCK for platform compatibility against Glassfish : 
https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/ 

Reference : Faces Standalone TCK Job https://ci.eclipse.org/faces/job/2_faces_run_tck_against_staged_build


2. [Security](https://github.com/jakartaee/security) TCK (previously securityapi tests) :  

CI job from jakartaee-tck to run Security TCK for platform compatibility against Glassfish : 
https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/

Reference : Security Standalone TCK Job : https://ci.eclipse.org/es/job/2_security-run-tck-against-staged-build


3. [Authentication](https://github.com/jakartaee/authentication) TCK : 

CI job from jakartaee-tck to run Authentication TCK for platform compatibility against Glassfish : 
https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/

Reference : Authentication Standalone TCK Job : https://ci.eclipse.org/authentication/job/2_authentication_run_tck_against_staged_build 

4. [Rest](https://github.com/jakartaee/rest) TCK is run from ?

https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/ (needs update along with runner source code at https://github.com/eclipse-ee4j/jakartaee-tck/tree/master/glassfish-runner/jaxrs-tck)



5. [JSONP](https://github.com/eclipse-ee4j/jsonp) TCK does not need to run if the JSON-P implementation that GlassFish 7 uses is already certified as compatible.

6. [JSONB](https://github.com/eclipse-ee4j/jsonb-api) TCK does not need to run if JSON-B implementation that GlassFish 7 uses is already certified as compatible.

7. [Concurrency](https://github.com/jakartaee/concurrency) TCK is run from ?

Yet to create Jenkins job, glassfish runner script probably needs update at https://github.com/eclipse-ee4j/jakartaee-tck/tree/master/glassfish-runner/concurrency-tck

8. [Batch](https://github.com/eclipse-ee4j/batch-tck) TCK is run from ?

9. [Core Profile will be merged and setup to build via CI soon](https://github.com/eclipse-ee4j/jakartaee-tck/pull/966).  Will run jakarta-jsonp-tck-2.1.0.zip, jakarta-jsonb-tck-3.0.0.zip, jakarta-restful-ws-tck-3.1.0.zip, cdi-tck-4.0.1-dist.zip TCKs.