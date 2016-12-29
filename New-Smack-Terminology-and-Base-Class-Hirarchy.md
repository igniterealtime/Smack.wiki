
Old (current) Smack  | New Smack (5.0)    | Notes
---------------------|--------------------|-----------
Packet               | Stanza (Smack 4.1) | Packet is not an XMPP term
PacketExtension      | Extension Element  | So is packet extension
Service name         | XMPP domain        | XMPP domain is more verbose
PacketFilter         | StanzaMatcher      | Filter is ambiguous: Does the filter withhold or pass?


```text
                                                       XMPPStream

                     XmppC2SStream                     (XmppS2CStream)                     (XmppS2SStream)

XmppClientTcpConnection         XmppClientBoshConnection
```