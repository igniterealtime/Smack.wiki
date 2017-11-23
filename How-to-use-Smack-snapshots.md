# Smack Snapshots on Maven Central

```groovy
repositories {
     maven {
         url 'https://oss.sonatype.org/content/repositories/snapshots/'
     }
}

smackVersion = '4.2.2-SNAPSHOT'
```

# Unique Smack Snapshots on the Ignite Realtime Maven Repository

```groovy
repositories {
     maven {
         url 'http://igniterealtime.org/repo/'
     }
}
```

TODO: Explain version handling for unique snapshot artifacts.