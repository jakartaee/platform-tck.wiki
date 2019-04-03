# Jakarta EE CTS and TCK result summary, run in Eclipse Infrastructure

This page is obsolete and outdated. We will update it soon.

### Contents:

* CTS Full Profile:
* CTS Web Profile:
* Standalone TCKs:


Eclipse infrastructure bug  tracked [here](https://bugs.eclipse.org/bugs/show_bug.cgi?id=543917)

### CTS Full Profile:

[https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run)


| Test Run on(mm/dd/yyyy)        | GF Build    | TCK build  | Result Build | JUnit Report |Total Tests | Test Run | Test Passed | Test Failed | Test Skipped | Comments |
| ---------------|:-------------:| -----:|---------------|:-------------:| -----:|-------------|:-------------:| -----:|---------------|:-------------:|
| 03/06/2019     | [124](https://jenkins.eclipse.org/glassfish/job/glassfish/job/EE4J_8/124) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/da29c5b18234602973951974ebf3f1b6823d9bfe) | [87](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/87/)       | [87-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/87/junit-reports-with-handlebars/testSuitesOverview.html) | 49862 | 49540       | 49540 | 0 | 322(jbatch)       | jbatch will run from the next job |
| 03/18/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [104](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/104/)       | [104-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/104/junit-reports-with-handlebars/testSuitesOverview.html) | 46958 | 46958       | 46958 | 0 | 0       | moved porting tck runs to standalone-tck-run job |
| 03/21/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [106](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/106/)       | [106-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run/106/junit-reports-with-handlebars/testSuitesOverview.html) | 46958 | 46958       | 46958 | 0 | 0       |  |





### CTS Web Profile:

[https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web)


| Test Run on(mm/dd/yyyy)        | GF Build    | TCK build  | Result Build | JUnit Report |Total Tests | Test Run | Test Passed | Test Failed | Test Skipped | Comments |
| ---------------|:-------------:| -----:|---------------|:-------------:| -----:|-------------|:-------------:| -----:|---------------|:-------------:|
| 03/06/2019     | [124](https://jenkins.eclipse.org/glassfish/job/glassfish/job/EE4J_8/124) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/da29c5b18234602973951974ebf3f1b6823d9bfe) | [58](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/58/)       | [58-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/58/junit-reports-with-handlebars/testSuitesOverview.html) | 22235 | 21971       | 21971 | 0 | 264(connector)       | connector will run from the next job |
| 03/18/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [68](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/68/)       | [68-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/68/junit-reports-with-handlebars/testSuitesOverview.html) | 19480 | 19480       | 19480 | 0 | 0       | moved porting tcks to standalone-tck-run job |
| 03/20/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [69](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/69/)       | [69-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/jakartaeetck-nightly-run-web/69/junit-reports-with-handlebars/testSuitesOverview.html) | 19480 | 19480       | 19480 | 0 | 0       |  |







### Standalone TCK:

[https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/)


| Test Run on(mm/dd/yyyy)        | GF Build    | TCK build  | Result Build | JUnit Report |Total Tests | Test Run | Test Passed | Test Failed | Test Skipped | Comments |
| ---------------|:-------------:| -----:|---------------|:-------------:| -----:|-------------|:-------------:| -----:|---------------|:-------------:|
| 03/06/2019     | [124](https://jenkins.eclipse.org/glassfish/job/glassfish/job/EE4J_8/124) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/da29c5b18234602973951974ebf3f1b6823d9bfe) | [106](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/106/)       | [106-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/106/junit-reports-with-handlebars/testSuitesOverview.html) | 18963 | 18963       | 18963 | 0 | 0       |  |
| 03/13/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [126](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/126)       | [126-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/126/junit-reports-with-handlebars/testSuitesOverview.html) | 21957 | 21957       | 21957 | 0 | 0       | Added porting kit TCKs to the run |
| 03/20/2019     | [master/18](https://jenkins.eclipse.org/glassfish/job/glassfish/job/master/18) | [revision commit](https://github.com/eclipse-ee4j/jakartaee-tck/commit/41b0ed508f9d715f04d97c7209567c163a44fb63) | [127](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/127)       | [127-JUnit](https://jenkins.eclipse.org/jakartaee-tck/job/standalonetck-nightly-build-run/127/junit-reports-with-handlebars/testSuitesOverview.html) | 22278 | 22278       | 22278 | 12 | 0       | Added javamail TCK(321 tests) starting from this run. 12 tests in javamail-tck failed : [Issue](https://github.com/eclipse-ee4j/javamail-tck/issues/3) |
