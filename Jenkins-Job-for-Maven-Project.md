1. Issues faced while Creating a Job for Pushing Artifacts to Maven Repository hosted on Github: 

a. While running a the job, Java Compiler related issue came: "No compiler is provided in this environment"

To resolve this issue: We need to tell Jenkins where Java in this environment: 
Manage Jenkins -> Global Tool Configuration -> JDK (JDK Installations) -> Add JDK (Un Check Install Automatically) -> Name: JAVA_HOME, JAVA_HOME: jdk path (C:\Program Files\Java\jdk1.8.0_261)

b. Also, it was required to tell Jenkins where Maven is: 

Manage Jenkins -> Global Tool Configuration -> Maven (Maven Installations) -> Name: MAVEN_HOME, MAVEN_HOME: maven installation directory (D:\softwares\apache-maven-3.6.3)

c. To create a job: 
New Item -> Enter Name (jenkins-tutorial), Select (Maven Project). Now Fill the form: 

Under General: 
Description: jenkins-tutorial 
Check Github project -> Enter Github url (https://github.com/Rajk07/jenkins-tutorial/) 


Under Source Code Management: 
Select Git
Enter Repository Url : https://github.com/Rajk07/jenkins-tutorial.git
Credentials: Add -> Username with Password (Rajk07, use Personal Access Token generated from github. not password) 
Branches to build: select branch (*/main)

Under Build Triggers: 
Check Github hook trigger for GITScm polling

Under Build Environment: 
Check : Delete Workspace before build starts 

Under Pre Steps: 
None

Under Build: 
Root POM : pom.xml 
Goals and options: clean deploy 

Under Post Steps: 
Select: Run Regardless of build result 

And then Save.  