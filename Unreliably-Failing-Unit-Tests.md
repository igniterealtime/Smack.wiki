- `org.jivesoftware.smackx.bytestreams.socks5.InitiationListenerTest`

   Has a `Thread.sleep(200)` which should be replaced with a proper synchronization primitive.

- org.jivesoftware.smackx.bytestreams.socks5.Socks5ClientForInitiatorTest > shouldSuccessfullyConnectThroughLocalSocks5Proxy FAILED
    org.jivesoftware.smack.SmackException at Socks5ClientForInitiatorTest.java:178

- org.jivesoftware.smackx.bytestreams.socks5.Socks5ClientForInitiatorTest > shouldSuccessfullyEstablishConnectionAndActivateSocks5Proxy FAILED
    org.jivesoftware.smack.SmackException at Socks5ClientForInitiatorTest.java:279
        Caused by: java.util.concurrent.ExecutionException at Socks5ClientForInitiatorTest.java:279
            Caused by: java.lang.IllegalArgumentException

- org.jivesoftware.smackx.bytestreams.socks5.Socks5ClientForInitiatorTest > shouldFailIfTargetIsNotConnectedToLocalSocks5Proxy FAILED
    java.lang.AssertionError at Socks5ClientForInitiatorTest.java:116

- org.jivesoftware.smackx.bytestreams.socks5.Socks5ClientForInitiatorTest > shouldFailIfActivateSocks5ProxyFails FAILED
    org.jivesoftware.smack.SmackException at Socks5ClientForInitiatorTest.java:227
        Caused by: java.util.concurrent.ExecutionException at Socks5ClientForInitiatorTest.java:227
            Caused by: java.lang.IllegalArgumentException
