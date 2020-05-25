The full list of fixed issue and improvements can be found in the Ignite's [JIRA](issues.igniterealtime.org).

Notable changes and important new features
=============================================

* Minimum required Android SDK level raised to 19 (Android 4.4 KitKat).
* Applied builder pattern to messages, IQs and presences.
* Introduce modular transport API.
* Support for end-to-end encryption using [XEP-0373 - OpenPGP for XMPP](https://xmpp.org/extensions/xep-0373.html).

API Changes
-----------

* Reworked Data-Form API by applying builder pattern.

**Warning:** This list may not be complete


### Further API additions/changes/removals and improvements

* Add support for [XEP-0107: User Mood](https://xmpp.org/extensions/xep-0107.html)
* Add support for [XEP-0118: UserTune](https://xmpp.org/extensions/xep-0118.html)
* Add support for [XEP-0221: Data Forms Media Element](https://xmpp.org/extensions/xep-0221.html)
* Add support for [XEP-0232: Software Information](https://xmpp.org/extensions/xep-0232.html)
* Add support for [XEP-0315: Data Forms XML Element](https://xmpp.org/extensions/xep-0315.html)
* Add support for [XEP-0328: JID Prep](https://xmpp.org/extensions/xep-0328.html)
* Add support for [XEP-0350: Data Forms Geolocation Element](https://xmpp.org/extensions/xep-0350.html)
* Add support for [XEP-0373: OpenPGP for XMPP](https://xmpp.org/extensions/xep-0373.html)
* Add support for [XEP-0374: OpenPGP for XMPP: Instant Messaging](https://xmpp.org/extensions/xep-0374.html)
* Add support for [XEP-0418: DNS Queries over XMPP (DoX)](https://xmpp.org/extensions/xep-0418.html)
* Add support for [XEP-0422: Message Fastening](https://xmpp.org/extensions/xep-0232.html)
* Add support for [XEP-0424: Message Retraction](https://xmpp.org/extensions/xep-0424.html)
* Add support for [XEP-0428: Fallback Indication](https://xmpp.org/extensions/xep-0428.html)
* Add support for [XEP-0: ](https://xmpp.org/extensions/xep-0.html)


Including Smack 4.4 into your project
=====================================

Smack 4.4 provides three artifacts as entry points that you can refer to when including Smack in your project: smack-java7, smack-java8-full and smack-android. **A typical Smack setup may also want to declare additional dependencies on smack-tcp, smack-extensions and smack-experimental, although this is not necessary when using the smack-java8-full**


Projects that target a JVM supporting Java7
-------------------------------------------

### With Gradle

```groovy
repositories {
  maven {
    url 'https://oss.sonatype.org/content/repositories/snapshots'
  }
  mavenCentral()
}
dependencies {
   compile "org.igniterealtime.smack:smack-java7:4.4.0"
   // Optional for XMPPTCPConnection
   compile "org.igniterealtime.smack:smack-tcp:4.4.0"
   // Optional for XMPP-IM (RFC 6121) support (Roster, Threaded Chats, …)
   compile "org.igniterealtime.smack:smack-im:4.4.0"
   // Optional for XMPP extensions support
   compile "org.igniterealtime.smack:smack-extensions:4.4.0"
}
```

### With Maven

```xml
<dependency>
        <groupId>org.igniterealtime.smack</groupId>
        <artifactId>smack-java7</artifactId>
        <version>4.4.0</version>
</dependency>
<dependency>
        <groupId>org.igniterealtime.smack</groupId>
        <artifactId>smack-tcp</artifactId>
        <version>4.4.0</version>
</dependency>
<dependency>
        <groupId>org.igniterealtime.smack</groupId>
        <artifactId>smack-im</artifactId>
        <version>4.4.0</version>
</dependency>
<dependency>
        <groupId>org.igniterealtime.smack</groupId>
        <artifactId>smack-extensions</artifactId>
        <version>4.4.0</version>
</dependency>
```

### With Ivy

```xml
<dependency org="org.igniterealtime.smack" name="smack-java7" rev="4.4.0"/>
<dependency org="org.igniterealtime.smack" name="smack-tcp" rev="4.4.0"/>
<dependency org="org.igniterealtime.smack" name="smack-extensions" rev="4.4.0"/>
```

Projects that target Android
----------------------------

### With Gradle

```groovy
repositories {
  maven {
    url 'https://oss.sonatype.org/content/repositories/snapshots'
  }
  mavenCentral()
}
```

#### Smack configuration with smack-extensions for XMPP over TCP

```groovy
dependencies {
  compile "org.igniterealtime.smack:smack-android-extensions:4.4.0"
  compile "org.igniterealtime.smack:smack-tcp:4.4.0"
}

configurations {
	all*.exclude group: 'xpp3', module: 'xpp3'
}
```

#### Minimal Smack configuration for XMPP over TCP

```groovy
dependencies {
  compile "org.igniterealtime.smack:smack-android:4.4.0"
  compile "org.igniterealtime.smack:smack-tcp:4.4.0"
}

configurations {
	all*.exclude group: 'xpp3', module: 'xpp3'
}
```

#### Smack configuration with experimental extensions ([XEP-0280](http://xmpp.org/extensions/xep-0280.html), [XEP-0352](http://xmpp.org/extensions/xep-0352.html), [XEP-0332](http://xmpp.org/extensions/xep-332.html), [XEP-0335](http://xmpp.org/extensions/xep-0335.html)) 
```groovy
dependencies {
  compile "org.igniterealtime.smack:smack-android-extensions:4.4.0"
  compile "org.igniterealtime.smack:smack-experimental:4.4.0"
  compile "org.igniterealtime.smack:smack-tcp:4.4.0"
}

configurations {
	all*.exclude group: 'xpp3', module: 'xpp3'
}
```

Using Eclipse's Android Development Tools (ADT) Ant based build
---------------------------------------------------------------

We recommend using the [MavenToAndroidAnt Python3](https://github.com/Flowdalic/MavenToAndroidAnt) script to fetch the required artifacts from maven central. Use the following artifact definition file

```
smackVersion=4.3.0
jxmppVersion=0.6.2
minidnsVersion=0.3.2
bouncycastleVersion=1.59
org.igniterealtime.smack,smack-android,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-android-extensions,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-core,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-im,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-tcp,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-extensions,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-experimental,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-resolver-minidns,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.igniterealtime.smack,smack-sasl-provided,$smackVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.jxmpp,jxmpp-core,$jxmppVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.jxmpp,jxmpp-util-cache,$jxmppVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.jxmpp,jxmpp-jid,$jxmppVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-core,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-client,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-android21,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-iterative-resolver,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-dnssec,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.minidns,minidns-hla,$minidnsVersion,1357B01865B2503C18453D208CAC2A9678548E35
org.bouncycastle,bcprov-jdk15on,$bouncycastleVersion,08F0AAB4D0C1A4BDDE340765B341DDB020FCB6AB
```
 
and save it as `artifacts.csv`. Now run

```
getMavenArtifactsNg.py -f artifacts.csv -p <projectdir>
```
 
to let the script download and install the artifacts into your Android Ant project.

What to do if there are any issues with this Smack version?
===========================================================

Please have a look at

https://github.com/igniterealtime/Smack/wiki/How-to-ask-for-help,-report-an-issue-and-possible-solve-the-problem-yourself

Please report bugs in the "Smack Developers" forum. The IRC channel `#smack` on freenode can be used to discuss Smack and to ask for help.
