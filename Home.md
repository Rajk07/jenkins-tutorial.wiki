Welcome to the jenkins-tutorial wiki!

The Changes Done for Hosting Maven artifacts on Github: 

1. Added settings.xml file in .m2/settings.xml 
This file is also present in the sidebar of this wiki page.

For this we need to supply github credentials: 
a. either we can pass username, password. (But this was not working). refer: settings_backup.xml 
b. created a PAT (Personal Access Token). (Settings -> Developer -> Create PAT). refer: settings.xml. (This was working)


2. Also, if the repository where we are going to host our maven artifacts is empty. This will through exception while building. 
To resolve this issue, created a sample Readme.md file in our repository and committed the changes. After this change, It is getting 
built. 

The link to article I have referred is : 
<a>https://www.baeldung.com/maven-repo-github</a>

3. Notable changes done in pom.xml file: 
a. Added following 3 plugins, maven-source-plugin, site-maven-plugin, maven-deploy-plugin

	<build>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-source-plugin</artifactId>
				<version>3.1.0</version>
				<executions>
					<execution>
						<id>attach-sources</id>
						<goals>
							<goal>jar</goal>
						</goals>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<groupId>com.github.github</groupId>
				<artifactId>site-maven-plugin</artifactId>
				<version>0.12</version>
				<configuration>
					<message>Maven artifacts for ${project.version}</message>
					<noJekyll>true</noJekyll>
					<outputDirectory>${project.build.directory}</outputDirectory>
					<branch>refs/heads/main</branch>
					<includes>
						<include>**/*</include>
					</includes>
					<merge>true</merge>
					<repositoryName>host-maven-repo-example</repositoryName>
					<repositoryOwner>Rajk07</repositoryOwner>
					<server>github</server>
				</configuration>
				<executions>
					<execution>
						<goals>
							<goal>site</goal>
						</goals>
						<phase>deploy</phase>
					</execution>
				</executions>
			</plugin>
			<plugin>
				<artifactId>maven-deploy-plugin</artifactId>
				<version>2.8.2</version>
				<configuration>
					<altDeploymentRepository>
						internal.repo::default::file://${project.build.directory}/mvn-artifact
					</altDeploymentRepository>
				</configuration>
			</plugin>


		</plugins>
	</build>
b. Also, we have to add location for internal repo: For this we have added the following entry in distribution management: 

<distributionManagement>
		<repository>
			<id>internal.repo</id>
			<name>Temporary Staging Repository</name>
			<url>file://${project.build.directory}/mvn-artifact</url>
		</repository>
	</distributionManagement>

c. added this in properties: 

<properties>
		<github.global.server>github</github.global.server>
		<maven.compiler.source>8</maven.compiler.source>
		<maven.compiler.target>8</maven.compiler.target>
</properties>

d. added the following too: 

	<url>https://github.com/Rajk07/host-maven-repo-example.git</url>
	<scm>
		<url>https://github.com/Rajk07/host-maven-repo-example.git</url>
		<connection>scm:git:git@github.com/Rajk07/host-maven-repo-example.git</connection>
		<developerConnection>scm:git:git@github.com/Rajk07/host-maven-repo-example.git</developerConnection>
	</scm>

4. One more error while building arisen is : related to compilation issue. So changed Build path to point to proper jdk. 

5. The following command need to be used while Maven build: 

> mvn clean deploy