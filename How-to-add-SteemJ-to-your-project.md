This page shows several ways how to include SteemJ into your project.

<a name="toc"/>

<b>TOC</b><br>
* [Maven](#maven)<br> 
* [Ivy](#ivy)<br> 
* [Gradle](#gradle)<br> 
* [Scala](#scala)<br> 
* [Groovy](#groovy)<br> 
* [Download](#download)<br> 

<a name="maven" />

# Maven
If you use the Maven-assembly plugin.
To add SteemJ to your Maven project simply add the following dependency in your <i>pom.xml</i>.

```XML

[...]
<dependency>
  <groupId>eu.bittrade.libs</groupId>
  <artifactId>steem-api-wrapper</artifactId>
  <version>0.3.0</version>
</dependency>
[...]
```

[Back to TOC](#toc)

<a name="ivy" />

# Ivy
To add SteemJ to your Ivy project simply add the following dependency in your <i>ivy.xml</i>.

```XML
[...]
<dependency org="eu.bittrade.libs" name="steem-api-wrapper" rev="0.3.0" />
[...]
```

[Back to TOC](#toc)

<a name="gradle" />

# Gradle
To add SteemJ to your Gradle project simply add the following dependency in your <i>build.gradle</i>.

```GRADLE
[...]
compile 'eu.bittrade.libs:steem-api-wrapper:0.3.0'
[...]
```

[Back to TOC](#toc)

<a name="scala" />

# Scala
To add SteemJ to your Scala project simply add the following code to your project.

```SCALA
[...]
libraryDependencies += "eu.bittrade.libs" % "steem-api-wrapper" % "0.3.0"
[...]
```

[Back to TOC](#toc)

<a name="groovy" />

# Groovy
To add SteemJ to your Groovy project the dependency manager Grape can be used. Simply add the <i>@Grap</i> annotation in to the class where you need SteemJ.

```GROOVY
[...]
@Grab(group='eu.bittrade.libs', module='steem-api-wrapper', version='0.3.0')
[...]
```

[Back to TOC](#toc)

<a name="leinigen" />

# Leinigen
To add SteemJ to your Ivy project simply add the following dependency in your <i>project.clj</i>.

```CLJ
[...]
[eu.bittrade.libs/steem-api-wrapper "0.3.0"]
[...]
```

[Back to TOC](#toc)

<a name="download" />

# Download
If you have a good reason to do not use a build management / dependency management tool, you can also download the JAR on your own and add it to the classpath. The JAR should be added to every single on the [release page](https://github.com/marvin-we/steem-java-api-wrapper/releases) and can also be found on several Maven Reposirtory pages like [mvnrepository.com](https://mvnrepository.com/artifact/eu.bittrade.libs/steem-api-wrapper).

[Back to TOC](#toc)