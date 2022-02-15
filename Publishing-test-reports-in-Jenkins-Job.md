1. We need to have JUnit plugin. 
2. Create a free style project. 
 a. Check Github project -> Give Project url (https://github.com/Rajk07/jenkins-tutorial/)
 b. Source Code Management -> Choose Git -> Give repository url ( e.g.: https://github.com/Rajk07/jenkins-tutorial.git) -> Give Credentials (username, password: Personal Access Token) -> Branches to build ( */main) 
 c. Build Triggers -> GitHub hook trigger for GitSCM polling
 d. Build Environment-> Delete workspace before build starts 
 e. Build ->  Add Build step -> Invoke top-level Maven targets -> Maven Version ( choose MAVEN_HOME configured) -> Goals (clean package) Note: To make the 
 job run quick. We are not using "deploy". As this 
    goal (deploy) needs to upload the artifacts to github repository. 
 f. Post Build Actions -> Test report xmls (target/surefire-reports/*.xml) (Explanation: Try to run the job with out adding this-> See the workspace folder 
  -> see the target/surefire-reports/ folder. -> There will be some xmls generated with the unit test class names. Based on these xmls, test reports will 
     be generated. That's we we are specifying this location here) -> Choose amplification factor (1.0) ( 1 % of failed test cases means 99% health). -> 
     Save. 