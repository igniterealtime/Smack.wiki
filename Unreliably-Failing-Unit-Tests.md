- `org.jivesoftware.smackx.bytestreams.socks5.InitiationListenerTest > shouldRespondWithError FAILED`
    `org.mockito.exceptions.verification.WantedButNotInvoked at InitiationListenerTest.java:100`

- `org.jivesoftware.smackx.bytestreams.socks5.InitiationListenerTest > shouldInvokeAllRequestsListenerIfUserListenerExists FAILED`
    `org.mockito.exceptions.verification.WantedButNotInvoked at InitiationListenerTest.java:262`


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
