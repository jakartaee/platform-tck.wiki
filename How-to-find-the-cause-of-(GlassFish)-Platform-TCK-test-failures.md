The https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100 Jenkins job is used to run the EE 10 Platform TCK against GlassFish.  

Even with only 437 failures shown on the https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/64, there are no test results copied to that jobs `build artifacts` due to there not being enough JNLP memory defined to hold the (large) test results.  This wiki page will explain how to get the information that you need to understand more about why TCK tests failed.

