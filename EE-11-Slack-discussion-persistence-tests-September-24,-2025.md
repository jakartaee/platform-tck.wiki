Brian Decker
  [Wednesday at 2:25 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758738325867179)
Done with ejb30, I've switched my focus to the persistence tests...
Has anyone (other than Glassfish, I guess) run the appclient tests in this bucket? I'm running smack into what seems like an obvious spec violation in the [AppManagedVehicle](https://github.com/jakartaee/platform-tck/blob/11.0.x/tools/common/src/main/java/com/sun/ts/tests/common/vehicle/appmanaged/AppManagedVehicleBean.java#L55). It consists of a Stateful EJB that is (now in 11.0.x) using @Transactional to mark a method. I know that some implementations allow this anyway, but it's forbidden by 15.3.3 in the EJB spec:
It is illegal to associate Jakarta Transactions transactional interceptors with Enterprise Beans. The
Enterprise Beans Container should fail deployment of such applications.
Open Liberty accordingly fails deployment of all of these test applications, rendering them unusable.
The easy solution would be to change this (and any others that I haven't hit yet) to use jakarta.ejb.TransactionAttribute instead.
64 replies


Brian Decker
  [Wednesday at 2:26 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758738374126179?thread_ts=1758738325.867179&cid=C0131MLD538)
Curiously, the [10.0.x version](https://github.com/jakartaee/platform-tck/blob/10.0.x/src/com/sun/ts/tests/common/vehicle/appmanaged/AppManagedVehicleBean.java#L56) of this vehicle has that method tagged as @Remove, which also seems pretty weird, so I can see why there was a temptation to change things.
It just wasn't changed to the right thing for an EJB. (edited) 


Brian Decker
  [Wednesday at 2:33 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758738821496759?thread_ts=1758738325.867179&cid=C0131MLD538)
Reading through my errors, it looks like at least Stateful3VehicleBean has the same problem.


Jared Anderson
  [Wednesday at 3:21 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758741712970499?thread_ts=1758738325.867179&cid=C0131MLD538)
I take it that you will be opening up a new challenge for this issue.
[3:23](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758741813211979?thread_ts=1758738325.867179&cid=C0131MLD538)
I am guessing that the TCK is missing tests for the error condition that you are pointing out.  May need to add some EJB TCK tests in EE 12.


Brian Decker
  [Wednesday at 4:37 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758746263621229?thread_ts=1758738325.867179&cid=C0131MLD538)
Yes, to a challenge. From talking to folks, the rest of that would be complicated.


Brian Decker
  [Wednesday at 5:20 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758748801509469?thread_ts=1758738325.867179&cid=C0131MLD538)
I can see that this was specifically added by [@Scott Marlow](https://eclipsefoundationhq.slack.com/team/U0128S76LCT) here -- https://github.com/jakartaee/platform-tck/pull/2137
Scott, do you recall if this actually resolved failures on your end? Or was it just an attempt to fix stuff that ultimately doesn't end up being needed for the Glassfish runs?


Scott Marlow
  [Wednesday at 6:36 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753385953089?thread_ts=1758738325.867179&cid=C0131MLD538)
Hmm, that looks like a mistake, should of used https://jakarta.ee/specifications/enterprise-beans/4.0/apidocs/jakarta/ejb/transactionattributetype#REQUIRED
[6:36](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753413360949?thread_ts=1758738325.867179&cid=C0131MLD538)
Which should be the default but agree that should be changed.
:dart:
1



Brian Decker
  [Wednesday at 6:37 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753456672939?thread_ts=1758738325.867179&cid=C0131MLD538)
Right, should be the default, so is probably not actually needed.
If it is somehow needed by a particular implementation that sounds like a bug on their part not a problem with the test. (edited) 


Scott Marlow
  [Wednesday at 6:38 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753480535689?thread_ts=1758738325.867179&cid=C0131MLD538)
Right we should delete it as per the referenced ejb requirement.
[6:38](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753535521259?thread_ts=1758738325.867179&cid=C0131MLD538)
https://jakarta.ee/specifications/enterprise-beans/4.0/jakarta-enterprise-beans-spec-core-4.0#a9644 I mean as you mentioned.


Brian Decker
  [Wednesday at 6:39 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753553034569?thread_ts=1758738325.867179&cid=C0131MLD538)
As I note, there also used to be an @Remove annotation on that method that should probably be restored. It was removed when that bean was temporarily made Stateless during dev and then switched back to Stateful.
:+1:
1



Scott Marlow
  [Wednesday at 6:40 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753651525479?thread_ts=1758738325.867179&cid=C0131MLD538)
At the time I think we were trying to quickly solve a lot of Persistence failures.
[6:41](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753677284069?thread_ts=1758738325.867179&cid=C0131MLD538)
That change probably had no impact
[6:43](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758753825843059?thread_ts=1758738325.867179&cid=C0131MLD538)
Has anyone (other than Glassfish, I guess) run the appclient tests in this bucket? I'm running smack into what seems like an obvious spec violation in the [AppManagedVehicle](https://github.com/jakartaee/platform-tck/blob/11.0.x/tools/common/src/main/java/com/sun/ts/tests/common/vehicle/appmanaged/AppManagedVehicleBean.java#L55).
Not yet but will soon.


Jared Anderson
  [Wednesday at 7:08 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758755306781769?thread_ts=1758738325.867179&cid=C0131MLD538)
While you were gone Payara also submitted CCRs for Web Profile and Platform 11 using a beta build and Scott marked the CCRs accepted today.


Scott Marlow
  [Wednesday at 7:44 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758757499598479?thread_ts=1758738325.867179&cid=C0131MLD538)
I haven't looked at Payara source but thought it was a fork of GlassFish but not really sure if they sync with major GlassFish source releases or not.
[7:45](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758757559084129?thread_ts=1758738325.867179&cid=C0131MLD538)
But sure they count as passing those tests as well.


Arjan Tijms
  [Thursday at 1:44 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758822259934919?thread_ts=1758738325.867179&cid=C0131MLD538)
Payara is indeed a GlassFish fork, and they do, more or less, sync with GlassFish code
[1:45](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758822309844799?thread_ts=1758738325.867179&cid=C0131MLD538)
EJB hasn’t changed much over the years, so the implementation in GlassFish and Payara are pretty much identical, safe for perhaps the odd bug fix here and there.
[1:46](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758822369887509?thread_ts=1758738325.867179&cid=C0131MLD538)
Some newer things are different though. E.g. the Payara Jakarta Data implementation is completely different from the GlassFish Jakarta Data implementation.


Jared Anderson
  [Thursday at 1:46 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758822373617859?thread_ts=1758738325.867179&cid=C0131MLD538)
Yeah, the problem is glassfish allows @Transactional even though the spec says not to allow it so the problem was not caught during ratification.


Arjan Tijms
  [Thursday at 1:47 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758822464459429?thread_ts=1758738325.867179&cid=C0131MLD538)
Yeah, I noticed before that the GlassFish engineers that came before the current team mostly focussed on positive spec implementations, and didn’t so much explicitly implement negative (forbidden) things. WebSphere and later Liberty has always been more strict about it.


Brian Decker
  [Thursday at 6:21 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758838888745929?thread_ts=1758738325.867179&cid=C0131MLD538)
Goodness. It took a bit of tinkering to get these appclient tests set up with the right context roots, but we're cooking with oil now.
[INFO] Tests run: 130, Failures: 0, Errors: 0, Skipped: 0
Only eleventy billion persistence tests left to go...


James R. Perkins
  [Thursday at 6:47 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758840421495619?thread_ts=1758738325.867179&cid=C0131MLD538)
Yeah, the persistence TCK is huge. We're failing pretty miserably on WildFly, or we were. However, the integration work is not complete so I haven't dug too much into the failures yet.
On my local VM the tests take something like 9 hours to run.


Ondro
  [Friday at 4:22 AM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758874944419519?thread_ts=1758738325.867179&cid=C0131MLD538)
Payara submitted a CCR for Jakarta EE 11 Platform, so they should have passed the test too. Maybe somebody from Payara can confirm? [@Andrew Pielage](https://eclipsefoundationhq.slack.com/team/U0841VAA2RM)?


Arjan Tijms
  [Friday at 7:28 AM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758886117698149?thread_ts=1758738325.867179&cid=C0131MLD538)
Well, all the persistence tests themselves via the servlet protocol are quite fast.
[7:28](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758886135266939?thread_ts=1758738325.867179&cid=C0131MLD538)
It’s the appclient ones that are crazy over the top slow


James R. Perkins
  [Friday at 9:56 AM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758894983400189?thread_ts=1758738325.867179&cid=C0131MLD538)
Yeah, it took 16 minutes for the web profile, but the others take more time.


Brian Decker
  [Friday at 12:46 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905195115729?thread_ts=1758738325.867179&cid=C0131MLD538)
I mentioned context roots for these tests upthread... I've found myself having to generate/include rather boilerplateish application.xml files for each of these apps (and there are many) that look something like this:
<application xmlns="https://jakarta.ee/xml/ns/jakartaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" version="10" xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/application_10.xsd">
    <module>
        <web>
            <web-uri>appmanaged_vehicle_web.war</web-uri>
            <context-root>jpa_core_annotations_access_field_vehicles</context-root>
        </web>
    </module>

    <module>
        <ejb>jpa_core_annotations_access_field_appmanaged_vehicle_ejb.jar</ejb>
    </module>

    <module>
        <java>jpa_core_annotations_access_field_vehicles_client.jar</java>
    </module>
</application>
I couldn't see how/where the Glassfish automation was handling this, but presumably it's doing something similar.
Why would we not want to just include these files (everyone should need them) in the TCK itself for these tests?
[12:47](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905230151609?thread_ts=1758738325.867179&cid=C0131MLD538)
Not suggesting we make a change for EE 11 (even though that'd be nice), but for the benefit of future versions and their implementors. (edited) 


Jared Anderson
  [Friday at 12:49 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905341511839?thread_ts=1758738325.867179&cid=C0131MLD538)
If you are going to make application.xml files, you probably should use the EE 11 application xsd file with version = 11.


Brian Decker
  [Friday at 12:49 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905385888819?thread_ts=1758738325.867179&cid=C0131MLD538)
That is true. Didn't think about it -- just stole a header from another application.xml already in the EE 11 TCK.
[12:50](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905446167009?thread_ts=1758738325.867179&cid=C0131MLD538)
So apparently that's not a thing that was done in the TCK? Struggling to find one that is version 11.


James R. Perkins
  [Friday at 12:51 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905489431069?thread_ts=1758738325.867179&cid=C0131MLD538)
It may have been a chicken and egg issue where the XSD didn't exist at the point of migration and never got re-addressed.


Scott Marlow
  [Friday at 12:58 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758905926837259?thread_ts=1758738325.867179&cid=C0131MLD538)
I vaguely remember updating a bunch of the application.xml files I think for EE 10 but don't think we had time for EE 11


Scott Marlow
  [Friday at 1:08 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758906527367809?thread_ts=1758738325.867179&cid=C0131MLD538)
For EE 12 TCKs we should update to EE 11 application.xml files or even 12 if that becomes available when we have time to make the change.


Brian Decker
  [Friday at 1:10 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758906659871829?thread_ts=1758738325.867179&cid=C0131MLD538)
Anyway, my actual question specific to persistence and the multitude of vehicle tests has been obscured by the statement about versions. Any thoughts on that from folks?


James R. Perkins
  [Friday at 1:21 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758907310270049?thread_ts=1758738325.867179&cid=C0131MLD538)
It seems reasonable to me that the TCK test itself should provide those. Especially given it's a standard deployment descriptor. My complete guess on how GlassFish passes is tests seem to include tcks/apis/persistence/persistence-inside-container/spec-tests/src/main/resources/com/sun/ts/tests/common/vehicle/appmanaged/appmanaged_vehicle_ejb.jar.sun-ejb-jar.xml by default.
[1:22](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758907367709829?thread_ts=1758738325.867179&cid=C0131MLD538)
Let me get a real link :slightly_smiling_face: [https://github.com/jakartaee/platform-tck/blob/3e642738584b2e4b9a6a9d80bb12fed6b53[…]n/vehicle/appmanaged/appmanaged_vehicle_ejb.jar.sun-ejb-jar.xml](https://github.com/jakartaee/platform-tck/blob/3e642738584b2e4b9a6a9d80bb12fed6b53afb7e/tcks/apis/persistence/persistence-inside-container/spec-tests/src/main/resources/com/sun/ts/tests/common/vehicle/appmanaged/appmanaged_vehicle_ejb.jar.sun-ejb-jar.xml#L11)
[appmanaged_vehicle_ejb.jar.sun-ejb-jar.xml](https://github.com/jakartaee/platform-tck/blob/3e642738584b2e4b9a6a9d80bb12fed6b53afb7e/tcks/apis/persistence/persistence-inside-container/spec-tests/src/main/resources/com/sun/ts/tests/common/vehicle/appmanaged/appmanaged_vehicle_ejb.jar.sun-ejb-jar.xml)
    This Source Code may also be made available under the following Secondary
<https://github.com/[jakartaee/platform-tck](https://github.com/jakartaee/platform-tck)|jakartaee/platform-tck>jakartaee/platform-tck | Added by [GitHub](https://eclipsefoundationhq.slack.com/services/B01UJUK47AS)


Arjan Tijms
  [Friday at 1:26 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758907571509569?thread_ts=1758738325.867179&cid=C0131MLD538)
All the runners and the jobs that run them are public for glassfish, so it should be possible to see exactly what’s being run


Scott Marlow
  [Friday at 1:34 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908044600419?thread_ts=1758738325.867179&cid=C0131MLD538)
I think [https://github.com/jakartaee/platform-tck/blob/main/tcks/apis/persistence/persiste[…]istence/core/annotations/access/field/Client1Stateful3Test.java](https://github.com/jakartaee/platform-tck/blob/main/tcks/apis/persistence/persistence-inside-container/platform-tests/src/main/java/ee/jakarta/tck/persistence/core/annotations/access/field/Client1Stateful3Test.java#L49) is the source that corresponds to the mentioned test that you generated an application.xml for.  The top of that [test](https://github.com/jakartaee/platform-tck/blob/main/tcks/apis/persistence/persistence-inside-container/platform-tests/src/main/java/ee/jakarta/tck/persistence/core/annotations/access/field/Client1Stateful3Test.java#L49) shows the EE 10 archive contents which do not mention an application.xml.
For the same test actually in EE 10, I see no application.xml which is in sync with what I observed for EE 11:
jar tf jpa_core_annotations_access_field_vehicles.ear
META-INF/
META-INF/MANIFEST.MF
jpa_core_annotations_access_field_appmanagedNoTx_vehicle_client.jar
jpa_core_annotations_access_field_appmanagedNoTx_vehicle_ejb.jar
jpa_core_annotations_access_field_appmanaged_vehicle_client.jar
jpa_core_annotations_access_field_appmanaged_vehicle_ejb.jar
jpa_core_annotations_access_field_pmservlet_vehicle_web.war
jpa_core_annotations_access_field_puservlet_vehicle_web.war
jpa_core_annotations_access_field_stateful3_vehicle_client.jar
jpa_core_annotations_access_field_stateful3_vehicle_ejb.jar
jpa_core_annotations_access_field_stateless3_vehicle_client.jar
jpa_core_annotations_access_field_stateless3_vehicle_ejb.jar
lib/
lib/jpa_core_annotations_access_field.jar
[1:36](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908182090249?thread_ts=1758738325.867179&cid=C0131MLD538)
I've found myself having to generate/include rather boilerplateish application.xml files for each of these apps
My comment ^ is in response to Brian having to generate application.xml files.


Brian Decker
  [Friday at 1:36 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908214480109?thread_ts=1758738325.867179&cid=C0131MLD538)
Yeah, I agree with all of the findings, which is why I haven't been able to figure out how GF is using the correct context root for these tests.
[1:37](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908250500969?thread_ts=1758738325.867179&cid=C0131MLD538)
The test calls <app-name>/* for each whereas the default root would be <module-name>/*
[1:38](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908296241269?thread_ts=1758738325.867179&cid=C0131MLD538)
The web modules in question aren't even actually added to the apps in the TCK code. That happens in the tck-appclient protocol code.
[1:41](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758908467921099?thread_ts=1758738325.867179&cid=C0131MLD538)
So the necessary (to me) part of the application.xml files I've been adding is:
        <web>
            <web-uri>appmanaged_vehicle_web.war</web-uri>
            <context-root>jpa_core_annotations_access_field_vehicles</context-root>
        </web>


Brian Decker
  [Friday at 1:51 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758909119964979?thread_ts=1758738325.867179&cid=C0131MLD538)
EE 10 is a bit of a moot comparison. The EE 11 apps are constructed differently:
image.png
 
image.png


[1:52](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758909147321519?thread_ts=1758738325.867179&cid=C0131MLD538)
Each vehicle gets its own separate app created, all with the same ear name.
[1:52](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758909175071979?thread_ts=1758738325.867179&cid=C0131MLD538)
Whereas in EE 10, as you can see from Scott's output, there's a lot more bundled together.
:+1:
1



Scott Marlow
  [Friday at 2:45 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758912327844219?thread_ts=1758738325.867179&cid=C0131MLD538)
Do you have deploy time tooling in earlier EE releases that generated or used externally defined application.xml files that are now all wrong?


Brian Decker
  [Friday at 2:46 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758912408125379?thread_ts=1758738325.867179&cid=C0131MLD538)
No, the old app structure didn't require anything of the sort for these. I don't even think there are servlets as part of the call chain in EE 10. Looking at what you posted, there's not a war at any rate, other than the ones for the WebProfile vehicles.
[2:51](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758912691830099?thread_ts=1758738325.867179&cid=C0131MLD538)
I think the clients called directly to the EJBs in EE <=10?


Scott Marlow
  [Friday at 3:10 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758913858066029?thread_ts=1758738325.867179&cid=C0131MLD538)
The clients called into servlet vehicle for tests identified in https://github.com/jakartaee/platform-tck/blob/10.0.x/install/jakartaee/other/vehicle.properties for servlet


Brian Decker
  [Friday at 3:12 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758913934864259?thread_ts=1758738325.867179&cid=C0131MLD538)
Sure, but my point is that the appmanagedflow (to use one example) didn't used to involve a servlet. Now it does, and it uses one with a non-standard context-root.


Scott Marlow
  [Friday at 3:30 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758915027527489?thread_ts=1758738325.867179&cid=C0131MLD538)
I need to look at something else but it sounds like a challenge is coming for either missing application.xml or maybe missing war packaging.


Brian Decker
  [Friday at 3:33 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758915212623839?thread_ts=1758738325.867179&cid=C0131MLD538)
I don't know that I'm planning a challenge for this. It's more of a request for improvement (and/or a 'what am I missing?' check) than anything else.
But if all of the vendors are finding themselves having to invent stuff to work around it, then maybe it could/should be done as a challenge.
That's why I was curious as to how Glassfish was handling it. I don't see anything in the runner that's doing anything in this space. Maybe there's a GF config setting to use app-name as context root or something? No idea. (edited) 


Scott Marlow
  [Friday at 3:45 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758915925241989?thread_ts=1758738325.867179&cid=C0131MLD538)
We will hopefully catch up soon with WildFly just not there yet.


David Matějček
  [Friday at 4:04 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758917072157139?thread_ts=1758738325.867179&cid=C0131MLD538)
Payara doesn't sync, in fact GF and PA are diverging a lot as each has own users and own teams and also even different new features.


David Matějček
  [Friday at 4:14 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758917670031029?thread_ts=1758738325.867179&cid=C0131MLD538)
About the appname, there are several options in GlassFish:
Take name from command line if set explicitly
Take name from [sun/glassfish]-application.xml if set
Take name from application.xml if set
Take name from the ear file name as default
With Arquillian it brought a new problem, [@Arjan Tijms](https://eclipsefoundationhq.slack.com/team/UTHQNAMEV) found that today - with latest versions of the omnifish-arq-container I set the file name explicitly (like from command line), because there were memory leaks otherwise - arq did not know the name of the app to undeploy. But that means that all other options are ignored.
In older TCK versions of multiple pieces were used very old container versions for GF, each with different bugs around, we started now using always the same.
So, I guess similar problem can have anyone else too, I guess ... seems the only option is to parse deployed descriptors ... or parse response from the server which should send the deployed final app name. Or make it configurable, which would be transparent ... and it doesn't conflict with other ways.
And yeah, maybe there was some descriptor now missing, [@Arjan Tijms](https://eclipsefoundationhq.slack.com/team/UTHQNAMEV) tried to check yesterday, I forgot results. (edited) 


Brian Decker
  [Friday at 4:21 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758918061975599?thread_ts=1758738325.867179&cid=C0131MLD538)
It's not about knowing the appname per se, it's about using it as the context root.
By default, all of these tests will try to call the apps at localhost/<app-name>/*
But also by default, web modules are bound at localhost/<module-name>/*
Something needs to tell the server under test to put everything in the persistence bucket that's using a tck-appclient vehicle at <app-name> instead.
:+1:
1

[4:22](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1758918171651959?thread_ts=1758738325.867179&cid=C0131MLD538)
It is quite literally hundreds of applications because this bucket is so enormous, so I've had to write some code to dynamically create an appropriate application.xml for each app in order to set things properly.
Also sent to the channel


Brian Decker
  [Today at 12:12 PM](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1759162355995229?thread_ts=1758738325.867179&cid=C0131MLD538)
Challenge opened for the @Transactional issue: https://github.com/jakartaee/platform-tck/issues/2469
I have one more challenge coming for Persistence, but otherwise have gotten the whole thing running.
:+1:
1



Scott Marlow
  [1 minute ago](https://eclipsefoundationhq.slack.com/archives/C0131MLD538/p1759167815622759?thread_ts=1758738325.867179&cid=C0131MLD538)
As a reminder, this conversation will be deleted before the end of December, 2025.  I wonder if we should paste a copy of this slack thread into the Platform TCK wiki for future reference?  I'd hate to lose the content as needed in the future, especially about the context root problem with hundreds of test deployments.