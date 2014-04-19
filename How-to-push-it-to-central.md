After you finish all changes, that you want to push you have to do few steps:
1) You need gpg-key.
For instal it run:
`sudo apt-get install gnupg`

after installation create new key:
`gpg --gen-key`
It asks you a few questions.
a) Algorithm - choose RSA and RSA
b) Key size - choose 2048 bit
c) Time of validity for the key, just use the default value if you don’t have any special requirements.
d) Name and email (I used sevntu checkstyle and sevntu.checkstyle@gmail.com)
e) Comment - may be empty
f) Passphrase (enter and remember)

After that it asks you for doing random things (move mouse and press keys). It need some random action for get some entropy.

Run
`gpg --list-keys`
You should see:
`$ gpg --list-key
/home/sabaka/.gnupg/pubring.gpg
-------------------------------
pub   2048R/09CB6FEF 2014-03-30
uid                  Sevntu Checkstyle <sevntu.checkstyle@gmail.com>
sub   2048R/56400CF6 2014-03-30`

Now you need to upload your key to key-server:

`gpg --keyserver hkp://pool.sks-keyservers.net --send-keys 09CB6FEF`

Get last number from list-key output.

2) Edit your ~/.m2/settings.xml

`<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                        http://maven.apache.org/xsd/settings-1.0.0.xsd">
    <servers>
        <server>
            <id>sonatype-nexus-snapshots</id>
            <username>SONATYPE_LOGIN</username>
            <password>SONATYPE_PASSWORD</password>
        </server>

        <server>
            <id>sonatype-nexus-staging</id>
            <username>SONATYPE_LOGIN</username>
            <password>SONATYPE_PASSWORD</password>
        </server>
    </servers>
</settings>`

Now, after run:
`mvn deploy`
your snapshot will be placed in snapshot repository. You may do some tests. For this you should add
`<pluginRepositories>
    <pluginRepository>
      <id>snapshots</id>
      <url>https://oss.sonatype.org/content/repositories/snapshots/</url>
    </pluginRepository>
  </pluginRepositories>`

to your project pom.xml. Also add section with plugin (version should be current snapshot).

3) After you tested plugin you may do stable release and push it to central.

Run 
`mvn clean install`
It asks you for the passphrase.

After it has been finished in target folder you can find pom, jars and sign files.

Now you should create bundle:
`jar -cvf dsm-maven-plugin-bundle.jar dsm-maven-plugin-2.1.pom dsm-maven-plugin-2.1.pom.asc dsm-maven-plugin-2.1.jar dsm-maven-plugin-2.1.jar.asc dsm-maven-plugin-2.1-javadoc.jar dsm-maven-plugin-2.1-javadoc.jar.asc dsm-maven-plugin-2.1-sources.jar dsm-maven-plugin-2.1-sources.jar.asc`

Now you can upload it to central. For this got to [Sonytype OSS](https://oss.sonatype.org/)
Select Staging Upload
picture
Select Artifact Bundle
picture
Select your bundle and upload it.
to be continued..
