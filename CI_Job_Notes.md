# The Jakarta TCK CI Jobs

## Jeninks Pipeline Usage and Tips

* When trying to debug a maven build in a job using -X, make sure to also specify -DskipSBOM or else your console log will fill with verbose sbom generation garbage.

## EE 11

* https://ci.eclipse.org/jakartaee-tck/job/11/job/jakarta-cdi-ee-tck-dist/
  * This creates a release of the CDI EE Tck.

