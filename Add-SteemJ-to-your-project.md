This page shows several ways how to include SteemJ into your project.

<a name="toc"/>

<b>TOC</b><br>
* [Maven](#maven)<br> 
* [Ivy](#ivy)<br> 
* [Gradle](#gradle)<br> 
* [Scala](#scala)<br> 
* [Groovy](#groovy)<br> 
* [Download](#download)<br> 

# Maven
To add SteemJ to your Maven project simply add the following dependency in your <i>pom.xml</i>.

```XML
[...]
<dependency>
  <groupId>eu.bittrade.libs</groupId>
  <artifactId>steem-api-wrapper</artifactId>
  <version>0.2.2</version>
</dependency>
[...]
```

# Ivy
To add SteemJ to your Ivy project simply add the following dependency in your <i>ivy.xml</i>.

```XML
[...]
<dependency org="eu.bittrade.libs" name="steem-api-wrapper" rev="0.2.2" />
[...]
```

# Gradle
To add SteemJ to your Gradle project simply add the following dependency in your <i>pom.xml</i>.
compile 'eu.bittrade.libs:steem-api-wrapper:0.2.2'

# Scala
libraryDependencies += "eu.bittrade.libs" % "steem-api-wrapper" % "0.2.2"

# Groovy
@Grab(group='eu.bittrade.libs', module='steem-api-wrapper', version='0.2.2')

# Leinigen
[eu.bittrade.libs/steem-api-wrapper "0.2.2"]

# Download