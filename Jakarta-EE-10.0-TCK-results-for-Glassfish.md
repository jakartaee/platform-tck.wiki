## Date : 2022-09-20 (GF7 M8 nightly) https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-M8.zip
### Jakarta REST 3.1.2(service release) TCK results

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  [Jakarta REST 3.1.2](https://download.eclipse.org/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-restful-ws-tck-3.1.2.zip) |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/29/ | 11  | Full |  |
|  [Jakarta REST 3.1.2](https://download.eclipse.org/ee4j/jakartaee-tck/jakartaee10/staged/eftl/jakarta-restful-ws-tck-3.1.2.zip) |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/21/ | 17  | Full |  |

## Date : 2022-09-15 (GF 7 nightly)
### XML Binding 4.0 Standalone TCK results

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  [JAXB/XML Binding](https://download.eclipse.org/jakartaee/xml-binding/4.0/jakarta-xml-binding-tck-4.0.0.zip) |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/179/ | 11  | Full |  |
|  [JAXB/XML Binding](https://download.eclipse.org/jakartaee/xml-binding/4.0/jakarta-xml-binding-tck-4.0.0.zip) |  0 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/180/ | 17 | Full |
|  JAXWS |  0 | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-certification/25/ | 11 | Full |




## Date : 2022-09-13 (GF 7 M8)
### XML Binding 4.0 Standalone TCK results

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  [JAXB/XML Binding](https://download.eclipse.org/jakartaee/xml-binding/4.0/jakarta-xml-binding-tck-4.0.0.zip) |  16  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/177/ | 11  | Full | https://github.com/eclipse-ee4j/jaxb-tck/issues/78 failures due to https://www.w3.org/blog/2022/07/redirecting-to-https-on-www-w3-org described change to redirect http to https |
|  [JAXB/XML Binding](https://download.eclipse.org/jakartaee/xml-binding/4.0/jakarta-xml-binding-tck-4.0.0.zip) |  16 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/176/ | 17  |  Full | https://github.com/eclipse-ee4j/jaxb-tck/issues/78 failures due to https://www.w3.org/blog/2022/07/redirecting-to-https-on-www-w3-org described change to redirect http to https|


## Date : 2022-08-25 (GF 7 M8)

### Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/139/  | 11  | Full|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/140/, https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/141/  | 17  | Full|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/48/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/49/  | 17  | Web|  |


GF bundle used are https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-M8.zip, https://download.eclipse.org/ee4j/glassfish/web-7.0.0-M8.zip



### Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/39/ | 17  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/40/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/41/ | 17  |  Web |  |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/122/ | 11  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/123/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/124 | 11  |  Web |  |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/17/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/18/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/29/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/30/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/44/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/45/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/17/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/18/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/97/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/98/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/17/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/18/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/25/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/26/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/19/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/20/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/32/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/33/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/18/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/19/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/21/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/22/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/13/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/35/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/36/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/105/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/104/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/80/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/81/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/173/ | 11  | Full| | |
|  JAXB |  0 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/174/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/226/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/227/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/228/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/229/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/198/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/199/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/202/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/201/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/368/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/369/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/370/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/371/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/41/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/42/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/23/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/24/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/60/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/61/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/26/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/27/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/60/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/61/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/22/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/23/ | 17  |  Web | |

GF bundle used are https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-M8.zip, https://download.eclipse.org/ee4j/glassfish/web-7.0.0-M8.zip



## Date : 2022-08-23 (Post issue https://github.com/eclipse-ee4j/glassfish/issues/24085 fix , re-run of failed TCKs)

### Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/118/ | 11  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/119/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/120 | 11  |  Web |  |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/30/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/31/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/21/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/22/ | 11  |  Web | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/222/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/223/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/224/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/225/ | 17  |  Web | |


## Date : 2022-08-22

### Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/134/  | 11  | Full|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/135/, https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/136/  | 17  | Full|   |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/44/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/45/  | 17  | Web| |

### Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/32/ | 17  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/33/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/34/ | 17  |  Web |  |
|  Concurrency |  6  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/110/ | 11  | Full| |
|  Concurrency |  6  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/111/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/112 | 11  |  Web |  |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/15/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/16/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/27/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/28/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/42/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/43/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/15/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/16/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/95/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/96/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/15/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/16/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/23/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/24/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/17/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/18/ | 17  |  Web | |
|  CDI |  512  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/28/ | 11  |  Full | |
|  CDI |  453  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/29/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/18/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/19/ | 17  |  Web | |
|  CDI Model |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/19/ | 11  |  Full | |
|  CDI Model |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/20/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/13/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/32/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/33/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/102/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/103/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/78/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/79/ | 17  |  Full | |
|  JAXB |  0 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/171/ | 11  | Full| | |
|  JAXB |  0 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/172/ | 17  |  Full | |
|  BV TCK porting kit |  42  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/216/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/217/ | 17  |  Full | |
|  BV TCK porting kit |  42  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/218/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/219/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/192/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/193/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/197/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/195/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/363/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/364/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/365/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/366/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/37/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/38/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/21/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/22/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/58/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/59/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/24/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/25/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/58/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/59/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/20/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/21/ | 17  |  Web | |

## Date : 2022-08-18

### Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/132/  | 11  | Full|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/133/  | 17  | Full|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/41/, https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/43/  | 11  | Web|  |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/42/  | 17  | Web|  |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip, https://download.eclipse.org/ee4j/glassfish/web-7.0.0-SNAPSHOT-nightly.zip

### Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/29/ | 17  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/30/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/30/ | 17  |  Web |  |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/107/ | 11  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/108/, https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/109 | 11  |  Web |  |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/13/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/25/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/26/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/40/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/41/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/13/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/93/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/94/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/13/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/21/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/22/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/15/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/16/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/26/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/27/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/16/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/17/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/12/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/13/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/11/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/12/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/30/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/31/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/98/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/99/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/76/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/77/ | 17  |  Full | |
|  JAXB |  16  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/169/ | 11  | Full| | |
|  JAXB |  16 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/170/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/206/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/207/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/208/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/209/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/188/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/189/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/190/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/191/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/359/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/360/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/361/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/362/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/35/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/36/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/19/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/20/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/56/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/57/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/22/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/23/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/56/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/57/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/18/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/19/ | 17  |  Web | |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip, https://download.eclipse.org/ee4j/glassfish/web-7.0.0-SNAPSHOT-nightly.zip


## Date : 2022-08-09

### Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/126/  | 11  | Full| job aborted due to timeout, issue link - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1110|
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/125/  | 17  | Full| job aborted due to timeout issue link - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1110|
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/39/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/40/  | 17  | Web| |

### Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/23/ | 17  | Full| |
|  Concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/24/ | 17  |  Web |  |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/97/ | 11  | Full| |
|  Concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/98/ | 11  |  Web |  |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/11/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/12/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/23/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/24/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/40/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/41/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/11/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/12/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/91/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/92/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/11/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/12/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/19/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/20/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/13/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/14/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/24/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/25/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/14/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/15/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/10/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/11/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/9/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/28/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/29/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/96/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/97/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/74/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/75/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/167/ | 11  | Full| | |
|  JAXB |  0 | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/168/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/199/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/200/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/201/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/202/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/184/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/185/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/186/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/187/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/355/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/356/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/357/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/358/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/33/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/34/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/17/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/18/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/54/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/55/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/20/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/21/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/54/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/55/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/16/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/17/ | 17  |  Web | |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip, https://download.eclipse.org/ee4j/glassfish/web-7.0.0-SNAPSHOT-nightly.zip

## Date : 2022-08-01

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/120/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/121/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/35/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/36/  | 17  | Web| |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

###  Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/21/ | 17  | Full| |
|  Concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/22/ | 17  |  Web | https://github.com/eclipse-ee4j/glassfish/issues/24059 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/94/ | 11  | Full| |
|  Concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/95/ | 11  |  Web | https://github.com/eclipse-ee4j/glassfish/issues/24059  |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/9/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/21/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/22/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/38/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/39/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/9/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/89/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/90/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/9/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/17/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/18/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/11/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/12/ | 17  |  Web | |
|  CDI 4.0.5 |  3  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/20/ | 11  |  Full | https://github.com/eclipse-ee4j/glassfish/issues/24059 |
|  CDI 4.0.5 |  3  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/21/ | 11  |  Web | https://github.com/eclipse-ee4j/glassfish/issues/24059  |
|  CDI 4.0.5 |  3  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/9/ | 17  |  Full | https://github.com/eclipse-ee4j/glassfish/issues/24059 |
|  CDI 4.0.5 |  3  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/10/ | 17  |  Web |https://github.com/eclipse-ee4j/glassfish/issues/24059  |
|  CDI 4.0.7 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/22/ | 11  |  Full | |
|  CDI 4.0.7 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/23/ | 11  |  Web |  |
|  CDI 4.0.7 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/11/ | 17  |  Full |  |
|  CDI 4.0.7 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/12/ | 17  |  Web |  |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/7/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/8/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/7/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/8/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/26/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/27/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/94/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/95/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/72/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/73/ | 17  |  Full | |
|  JAXB |  16  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/165/ | 11  | Full| test failures with root cause of URL redirection from http://www.w3.org/2005/05/xmlmime to https://www.w3.org/2005/05/xmlmime broken  |
|  JAXB |  16  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/166/ | 17  |  Full | test failures with root cause of URL redirection from http://www.w3.org/2005/05/xmlmime to https://www.w3.org/2005/05/xmlmime broken  |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/195/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/196/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/197/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/198/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/180/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/181/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/182/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/183/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/351/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/352/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/353/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/354/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/31/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/32/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/15/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/16/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/52/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/53/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/18/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/19/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/52/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/53/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/14/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/15/ | 17  |  Web | |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

## Date : 2022-07-29


### Standalone Concurrency 3.0.2 TCKs 

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/14/ | 17  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/15/ | 17  |  Web | |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/86/ | 11  | Full| |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/87/ | 11  |  Web |  |

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

## Date : 2022-07-25 and 2022-07-26

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/118/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/119/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/33/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/34/  | 17  | Web| |

###  Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/7/ | 17  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/8/ | 17  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/73/ | 11  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/74/ | 11  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/7/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/8/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/19/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/20/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/36/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/37/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/7/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/8/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/87/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/88/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/7/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/8/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/15/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/16/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/9/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/10/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/17/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/18/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/7/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/8/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/5/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run/6/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/5/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/6/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/24/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/25/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/92/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/93/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/70/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/71/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/163/ | 11  | Full| | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/164/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/191/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/192/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/193/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/194/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/176/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/177/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/178/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/179/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/347/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/348/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/349/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/350/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/29/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/30/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/13/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/14/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/50/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/51/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/16/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/17/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/50/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/51/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/12/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/13/ | 17  |  Web | |




## Date : 2022-07-18 and 2022-07-19

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/116/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/117/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/31/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/32/  | 17  | Web| |

###  Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/5/ | 17  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/6/ | 17  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/71/ | 11  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/72/ | 11  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/3/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/4/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/17/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/18/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/34/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/35/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/5/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/6/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/85/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/86/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/5/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/6/ | 17  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/13/ | 11  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run/14/ | 11  |  Web | |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/7/ | 17  | Full| |
|  REST 3.1.1 |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-3.1.1-glassfish-run-jdk17/8/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/15/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/16/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/5/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/6/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run//1/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run//2/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/3/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-jdk17/4/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/23/ | 11  | Full| | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/22/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/90/ | 11  | Full| | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/91/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/68/ | 11  | Full| | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/69/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/161/ | 11  | Full| | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/162/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/187/ | 11  | Full| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/188/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/189/ | 11  | Web| | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/190/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/172/ | 11  | Full| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/173/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/174/ | 11  | Web| | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/175/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/342/ | 11  | Full| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/343/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/344/ | 11  | Web| | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/345/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/27/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/28/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/11/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/12/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/48/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/49/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/14/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/15/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/48/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/49/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/10/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/11/ | 17  |  Web | |







## Date : 2022-07-11 and 2022-07-12

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/114/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/115/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/29/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/30/  | 17  | Web| |

###  Weekly Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/3/ | 17  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/4/ | 17  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/69/ | 11  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/70/ | 11  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/3/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/4/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/15/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/16/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/32/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/33/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/3/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/4/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/83/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/84/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/3/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/4/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/13/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/14/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/3/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/4/ | 17  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-cert/1/ | 11  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-cert/2/ | 11  |  Web | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-cert-jdk17/1/ | 17  |  Full | |
|  CDI Model |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-model-tck-glassfish-run-cert-jdk17/2/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/20/ | 11  | Full| |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/21/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/86/ | 11  | Full| |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/87/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/66/ | 11  | Full| |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/67/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/159/ | 11  | Full| |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/160/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/183/ | 11  | Full| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/184/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/185/ | 11  | Web| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/186/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/168/ | 11  | Full| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/169/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/170/ | 11  | Web| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/171/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/338/ | 11  | Full| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/339/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/340/ | 11  | Web| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/341/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/25/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/26/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/9/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/44/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/45/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/10/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/11/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/46/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/47/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/8/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/9/ | 17  |  Web | |





## Date : 2022-07-05 and 2022-07-04

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/110/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/111/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/27/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/28/  | 17  | Web| |



### Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/1/ | 17  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run-jdk17/2/ | 17  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/67/ | 11  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/68/ | 11  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/1/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run-jdk17/2/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/13/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/14/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/30/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/31/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/1/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run-jdk17/2/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/81/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/82/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/1/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run-jdk17/2/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/11/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert/12/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/1/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-cert-jdk17/2/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/19/ | 11  | Full| |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/20/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/82/ | 11  | Full| |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/83/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/64/ | 11  | Full| |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/65/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/157/ | 11  | Full| |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/158/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/179/ | 11  | Full| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/180/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/181/ | 11  | Web| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/182/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/164/ | 11  | Full| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/165/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/166/ | 11  | Web| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/167/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/334/ | 11  | Full| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/335/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/336/ | 11  | Web| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/337/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/23/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/24/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/7/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/8/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/40/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/41/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/8/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/9/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/44/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/6/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/7/ (Incomplete due to job hanging) | 17  |  Web | |




## Date : 2022-06-28 and 2022-06-29

###  Weekly Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/107/  | 11  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/108/  | 17  | Full| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/24/  | 11  | Web| |
|  Platform TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/25/  | 17  | Web| |



### Standalone TCKs and Porting kit runs required for Platform TCK

|TCK Name | Failure count | TCK run Job link(s) | JDK | Profile | comments |
| ----------- | ----------- | ----------- | ------------ | ------------  | ------------ |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/58/ | 17  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/59/ | 17  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  Concurrency |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/56/ | 11  | Full| |
|  Concurrency |  17  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/57/ | 11  |  Web | issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053#issuecomment-1167318736 |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/11/ | 17  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/12/ | 17  |  Web | |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/13/ | 11  | Full| |
|  JSONP |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonp-tck-glassfish-run/14/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/26/ | 11  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/27/ | 11  |  Web | |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/28/ | 17  | Full| |
|  JSONB |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/29/ | 17  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/77/ | 11  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/78/ | 11  |  Web | |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/79/ | 17  | Full| |
|  REST |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-rest-tck-glassfish-run/80/ | 17  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/21/ | 11  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/22/ | 11  |  Web | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/5/ | 17  |  Full | |
|  Security |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/6/ | 17  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/38/ | 11  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run/39/ | 11  |  Web | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/6/ | 17  |  Full | |
|  Authentication |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-authentication-tck-glassfish-run-jdk17/7/ | 17  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/42/ | 11  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/43/ | 11  |  Web | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/4/| 17  |  Full | |
|  Faces |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/5/ | 17  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/40/ | 11  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run/41/ | 11  |  Web | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/9/ | 17  |  Full | |
|  CDI |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-cdi-tck-glassfish-run-jdk17/10/ | 17  |  Web | |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/18/ | 11  | Full| |
|  Batch |  0  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-batch-tck-glassfish-run/17/ | 17  |  Full | |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/78/ | 11  | Full| |
|  Activation |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaf-tck/job/master/78/ | 17  |  Full | |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/60/ | 11  | Full| |
|  Mail |  0  | https://ci.eclipse.org/jakartaee-tck/job/mail-tck/job/master/61/ | 17  |  Full | |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/155/ | 11  | Full| |
|  JAXB |  0  | https://ci.eclipse.org/jakartaee-tck/job/jaxb-tck/job/master/156/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/175/ | 11  | Full| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/176/ | 17  |  Full | |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/177/ | 11  | Web| |
|  BV TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/178/ | 17  |  Web | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/160/ | 11  | Full| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/161/ | 17  |  Full | |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/162/ | 11  | Web| |
|  DI TCK porting kit |  0  | https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/163/ | 17  |  Web | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/326/ | 11  | Full| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/327/ | 17  |  Full | |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/332/ | 11  | Web| |
|  Debugging TCK |  0  | https://ci.eclipse.org/jakartaee-tck/job/debugging-support-for-other-languages-tck/job/master/333/ | 17  |  Web | |



## Date : 2022-06-22

### BV TCK Porting kit Full Profile results on JDK17
https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/174/ (0 failures)


### BV TCK Porting kit Full Profile results on JDK11 
https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/173/ (0 failures)


## Date : 2022-06-21

### CDI TCK Porting kit Full Profile results on JDK17
https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/198/#showFailuresLink (12 failures)


### CDI TCK Porting kit Full Profile results on JDK11
https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/197/#showFailuresLink (28 failures)


### Platform TCK Web profile results on JDK11

eftl-jakartaeetck-run-web-100/22 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/22/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1893/testReport/) (0 failures)


### Platform TCK Web profile results on JDK17

eftl-jakartaeetck-run-web-100/23 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/23/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1894/testReport/) (0 failures)



### Platform TCK Full Profile results on JDK11 

eftl-jakartaeetck-run-100/103 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/103/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1891/testReport/) ([1 appclient signature test failure](https://github.com/eclipse-ee4j/glassfish/issues/24014))




### Platform TCK Full Profile results on JDK17 

eftl-jakartaeetck-run-100/104 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/104/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1892/testReport/) ([1 appclient signature test failure](https://github.com/eclipse-ee4j/glassfish/issues/24014))

### New Standalone TCKs for Platform Compatibility

|Test Suites/TCKs | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Concurrency Standalone TCK Full Profile run |  31  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/ | discussion link - https://www.eclipse.org/lists/glassfish-dev/msg01304.html, more work needs to be done at GF for concurrency 3.0 support, tracking issue link https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053 |
| Total failure count |   31 |  | |







## Date : 2022-06-14

### DI TCK Porting kit Full Profile results on JDK17 
https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/150/testReport/ (1 failures)


### DI TCK Porting kit Full Profile results on JDK11 
https://ci.eclipse.org/jakartaee-tck/job/ditck-porting/job/master/149/testReport/ (1 failures)


### New Standalone TCKs for Platform Compatibility

|Test Suites/TCKs | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| JSONB Standalone TCK Web Profile |  0  |  |  |
| Concurrency Standalone TCK Full Profile run |  31  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/ | discussion link - https://www.eclipse.org/lists/glassfish-dev/msg01304.html, more work needs to be done at GF for concurrency 3.0 support, tracking issue link https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053 |
| Faces Standalone TCK (Full & Web) |  0  | JDK11 full profile run : https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/40/, JDK11 Web Profile run : https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run/39/, JDK17 Full profile run : https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/1/, JDK17 Web profile run : https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-faces-tck-glassfish-run-jdk17/2 |  All tests pass in JDK11 & JDK17  |
| Security Standalone TCK (Full & Web, JDK11 & JDK17) |  0  | JDK11 Web profile https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/18/, JDK11 Full profile https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/17/, JDK17 Full Profile run : https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/1/, JDK17 Web Profile run: https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run-jdk17/2 | All tests pass in JDK11 & JDK17  |
| Authentication Standalone TCK (Full & Web) |  0  |  |  New Authentication TCK service release is expected, PR https://github.com/jakartaee/authentication/pull/167 merged, related issue https://github.com/jakartaee/authentication/issues/166  |
| Total failure count |   31 |  | |



### CDI TCK Porting kit Full Profile results on JDK17
https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/190/#showFailuresLink (23 failures)


### CDI TCK Porting kit Full Profile results on JDK11
https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/189/#showFailuresLink (31 failures)


### Platform TCK Web profile results on JDK17 

eftl-jakartaeetck-run-web-100/20 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/20/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1882/testReport/)

|Tests | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Concurrency Standalone TCK Web Profile run |  2 concurrency signature failures  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1882/#showFailuresLink |  https://github.com/eclipse-ee4j/glassfish/issues/23963 |
| Total failure count |   2 |  | |

### Platform TCK Web profile results on JDK11

eftl-jakartaeetck-run-web-100/19 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/19/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1881/testReport/)

|Tests  | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Concurrency Standalone TCK Web Profile run |  2 concurrency signature failures  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1881/#showFailuresLink |  https://github.com/eclipse-ee4j/glassfish/issues/23963 |
| Total failure count |   2 |  | |

### BV TCK Porting kit Full Profile results on JDK17
https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/166/ (6 failures)


### BV TCK Porting kit Full Profile results on JDK11 
https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/165/ (6 failures)

## Date : 2022-06-13

### Platform TCK Full Profile results on JDK11 (All tests pass)

eftl-jakartaeetck-run-100/98 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/98/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1879/testReport/)




### Platform TCK Full Profile results on JDK17 (All tests pass)

eftl-jakartaeetck-run-100/99 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/99/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1880/testReport/)





## Date : 2022-06-07

### Platform TCK Full Profile results on JDK17 (All tests pass)

eftl-jakartaeetck-run-100/90 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/90/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1866/testReport/)

Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1866/#showFailuresLink (0 failures)


### Platform TCK Full Profile results on JDK11 (All tests pass)

eftl-jakartaeetck-run-100/89 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/89/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1865/testReport/)

Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1865/#showFailuresLink (0 failures)


### Platform TCK Web profile results on JDK17 

eftl-jakartaeetck-run-web-100/18 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/18/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1869/testReport/)

|Tests | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Concurrency Standalone TCK Full Profile run |  2 concurrency signature failures  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1869/#showFailuresLink |  https://github.com/eclipse-ee4j/glassfish/issues/23963 |
| Total failure count |   2 |  | |

### Platform TCK Web profile results on JDK11

eftl-jakartaeetck-run-web-100/17 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/17/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1868/testReport/)

|Tests  | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Concurrency Standalone TCK Full Profile run |  2 concurrency signature failures  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1868/#showFailuresLink |  https://github.com/eclipse-ee4j/glassfish/issues/23963 |
| Total failure count |   2 |  | |


### New Standalone TCKs for Platform Compatibility

|Test Suites/TCKs | Failure count | TCK run Job/Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| JSONB Standalone TCK Web Profile |  2  |  | TCK challenge at https://github.com/eclipse-ee4j/jsonb-api/issues/326  |
| Concurrency Standalone TCK Full Profile run |  31  | https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/ | discussion link - https://www.eclipse.org/lists/glassfish-dev/msg01304.html, more work needs to be done at GF for concurrency 3.0 support, tracking issue link https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053 |
| Faces Standalone TCK (Full & Web) |  4 failures  |  | https://github.com/eclipse-ee4j/glassfish/issues/23960 New Faces TCK service release is expected  |
| Security Standalone TCK (Full & Web, JDK11 & JDK17) |  0  | Web profile https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/18/, Full profile https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-security-tck-glassfish-run/17/ | All tests pass in JDK11 & JDK17  |
| Authentication Standalone TCK (Full & Web) |  0  |  |  New Authentication TCK service release is expected, Pending PR https://github.com/jakartaee/authentication/pull/167, related issue https://github.com/jakartaee/authentication/issues/166  |
| Total failure count |   37 |  | |

### Porting kits for Glassfish JDK11

|Test suites/ TCKs | Failure count | TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| BV TCK porting kit |  NA  | https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/ | blocked by Jboss nexus repository timeout - https://gist.github.com/scottmarlow/c77b1ad7ec0f68a234af3d46b54fe4c5).  |
| CDI TCK porting kit |  NA  | https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/165 | (blocked by Jboss nexus repository timeout - https://gist.github.com/scottmarlow/c77b1ad7ec0f68a234af3d46b54fe4c5). |
| Total failure count |    |  | |



## Date : 2022-06-01

### Platform TCK Web profile results on JDK17


eftl-jakartaeetck-run-web-100/16 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/16/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1862/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1862/#showFailuresLink (2 concurrency signature failures, tracking issue https://github.com/eclipse-ee4j/glassfish/issues/23963)


## Date : 2022-06-01

### Porting kit for Glassfish on JDK11

BV TCK porting kit: https://ci.eclipse.org/jakartaee-tck/job/bvtck-porting/job/master/ (blocked by Jboss nexus repository timeout - https://gist.github.com/scottmarlow/c77b1ad7ec0f68a234af3d46b54fe4c5).

CDI TCK porting kit: https://ci.eclipse.org/jakartaee-tck/job/cditck-porting/job/master/165 (blocked by Jboss nexus repository timeout - https://gist.github.com/scottmarlow/c77b1ad7ec0f68a234af3d46b54fe4c5).



### Date : 2022-06-01

JSONB Standalone TCK Web Profile run: https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-jsonb-tck-glassfish-run/18/org.glassfish$glassfish.jsonb-tck/ ( 2 failures, discussion at issue comment- https://github.com/eclipse-ee4j/jsonb-api/issues/326#issuecomment-1143325575)

Concurrency Standalone TCK Full Profile run: https://ci.eclipse.org/jakartaee-tck/job/10/job/jakarta-concurrency-tck-glassfish-run/8/ (31 failures, tracking issue links https://github.com/eclipse-ee4j/glassfish/issues/23963, https://github.com/eclipse-ee4j/jakartaee-tck/issues/1053)

## Date : 2022-06-01

### Platform TCK Web profile results on JDK11


eftl-jakartaeetck-run-web-100/15 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/15/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1861/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1861/#showFailuresLink (2 concurrency signature failures, tracking issue https://github.com/eclipse-ee4j/glassfish/issues/23963)


## Date : 2022-06-01

### Platform TCK results on JDK17


eftl-jakartaeetck-run-100/87 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/87/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1860/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1860/#showFailuresLink (4 failures, tracking issue https://github.com/eclipse-ee4j/jakartaee-tck/issues/1052)


## Date : 2022-05-31

### Platform TCK results on JDK11


eftl-jakartaeetck-run-100/86 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/86/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1859/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1859/#showFailuresLink (4 failures, issue link - https://github.com/eclipse-ee4j/jakartaee-tck/issues/1052)

Standalone Security TCK failures with glassfish 7-M5 https://github.com/eclipse-ee4j/glassfish/issues/23959 ( failures resolved with GF nightly build of 2022-06-01)
* ee.jakarta.tck.security.test.OpenIdWithELIT.testOpenIdConnect, 
* ee.jakarta.tck.security.test.OpenIdWithELIT.testOpenIdConnect, 
* ee.jakarta.tck.security.test.InvalidRedirectURIIT.testOpenIdConnect

Standalone Faces TCK failures with glassfish 7-M5 https://github.com/eclipse-ee4j/glassfish/issues/23960
* ee.jakarta.tck.faces.test.servlet30.ajax.Issue1817IT.testAjaxUIRepeat
* ee.jakarta.tck.faces.test.javaee8.websocket.Issue4332IT.testWebsocketAfterPostback


## Date : 2022-05-24

### Platform TCK Web profile results on JDK17


eftl-jakartaeetck-run-web-100/11 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/11/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1836/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1836/#showFailuresLink (37 failures)


## Date : 2022-05-24

### Platform TCK Web profile results on JDK11


eftl-jakartaeetck-run-web-100/9 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/9/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1833/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1833/#showFailuresLink ( 96 failures)


## Date : 2022-05-23

### Platform TCK Full profile results on JDK11


eftl-jakartaeetck-run-100/71 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/71/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1830/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1830/#showFailuresLink (94 failures)


## Date : 2022-05-23

### Platform TCK Full profile results on JDK17


eftl-jakartaeetck-run-100/72 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/72/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1831/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1831/#showFailuresLink (38 failures)



## Date : 2022-05-23

### Platform TCK Full profile results on JDK11


eftl-jakartaeetck-run-100/7 with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1830/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1830/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1830/#showFailuresLink (94 failures seen with ejb30)

## Date : 2022-05-17

### Platform TCK Web profile results on JDK11


eftl-jakartaeetck-run-web-100/7 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/7/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1815/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1815/#showFailuresLink (369 failures seen with ejb30, ejb32, jsonp test suites)



## Date : 2022-05-16

### Platform TCK Full profile results on JDK11


eftl-jakartaeetck-run-100/63 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/63/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1813/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1813/#showFailuresLink (493 failures seen with jsonp, ejb30, ejb32 test suites)

Note we are getting further with jsonp but now are seeing failures mentioned in https://github.com/eclipse-ee4j/glassfish/issues/23892

## Date : 2022-05-16

### Platform TCK Full profile results on JDK17


eftl-jakartaeetck-run-100/64 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/64/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1814/testReport/)


Failure link - https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1814/#showFailuresLink (437 failures seen with jsonp, ejb30 test suites)


## Date : 2022-05-11

### Platform TCK Full profile results on JDK11

eftl-jakartaeetck-run-100/48 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/48/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1785/testReport/)
+
(https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/49 - rerun jdbc_appclient suite to get passing results)

|Test group   |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Total       |     922     | | |
| ejb30       |   613 | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/962 will fix them for ejb30/lite/appexception, the same changes will be made for other ejblitejsf vehicle failures |
| jta  |    27   | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces |
| jsonp.pluggability.jsonprovidertests | 72      | | https://gist.github.com/scottmarlow/bc6f9cbad4821a6775828dbbf900866c + https://github.com/eclipse-ee4j/glassfish/issues/23892 + https://www.eclipse.org/lists/glassfish-dev/threads.html#01281(java.security.AccessControlException: access denied ("jakarta.xml.ws.WebServicePermission" "CTSPermission3_name"), ClassNotFoundException: org.glassfish.wasp.runtime.ProtectedFunctionMapper$1 not found by org.glassfish.wasp.was) |
| ejb32.lite.timer | 170  | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/962 will fix them for ejb30/lite/appexception, the same changes will be made for other ejblitejsf vehicle failures |
| jacc   |  40     | | StackOverflowError + number of checkPermission failures https://gist.github.com/scottmarlow/67a2c64b88f8453a622931235c12ad4e| 

### Platform TCK Full profile results on JDK17

2268 total test failures (previous week had 5551 failures).

### Platform TCK Web profile results on JDK11

https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/4/
Pipeline Job : https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1800/

Glassfish Bundle : https://download.eclipse.org/ee4j/glassfish/web-7.0.0-SNAPSHOT-nightly.zip

|Test group   |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Total       |     726     | | |
| ejb30       |   525 | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/962 will fix them for ejb30/lite/appexception, the same changes will be made for other ejblitejsf vehicle failures |
| jsonp.pluggability.jsonprovidertests | 36      | |  |
| ejb32.lite.timer | 114  | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/962 will fix them for ejb30/lite/appexception, the same changes will be made for other ejblitejsf vehicle failures |
| jacc   |  24     | | | 

### Standalone TCK results on JDK11

CI Job: 
[eftl-standalonetck-certification/8/] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1789/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1789/testReport/)

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| websocket |  1  | intermittent failure, test passed for websocket spec CCR with tyrus |   |
| Total |  1  |  | |

### Standalone TCK results on JDK17

CI Job: 
[eftl-standalonetck-certification/9/] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1790/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1790/testReport/)

Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 



Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| connector |  132  |  deployment failed after timeout |   |
| Total |  132  |  | |


## Date : 2022-05-03

### Platform TCK Full profile results on JDK11

eftl-jakartaeetck-run-100/43 with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/43](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1779/testReport/)

|Test group   |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Total       |     944     | | |
| ejb30       |   613 | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces |
| integration/sec/secbasicssl/Client.java\#test_login_basic_over_ssl |  1  | | org.glassfish.wasp.WaspException: PWC6033: Error in Javac compilation for JSP (https://github.com/eclipse-ee4j/jakartaee-tck/issues/960 + https://gist.github.com/scottmarlow/a2106ac3fd0d8fd5e124f1e6804b392e + https://www.eclipse.org/lists/jsp-dev/msg00303.html) |
| jsp       |    10   | | java.lang.ClassCastException: class org.glassfish.wasp.runtime.ELContextWrapper cannot be cast to class org.glassfish.wasp.runtime.ELContextImpl (org.glassfish.wasp.runtime.ELContextWrapper and org.glassfish.wasp.runtime.ELContextImpl are in unnamed module  (https://github.com/eclipse-ee4j/glassfish/issues/23931 + https://gist.github.com/scottmarlow/841b30e370ea8caa75f2ba16aef77f05 + https://www.eclipse.org/lists/jsp-dev/msg00303.html)|
| webservices12  |    11   | | ClassNotFoundException:com.sun.ts.tests.webservices12.ejb.annotations.WSEjbWebServiceRefWithNoDDsTest.Client|
| jta  |    27   | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces |
| jsonp.pluggability.jsonprovidertests | 72      | | https://gist.github.com/scottmarlow/bc6f9cbad4821a6775828dbbf900866c |
| ejb32.lite.timer | 170  | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces |
| jacc   |  40     | | StackOverflowError + number of checkPermission failures https://gist.github.com/scottmarlow/67a2c64b88f8453a622931235c12ad4e| 


### Platform TCK Web Profile results on JDK11

eftl-jakartaeetck-run-web-100/3/ with [https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-web-100/3/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1773/testReport/)

|Test group   |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| Total       |     736     | | |
| com.sun.ts.tests.ejb30 | 649 | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces failures|
| com.sun.ts.tests.jsonp.pluggability.jsonprovidertests | 36 | | |
| com.sun.ts.tests.jta.ee.transactional.Client | 27 | switch from .jsp to .xhtml https://www.eclipse.org/lists/faces-dev/msg00250.html| Faces failures|
| com.sun.ts.tests.jacc.web | 24 |  | | Authorization 


## Date : 2022-04-25

### Standalone TCK results

CI Job: 
[eftl-standalonetck-build-run-100/109] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1763/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1763/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1763/pipeline


Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| jsp |  4  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1763/nodes/55/steps/145/log/?start=0 |  https://github.com/eclipse-ee4j/jakartaee-tck/pull/940#issuecomment-1108773460, awaiting glassfish changes and new release |
| jaspic |  106  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1763/nodes/53/steps/127/log/?start=0 | GF re-start domain issue |
| Total |  4  |  | |


Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results doesn't capture these TCK's.



## Date : 2022-04-25

### Standalone TCK results

CI Job: 
[eftl-standalonetck-build-run-100/108] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1762/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1762/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1762/pipeline


Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 



TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| jsp |  4  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1762/nodes/55/steps/133/log/?start=0 | https://github.com/eclipse-ee4j/jakartaee-tck/pull/940#issuecomment-1108773460, awaiting glassfish changes and new release|
| Total |  4  |  | |


Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results doesn't capture these TCK's.




## Date : 2022-04-25


### Platform TCK Full profile results


CI Job: 

[eftl-jakartaeetck-run-100/34] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1758/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1758/testReport/)




Pipeline URL:
 
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1758/pipeline (986 failures)




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK11


Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results doesn't capture these TCK's.



## Date : 2022-04-25


### Platform TCK Full profile results


CI Job: 
[eftl-jakartaeetck-run-100/35] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1759/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1759/testReport/)



Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1759/pipeline (5,551 failures, Post 15 hour job run timeout completion, job got aborted)


Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17

Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results doesn't capture these TCK's.



### Platform TCK Web Profile results


CI Job: 
[eftl-jakartaeetck-run-web-100/2] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1761/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1761/testReport/)



Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1761/pipeline (757 failures)


Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK11

Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results doesn't capture these TCK's.



## Date : 2022-04-18

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/104] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1750/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/artifact/build_standalone-tcks.log 



Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| connector |  132  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/artifact/connectortck.log | |
| el |  4  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/artifact/eltck.log | issue: https://github.com/eclipse-ee4j/glassfish/issues/23900  |
| JASPIC |  106  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/artifact/jaspictck.log | |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1750/artifact/securityapitck.log | TCK has been marked for removal, |
| Total failure count |  310  |  | |


Note:
batch, concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results don't capture those TCK's.



## Date : 2022-04-18

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/103] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1749/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1749/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1749/artifact/build_standalone-tcks.log 




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 



TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| el |  4  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1749/artifact/eltck.log |issue https://github.com/eclipse-ee4j/glassfish/issues/23900  |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1749/artifact/securityapitck.log | |
| Total failure count |  1073  |  | |


Note:
concurrency, jaxrs, jsf, jsonb, jsonp, securityapi TCKs have been migrated from Jakarta EE TCK repo and results don't capture those TCK's.




## Date : 2022-04-17


### Platform TCK results


CI Job: 

[eftl-jakartaeetck-run-100/29] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1746/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1735/testReport/)




Pipeline URL:
 
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1746/pipeline (2,096  failures)




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK11


Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| ejb30/bb|  109  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/102/steps/501/log/?start=0 | |
| ejb30/lite/appexception |  73  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/103/steps/489/log/?start=0 | |
|ejb30/lite/async |  93  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/104/steps/496/log/?start=0  | |
|ejb30/lite/basic |  21  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/105/steps/494/log/?start=0 | |
|ejb30/lite/ejbcontext | 10   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/106/steps/482/log/?start=0 | |
|ejb30/lite/enventry |  6  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/107/steps/503/log/?start=0  | |
|ejb30/lite/interceptor |  35  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/108/steps/498/log/?start=0 | |
|ejb30/lite/lookup |   6 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/109/steps/487/log/?start=0  | |
|ejb30/lite/naming |  11  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/110/steps/500/log/?start=0 | |
|ejb30/lite/nointerface |  36  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/111/steps/481/log/?start=0 | |
|ejb30/lite/packaging |  75  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/112/steps/484/log/?start=0 | |
|ejb30/lite/singleton |  46  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/113/steps/479/log/?start=0 | |
|ejb30/lite/stateful | 29   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/114/steps/485/log/?start=0 | |
|ejb30/lite/tx | 75   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/115/steps/499/log/?start=0 | |
|ejb30/lite/view | 19   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/116/steps/483/log/?start=0 | |
|ejb30/lite/xmloverride | 6   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/117/steps/497/log/?start=0 | |
|ejb32|   170 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/124/steps/704/log/?start=0 | |
|el|   8 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/125/steps/793/log/?start=0 | |
|integration | 1  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/126/steps/795/log/?start=0 | |
|jsf| 999 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/144/steps/1110/log/?start=0 ||
|jsonp | 72 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/146/steps/1122/log/?start=0 | issue https://github.com/eclipse-ee4j/glassfish/issues/23892 |
|jsp | 9 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/147/steps/1145/log/?start=0 ||
|jta | 108 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/149/steps/1146/log/?start=0 ||
|securityapi| 67 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/151/steps/524/log/?start=0 | PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/935 should fix all of the failures |
|servlet| 22 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/96/steps/536/log/?start=0 ||
|signature test| 4 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/97/steps/537/log/?start=0 | Failed: jakarta.enterprise.concurrent(static mode), jakarta.enterprise.concurrent(reflection mode), api upgrade of concurrent at GF is needed.|
|webservices12| 11 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1746/nodes/154/steps/1181/log/?start=0 ||
|websocket| 1 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/100/steps/556/log/?start=0 ||
| Total failure count |  1841  |  | |






## Date : 2022-04-17


### Platform TCK results


CI Job: 
[eftl-jakartaeetck-run-100/31] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1748/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1737/testReport/)

[eftl-jakartaeetck-run-100/30] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1747/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1738/testReport/)




Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1748/pipeline (1,215 failures, Post 15 hour job run timeout completion, job got aborted)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1747/pipeline (4,877 failures, Post 15 hour job run timeout completion, job got aborted)




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17




## Date : 2022-04-12

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/100] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1741/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/build_standalone-tcks.log 



Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| connector |  132  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/connectortck.log | |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/eltck.log | issue: https://github.com/eclipse-ee4j/glassfish/issues/23900  |
| JASPIC |  106  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/jaspictck.log | |
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/jsftck.log | issue: https://github.com/eclipse-ee4j/jakartaee-tck/issues/913 |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1741/artifact/securityapitck.log | Resolved in migrated source via https://github.com/jakartaee/security/pull/232. TCK marked to be removed |
| Total failure count |  1316  |  | |


## Date : 2022-04-12

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/99] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1740/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/artifact/build_standalone-tcks.log 




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 



TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/artifact/eltck.log |issue https://github.com/eclipse-ee4j/glassfish/issues/23900  |
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/artifact/jsftck.log | issue https://github.com/eclipse-ee4j/jakartaee-tck/issues/913 |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/artifact/securityapitck.log | |
| servlet |  22  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1740/artifact/servlettck.log | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| Total failure count |  1100  |  | |






## Date : 2022-04-11


### Platform TCK results


CI Job: 

[eftl-jakartaeetck-run-100/25] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1735/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1735/testReport/)

[eftl-jakartaeetck-run-100/26] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1736/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1736/testReport/)



Pipeline URL:
 
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1735/pipeline (820 failures)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1736/pipeline (1021 failures)




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK11


Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| ejb30/bb|  109  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/69/steps/329/log/?start=0 | |
| ejb30/lite/appexception |  73  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/70/steps/333/log/?start=0 | |
|ejb30/lite/async |  93  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/71/steps/319/log/?start=0  | |
|ejb30/lite/basic |  21  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/72/steps/321/log/?start=0 | |
|ejb30/lite/ejbcontext | 10   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/73/steps/334/log/?start=0 | |
|ejb30/lite/enventry |  6  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/74/steps/332/log/?start=0  | |
|ejb30/lite/interceptor |  35  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/75/steps/336/log/?start=0 | |
|ejb30/lite/lookup |   6 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/76/steps/317/log/?start=0  | |
|ejb30/lite/naming |  11  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/77/steps/315/log/?start=0 | |
|ejb30/lite/nointerface |  36  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/78/steps/340/log/?start=0 | |
|ejb30/lite/packaging |  75  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/79/steps/316/log/?start=0 | |
|ejb30/lite/singleton |  46  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/80/steps/339/log/?start=0 | |
|ejb30/lite/stateful | 29   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/81/steps/335/log/?start=0 | |
|ejb30/lite/tx | 75   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/82/steps/337/log/?start=0 | |
|ejb30/lite/view | 19   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/83/steps/320/log/?start=0 | |
|ejb30/lite/xmloverride | 6   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/84/steps/318/log/?start=0 | |
|ejb32|   170 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1735/nodes/91/steps/452/log/?start=0 | |
|el|   21 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/69/steps/366/log/?start=0 | |
|integration | 1  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/70/steps/333/log/?start=0 | |
|jsf| 999 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/88/steps/338/log/?start=0 ||
|jsonp | 72 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/90/steps/351/log/?start=0 | issue https://github.com/eclipse-ee4j/glassfish/issues/23892 |
|jsp | 9 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/91/steps/337/log/?start=0 ||
|jta | 108 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/93/steps/421/log/?start=0 ||
|securityapi| 67 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/95/steps/473/log/?start=0 ||
|servlet| 22 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/96/steps/536/log/?start=0 ||
|signature test| 4 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/97/steps/537/log/?start=0 | Failed: jakarta.enterprise.concurrent(static mode), jakarta.enterprise.concurrent(reflection mode), api upgrade of concurrent at GF is needed.|
|webservices12| 11 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/98/steps/538/log/?start=0 ||
|websocket| 1 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1736/nodes/100/steps/556/log/?start=0 ||
| Total failure count |  1841  |  | |






## Date : 2022-04-11


### Platform TCK results


CI Job: 
[eftl-jakartaeetck-run-100/27] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1737/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1737/testReport/)

[eftl-jakartaeetck-run-100/28] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1738/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1738/testReport/)




Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1737/pipeline (4,240 failures, Post 15 hour job run timeout completion, job got aborted)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1738/pipeline (1,516 failures, Post 15 hour job run timeout completion, job got aborted)




Glassfish Bundle: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip 


TCK run JDK Version: JDK17



## Date : 2022-04-05

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/93] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1727/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/build_standalone-tcks.log 

Glassfish Bundle: build date: Apr  4 04:56  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

TCK run JDK Version: JDK17

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/concurrencytck.log |Standalone TCK has been marked for removal from Jakarta EE TCK repo and glassfish concurrent API update required - https://github.com/eclipse-ee4j/glassfish/blob/master/appserver/pom.xml#L91 |
| connector |  132  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/connectortck.log | |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/eltck.log |  |
| JASPIC |  106  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/jaspictck.log | |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug, https://github.com/eclipse-ee4j/wasp/issues/43 is supposed to address this. |
| JSTL |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/jstltck.log | Tracker issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/882, https://github.com/eclipse-ee4j/wasp/issues/43|
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/jsftck.log | issue https://github.com/eclipse-ee4j/jakartaee-tck/issues/913 |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/securityapitck.log | Exception found in Glassfish logs - StandardWrapperValve[com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet]: Servlet.service() for servlet com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet threw exception java.lang.NullPointerException at com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet.doGet(Servlet.java:72) at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:527)|
| servlet |  22  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1727/artifact/servlettck.log | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| Total failure count |  1388  |  | |


## Date : 2022-04-05

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/92] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/testReport/)

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1726/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/build_standalone-tcks.log 

Glassfish Bundle: build date: Apr  4 04:56  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/concurrencytck.log |Standalone TCK has been marked for removal from Jakarta EE TCK repo and glassfish concurrent API update required - https://github.com/eclipse-ee4j/glassfish/blob/master/appserver/pom.xml#L91 |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/eltck.log |  |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug, https://github.com/eclipse-ee4j/wasp/issues/43 is supposed to address this. |
| JSTL |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/jstltck.log | Tracker issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/882, https://github.com/eclipse-ee4j/wasp/issues/43|
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/jsftck.log | issue https://github.com/eclipse-ee4j/jakartaee-tck/issues/913 |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/securityapitck.log | Exception found in Glassfish logs - StandardWrapperValve[com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet]: Servlet.service() for servlet com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet threw exception java.lang.NullPointerException at com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet.doGet(Servlet.java:72) at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:527)|
| servlet |  22  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1726/artifact/servlettck.log | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| Total failure count |  1150  |  | |






## Date : 2022-04-02


### Platform TCK results


CI Job: 

[eftl-jakartaeetck-run-100/18] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1720/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1720/testReport/)

[eftl-jakartaeetck-run-100/19] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1721/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1721/testReport/)

[eftl-jakartaeetck-run-100/20] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1722/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1722/testReport/)



Pipeline URL:
 
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1720/pipeline (820 failures)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1721/pipeline (1021 failures)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1722/pipeline (339 failures)



Glassfish Bundle build date:  Apr  2 04:59 ( https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip )


TCK run JDK Version: JDK11


Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| ejb30/bb|  109  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/69/steps/331/log/?start=0 | |
| ejb30/lite/appexception |  73  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/70/steps/315/log/?start=0 | |
|ejb30/lite/async |  93  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/71/steps/322/log/?start=0  | |
|ejb30/lite/basic |  21  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/72/steps/326/log/?start=0 | |
|ejb30/lite/ejbcontext | 10   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/73/steps/333/log/?start=0 | |
|ejb30/lite/enventry |  6  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/74/steps/327/log/?start=0  | |
|ejb30/lite/interceptor |  35  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/75/steps/325/log/?start=0 | |
|ejb30/lite/lookup |   6 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/76/steps/309/log/?start=0  | |
|ejb30/lite/naming |  11  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/77/steps/323/log/?start=0 | |
|ejb30/lite/nointerface |  36  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/78/steps/330/log/?start=0 | |
|ejb30/lite/packaging |  75  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/79/steps/310/log/?start=0 | |
|ejb30/lite/singleton |  46  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/80/steps/328/log/?start=0 | |
|ejb30/lite/stateful | 29   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/81/steps/311/log/?start=0 | |
|ejb30/lite/tx | 75   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/82/steps/312/log/?start=0 | |
|ejb30/lite/view | 19   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/83/steps/308/log/?start=0 | |
|ejb30/lite/xmloverride | 6   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/84/steps/316/log/?start=0 | |
|ejb32|   170 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1720/nodes/91/steps/441/log/?start=0 | |
|el|   21 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1721/nodes/56/steps/251/log/?start=0 | |
|integration | 1  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1721/nodes/57/steps/269/log/?start=0 | |
|jsf| 999 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1721/nodes/75/steps/252/log/?start=0 ||
|jsonb | 6| https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/49/steps/191/log/?start=0 ||
|jsonp | 72 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/50/steps/199/log/?start=0 ||
|jsp | 9 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/51/steps/180/log/?start=0 ||
|jstl | 40 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/52/steps/189/log/?start=0 ||
|jta | 108 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/53/steps/198/log/?start=0 ||
|securityapi| 67 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/55/steps/182/log/?start=0 ||
|servlet| 22 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/56/steps/200/log/?start=0 ||
|signature test| 4 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/57/steps/181/log/?start=0 | Failed: jakarta.enterprise.concurrent(static mode), jakarta.enterprise.concurrent(reflection mode), api upgrade of concurrent at GF is needed.|
|webservices12| 11 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/58/steps/192/log/?start=0 ||
|websocket| 1 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1722/nodes/60/steps/190/log/?start=0 ||
| Total failure count |  2181  |  | |






## Date : 2022-04-03


### Platform TCK results


CI Job: 
[eftl-jakartaeetck-run-100/21] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1723/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1723/testReport/)

[eftl-jakartaeetck-run-100/22] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1724/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1724/testReport/)

[eftl-jakartaeetck-run-100/23] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1725/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1725/testReport/)



Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1723/pipeline (4,240 failures, Post 15 hour run timeout completion, job got aborted)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1724/pipeline (1095 failures, Post 15 hour run timeout completion, job got aborted)

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1725/pipeline (965 failures, Post 15 hour run timeout completion, job got aborted)



Glassfish Bundle build date:  Apr  3 04:59 ( https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip )


TCK run JDK Version: JDK17








## Date : 2022-03-27

### Standalone TCK results

CI Job: 

[eftl-jakartaeetck-run-100/88](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/88/) with [[https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/testReport/)]

Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1713/pipeline

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/build_standalone-tcks.log 

Glassfish Bundle build date: Mar 18 06:08 (https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip)

TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/concurrencytck.log |Standalone TCK has been marked for removal from Jakarta EE TCK repo |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/eltck.log |  |
| JASPIC |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/jaspictck.log| Exception seen with GF logs: SecurityClassLoad java.lang.ClassNotFoundException: org.glassfish.wasp.runtime.ProtectedFunctionMapper$1 not found by org.glassfish.wasp.wasp [274] at org.apache.felix.framework.BundleWiringImpl.findClassOrResourceByDelegation(BundleWiringImpl.java:1585) at org.apache.felix.framework.BundleWiringImpl.access$300(BundleWiringImpl.java:79) at org.apache.felix.framework.BundleWiringImpl$BundleClassLoader.loadClass(BundleWiringImpl.java:1970) |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug, https://github.com/eclipse-ee4j/wasp/issues/43 is supposed to address this. |
| JSTL |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/jstltck.log | Tracker issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/882, https://github.com/eclipse-ee4j/wasp/issues/43|
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/jsftck.log |   |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/securityapitck.log | Exception found in Glassfish logs - StandardWrapperValve[com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet]: Servlet.service() for servlet com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet threw exception java.lang.NullPointerException at com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet.doGet(Servlet.java:72) at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:527)|
| servlet |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/servlettck.log | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| websocket |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1713/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777, Tyrus 2.1.0-M2 to fix 2 (or 3) tests, also TCK challenge https://github.com/eclipse-ee4j/jakartaee-tck/issues/873 is open for one test |
| Total failure count |  1207  |  | |




## Date : 2022-03-27

### Platform TCK results

CI Job: 

[eftl-jakartaeetck-run-100/15](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/15/) with [[https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1710/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1710/testReport/)]

[eftl-jakartaeetck-run-100/16](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/16/) with [[https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1711/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1711/testReport/)]

[eftl-jakartaeetck-run-100/17](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-jakartaeetck-run-100/17/) with [[https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1712/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1712/testReport/)]


Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1710/pipeline

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1711/pipeline

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1712/pipeline


Glassfish Bundle: build date: Mar 18 06:08  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| ejb30/bb|  109  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/69/steps/324/log/?start=0 | |
| ejb30/lite/appexception |  73  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/70/steps/319/log/?start=0| |
|ejb30/lite/async |  93  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/71/steps/315/log/?start=0 | |
|ejb30/lite/basic |  21  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/72/steps/320/log/?start=0 | |
|ejb30/lite/ejbcontext | 10   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/73/steps/337/log/?start=0 | |
|ejb30/lite/enventry |  6  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/74/steps/340/log/?start=0  | |
|ejb30/lite/interceptor |  35  |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/75/steps/338/log/?start=0| |
|ejb30/lite/lookup |   6 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/76/steps/323/log/?start=0  | |
|ejb30/lite/naming |  11  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/77/steps/321/log/?start=0 | |
|ejb30/lite/nointerface |  36  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/78/steps/314/log/?start=0 | |
|ejb30/lite/packaging |  75  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/79/steps/335/log/?start=0 | |
|ejb30/lite/singleton |  46  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/80/steps/322/log/?start=0 | |
|ejb30/lite/stateful | 29   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/81/steps/317/log/?start=0 | |
|ejb30/lite/tx | 75   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/82/steps/336/log/?start=0 | |
|ejb30/lite/view | 19   |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/83/steps/333/log/?start=0  | |
|ejb30/lite/xmloverride | 6   | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/84/steps/334/log/?start=0 | |
|ejb30/webservice |   3 |  https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/87/steps/339/log/?start=0 | |
|ejb32|   170 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1710/nodes/91/steps/451/log/?start=0 | |
|el|   21 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/56/steps/256/log/?start=0 | |
|integration | 1  | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/57/steps/262/log/?start=0  | |
|jaxrs |  9 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/62/steps/269/log/?start=0 | |
|jpa_appmanaged| 2 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/69/steps/279/log/?start=0||
|jpa_appmanagedNoTx| 2|https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/70/steps/278/log/?start=0||
|jpa_pmservlet | 2 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/71/steps/261/log/?start=0||
|jpa_puservlet | 2 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/72/steps/271/log/?start=0||
|jpa_stateful3 | 2 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/73/steps/272/log/?start=0||
|jpa_stateless3| 2 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/74/steps/276/log/?start=0||
|jsf| 999|https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1711/nodes/75/steps/257/log/?start=0||
|jsonb | 6| https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/49/steps/198/log/?start=0||
|jsonp | 72 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/50/steps/182/log/?start=0||
|jsp | 9 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/51/steps/191/log/?start=0||
|jstl | 40 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/52/steps/199/log/?start=0||
|jta | 108 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/53/steps/190/log/?start=0||
|securityapi| 67 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/55/steps/183/log/?start=0||
|servlet| 38 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/56/steps/200/log/?start=0 ||
|signature test| 4 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/57/steps/179/log/?start=0||
|webservices12| 126 |https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/58/steps/197/log/?start=0||
|webservices13| 53| https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/59/steps/184/log/?start=0||
|websocket| 7 | https://ci.eclipse.org/jakartaee-tck/blue/rest/organizations/jenkins/pipelines/jakartaee-tck/branches/master/runs/1712/nodes/60/steps/180/log/?start=0 ||
| Total failure count |  2359  |  | |

## Date : 2022-03-20 & 2022-03-21

### Standalone TCK results

CI Job: 
[eftl-jakartaeetck-run-100/85](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/85/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/testReport/]

[eftl-jakartaeetck-run-100/86](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/86/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1704/testReport/] (Run with JSF test fix)


Pipeline URL:
 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1701/pipeline

 https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1704/pipeline (Run with JSF test fix)

Standalone TCK compile log: 
https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/build_standalone-tcks.log 

https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1704/artifact/build_standalone-tcks.log (Run with JSF test fix)

Glassfish Bundle: build date: Mar 18 06:08  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

TCK run JDK Version: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/concurrencytck.log |Standalone TCK has been marked for removal from Jakarta EE TCK repo |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/eltck.log |  |
| JASPIC |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/jaspictck.log| Exception seen with GF logs: SecurityClassLoad java.lang.ClassNotFoundException: org.glassfish.wasp.runtime.ProtectedFunctionMapper$1 not found by org.glassfish.wasp.wasp [274] at org.apache.felix.framework.BundleWiringImpl.findClassOrResourceByDelegation(BundleWiringImpl.java:1585) at org.apache.felix.framework.BundleWiringImpl.access$300(BundleWiringImpl.java:79) at org.apache.felix.framework.BundleWiringImpl$BundleClassLoader.loadClass(BundleWiringImpl.java:1970) |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug, https://github.com/eclipse-ee4j/wasp/issues/43 is supposed to address this. |
| JSTL |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/jstltck.log | Tracker issue - https://github.com/eclipse-ee4j/jakartaee-tck/issues/882, https://github.com/eclipse-ee4j/wasp/issues/43|
| JPA |  2  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/jpatck.log | Fix - https://github.com/eclipse-ee4j/eclipselink/pull/1452 |
| JSF |  1001  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1704/artifact/jsftck.log |  Fix https://github.com/eclipse-ee4j/jakartaee-tck/pull/903 has brought down failures to 1001 |
| securityapi |  68  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/securityapitck.log | Exception found in Glassfish logs - StandardWrapperValve[com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet]: Servlet.service() for servlet com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet threw exception java.lang.NullPointerException at com.sun.ts.tests.securityapi.securitycontext.authenticate.Servlet.doGet(Servlet.java:72) at jakarta.servlet.http.HttpServlet.service(HttpServlet.java:527)|
| servlet |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/servlettck.log | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| websocket |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1701/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777, Tyrus 2.1.0-M2 to fix 2 (or 3) tests, also TCK challenge https://github.com/eclipse-ee4j/jakartaee-tck/issues/873 is open for one test |
| Total failure count |  1209  |  | |


## Date : 2022-03-15

### Standalone TCK results

CI Job: [eftl-jakartaeetck-run-100/81] with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1692/testReport/](https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1692/testReport/)

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/jakartaee-tck/detail/master/1692/pipeline

Standalone TCK compile log: https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1692/artifact/build_standalone-tcks.log

Glassfish Bundle: build date: Mar 15 05:59  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

JDK Version for TCK run: 11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  |  |Standalone TCK has been marked for removal from Jakarta EE TCK repo |
| el |  9  |  |  |
| JASPIC |  38  | | |
| JSP |  9  |  |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug|
| JSTL |  40  |  ||
| JPA |  2  |  | Fix - https://github.com/eclipse-ee4j/eclipselink/pull/1452 |
| JSF |  5248  |  |   |
| securityapi |  68 |  |   server.log  [server.log](https://github.com/eclipse-ee4j/jakartaee-tck/files/8308045/server.log) from local run|
| servlet |  38  |  | issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| websocket |  4  |  |Tyrus 2.1.0-M2 to fix 3 tests. sendPongDelaysTimoutOnServerTest seems to be intermittent issue, will monitor|
| Total failure count | 5457   |  | |



## Date : 2022-03-09

### Standalone TCK results

CI Job: [eftl-jakartaeetck-run-100/78](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/78/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/10%2Feftl-standalonetck-build-run-100/detail/eftl-standalonetck-build-run-100/78/pipeline

Standalone TCK compile log: https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/build_standalone-tcks.log

Glassfish Bundle: build date: Mar  8 05:59  
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

JDK Version for TCK run: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/concurrencytck.log |Standalone TCK has been marked for removal from Jakarta EE TCK repo |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/eltck.log |  |
| JASPIC |  107  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/jaspictck.log| |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug|
| JSTL |  74  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/jstltck.log ||
| JPA |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/jpatck.log | Fix - https://github.com/eclipse-ee4j/eclipselink/pull/1452 |
| JSF |  5372  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/jsftck.log |   |
| securityapi |  84  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/securityapitck.log |jakarta.security.enterprise-api.jar missing from glassfish7/glassfish/modules. From server.log java.lang.NoClassDefFoundError: jakarta/security/enterprise/identitystore/IdentityStoreHandler [server.log](https://github.com/eclipse-ee4j/jakartaee-tck/files/8169312/server.log) from local run |
| servlet |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/servlettck.log | PR https://github.com/eclipse-ee4j/glassfish/pull/23854 fix for 1 failure, issue https://github.com/eclipse-ee4j/glassfish/issues/23822 is open for Servlet 6 support |
| websocket |  4  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1683/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777 As mentioned in the comment it is Glassfish bug|
| Total failure count |  5633  |  | |



## Date : 2022-03-02

### Standalone TCK results with JDK17

CI Job: [eftl-jakartaeetck-run-100/72](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/72/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673//testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/10%2Feftl-standalonetck-build-run-100/detail/eftl-standalonetck-build-run-100/72/pipeline

Standalone TCK compile log: https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/build_standalone-tcks.log

Glassfish Bundle: build date: Mar  2 05:58 
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

JDK Version for TCK run: JDK17

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| connector |  132  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/connectortck.log | TCK marked for removal from Jakarta EE TCK repo |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/concurrencytck.log | TCK marked for removal from Jakarta EE TCK repo |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/eltck.log |  |
| JASPIC |  106  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jaspictck.log| |
| JAXWS |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jaxwstck.log| |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug|
| JSTL |  45  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jstltck.log ||
| JPA |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jpatck.log | Fix - https://github.com/eclipse-ee4j/eclipselink/pull/1452 |
| JSF |  5371  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/jsftck.log |   |
| securityapi |  84  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/securityapitck.log |jakarta.security.enterprise-api.jar missing from glassfish7/glassfish/modules. From server.log java.lang.NoClassDefFoundError: jakarta/security/enterprise/identitystore/IdentityStoreHandler [server.log](https://github.com/eclipse-ee4j/jakartaee-tck/files/8169312/server.log) from local run |
| servlet |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/servlettck.log ||
| websocket |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1673/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777 As mentioned in the comment it is Glassfish bug|
| Total failure count |  5805  |  | |


## Date : 2022-03-02

### Standalone TCK results with JDK11

CI Job: [eftl-jakartaeetck-run-100/71](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/71/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672//testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/10%2Feftl-standalonetck-build-run-100/detail/eftl-standalonetck-build-run-100/71/pipeline

Standalone TCK compile log: https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/build_standalone-tcks.log

Glassfish Bundle: build date: Mar  2 05:58 
Location: https://download.eclipse.org/ee4j/glassfish/glassfish-7.0.0-SNAPSHOT-nightly.zip

JDK Version for TCK run: JDK11

Result :

|TCK      |Failure count |TCK run Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/concurrencytck.log | TCK marked for removal from Jakarta EE TCK repo |
| el |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/eltck.log |  |
| JASPIC |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/jaspictck.log| |
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug|
| JSTL |  74  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/jstltck.log ||
| JPA |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/jpatck.log | Fix - https://github.com/eclipse-ee4j/eclipselink/pull/1452 |
| JSF |  5372  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/jsftck.log |   |
| securityapi |  84  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/securityapitck.log |jakarta.security.enterprise-api.jar missing from glassfish7/glassfish/modules. From server.log java.lang.NoClassDefFoundError: jakarta/security/enterprise/identitystore/IdentityStoreHandler [server.log](https://github.com/eclipse-ee4j/jakartaee-tck/files/8169312/server.log) from local run |
| servlet |  40  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/servlettck.log ||
| websocket |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1672/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777 As mentioned in the comment it is Glassfish bug|
| Total failure count |  5633  |  | |


## Date : 2022-03-01

### Standalone TCK results with JDK11

CI Job: [eftl-jakartaeetck-run-100/66](https://ci.eclipse.org/jakartaee-tck/job/10/job/eftl-standalonetck-build-run-100/66/) with [https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667//testReport/]

Pipeline URL: https://ci.eclipse.org/jakartaee-tck/blue/organizations/jenkins/10%2Feftl-standalonetck-build-run-100/detail/eftl-standalonetck-build-run-100/66/pipeline

Glassfish Bundle used:
 https://jakarta.oss.sonatype.org/content/repositories/staging/org/glassfish/main/distributions/glassfish/7.0.0-M2/glassfish-7.0.0-M2.zip

JDK Version: JDK11

Result :

|TCK      |Failure count |Log link(s) | comments |
| ----------- | ----------- | ----------- | ------------ |
| concurrency |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/concurrencytck.log | TCK marked for removal from Jakarta EE TCK repo |
| connector |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/connectortck.log | |
| el |  313  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/eltck.log | PR https://github.com/eclipse-ee4j/jakartaee-tck/pull/869 covers 304 failures |
| JACC |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jacctck.log ||
| JASPIC |  38  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jaspictck.log ||
| JAXWS |  1  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jaxwstck.log ||
| JSP |  9  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jsptck.log |https://github.com/eclipse-ee4j/jakartaee-tck/issues/832 As mentioned in the issue it is glassfish bug|
| JSTL |  455  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jstltck.log ||
| JSF |  5371  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jsftck.log |   |
| securityapi |  84  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/securityapitck.log |jakarta.security.enterprise-api.jar missing from glassfish7/glassfish/modules. From server.log java.lang.NoClassDefFoundError: jakarta/security/enterprise/identitystore/IdentityStoreHandler [server.log](https://github.com/eclipse-ee4j/jakartaee-tck/files/8169312/server.log) from local run |
| servlet |  80  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/servlettck.log ||
| jms |  4  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/jmstck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/851#issuecomment-1051133689 OpenMQ need to be have JMS3.1 |
| websocket |  3  | https://ci.eclipse.org/jakartaee-tck/job/jakartaee-tck/job/master/1667/artifact/websockettck.log |https://github.com/eclipse-ee4j/jakartaee-tck/pull/783#issuecomment-1054294777 As mentioned in the comment it is Glassfish bug|
| Total failure count |  6369  |  | |

Note:
Standalone TCK build failures with following directories(JAXRS build failures will be ignored, since the jaxrs standalone tck is marked for removal from jakarta ee tck repo):
* src/com/sun/ts/tests/jaxrs/api/client/clientrequestcontext
* src/com/sun/ts/tests/jaxrs/api/client/clientresponsecontext
* src/com/sun/ts/tests/jaxrs/api/rs/core/responsebuilder
* src/com/sun/ts/tests/jaxrs/api/rs/ext/runtimedelegate
* src/com/sun/ts/tests/jaxrs/api/rs/ext/runtimedelegate/create
* src/com/sun/ts/tests/jaxrs/api/rs/ext/runtimedelegate/setinstance
* src/com/sun/ts/tests/jaxrs/common/provider
* src/com/sun/ts/tests/jaxrs/ee/rs/container/responsecontext
* src/com/sun/ts/tests/jaxrs/ee/rs/core/response
* src/com/sun/ts/tests/jms/ee20/resourcedefs/annotations