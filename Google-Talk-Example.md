```
package minimal;

import org.jivesoftware.smack.SmackException;
import org.jivesoftware.smack.XMPPException;
import org.jivesoftware.smack.chat2.Chat;
import org.jivesoftware.smack.chat2.ChatManager;
import org.jivesoftware.smack.packet.Message;
import org.jivesoftware.smack.packet.Stanza;
import org.jivesoftware.smack.roster.Roster;
import org.jivesoftware.smack.roster.RosterEntry;
import org.jivesoftware.smack.tcp.XMPPTCPConnection;
import org.jivesoftware.smack.tcp.XMPPTCPConnectionConfiguration;
import org.jxmpp.jid.EntityBareJid;
import org.jxmpp.jid.impl.JidCreate;

import java.io.IOException;

public class Main {
    private final static String GTALK_USER = "you@gmail.com";
    // create new password: https://support.google.com/accounts/answer/185833?hl=en
    private final static String GTALK_PASS = "xxxxxxxxxxxxxxxx";
    // start main and have a look for all contact entries
    private final static String GTALK_TARGET = "abcdefghijklmnopqrstuvwxyz@public.talk.google.com";

    public static void main(String[] args) throws Exception {
        try {
            XMPPTCPConnectionConfiguration connConfig = XMPPTCPConnectionConfiguration
                    .builder()//
                    .setXmppDomain("google.com")//
                    .setDebuggerEnabled(true)//
                    .build();

            XMPPTCPConnection conn = new XMPPTCPConnection(connConfig) {
                @Override
                protected void sendStanzaInternal(Stanza stanza) throws SmackException.NotConnectedException, InterruptedException {
                    if (stanza instanceof Message) {
                        // TODO it seems that setType is required for google talk....
                        Message message = (Message) stanza;
                        message.setType(Message.Type.chat);
                    }
                    super.sendStanzaInternal(stanza);
                }
            };

            System.out.println("connecting");
            conn.connect();

            System.out.println("login");
            conn.login(GTALK_USER, GTALK_PASS);

            // some time is required to load roster
            Thread.sleep(1000);
            System.out.println("\n\n\n");
            for (RosterEntry entry : Roster.getInstanceFor(conn).getEntries()) {
                System.out.printf("contact %s: %s\n", entry.getName(), entry.getJid());
            }
            System.out.println("\n\n\n");

            System.out.println("sending...");
            ChatManager chatManager = ChatManager.getInstanceFor(conn);
            EntityBareJid to = JidCreate.entityBareFrom(GTALK_TARGET);
            Chat chat = chatManager.chatWith(to);
            chat.send("hello world!");

            System.out.println("waiting 5 seconds...");
            Thread.sleep(5000);

            System.out.println("disconnect");
            conn.disconnect();
        } catch (XMPPException | InterruptedException | IOException | SmackException e) {
            e.printStackTrace();
        }
    }
}
```