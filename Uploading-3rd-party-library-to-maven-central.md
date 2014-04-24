For uplouding 3rd party library to central we need bundle.jar.
It has to contain following files:

```
project-1.0.pom
project-1.0.pom.asc
project-1.0.jar
project-1.0.jar.asc
project-1.0-sources.jar
project-1.0-sources.jar.asc
project-1.0-javadoc.jar
project-1.0-javadoc.jar.asc
```

If you use maven project you may use maven-source-plugin and maven-javadoc-plugin. Just add it to your pom file:

```
<project>
        <build>
            ...
	    <plugins>
                ...
                <plugin>
	            <groupId>org.apache.maven.plugins</groupId>
	            <artifactId>maven-source-plugin</artifactId>
	            <version>2.2.1</version>
	            <executions>
	                <execution>
	                    <id>attach-sources</id>
	                    <phase>package</phase>
	                    <goals>
	                        <goal>jar</goal>
	                    </goals>
	                </execution>
	            </executions>
	        </plugin>

	        <plugin>
	            <groupId>org.apache.maven.plugins</groupId>
	            <artifactId>maven-javadoc-plugin</artifactId>
	            <version>2.9</version>
	            <executions>
	                <execution>
	                    <id>attach-javadocs</id>
	                    <phase>package</phase>
	                    <goals>
	                        <goal>jar</goal>
	                    </goals>
	                </execution>
	            </executions>
	        </plugin>
            </plugins>
        </build>
</project>

```

If not - make it manually.

[How to sign files with gpg to create asc files.](https://github.com/sabaka/dsm-maven-plugin/wiki/How-to-config-GPG-and-sign-artifact-with-it)

Now you can create bundle.

```
jar -cvf bundle.jar project-1.0.pom project-1.0.pom.asc project-1.0.jar project-1.0.jar.asc project-1.0-javadoc.jar project-1.0-javadoc.jar.asc project-1.0-sources.jar project-1.0-sources.jar.asc
```

After that you should uploud it to sonytype repository. Go to [https://oss.sonatype.org/](https://oss.sonatype.org/), login (right top angle) with your sonatype jira accaunt.

![login pigture](http://s52.radikal.ru/i135/1404/89/c1c9dee89e5e.png)

Select staging upload.

![Upload picture](http://s019.radikal.ru/i603/1404/41/e84766c121a0.png)

Upload Mode: Artifact bundle.

![Uploading bundle](http://s43.radikal.ru/i101/1404/93/43af03525cda.png)

And press Upload bundle.

Now create ticket on [Sonatype Jira](https://issues.sonatype.org/secure/Dashboard.jspa) into OSSRH section.
Finished. Wait a few hours and artifact will be avaliable in central.