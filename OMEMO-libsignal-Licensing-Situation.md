
```
               IM App / GPLv3 *and* APLv2 compatible license
              /            \
             / (A)           \ (B)
           ↙                   ↘
smack / APLv2  <-------  smack-omemo-signal / GPLv3
                  (C)             |
                                  ↓ (D)
                       libsignal-protocol-java / GPLv3
```
An application that utilizes Smack (A) and smack-omemo-signal (B) **must** be licensed under the GPLv3, since smack-omemo-signal uses [libsignal-protocol-java](https://github.com/WhisperSystems/libsignal-protocol-java) (D), which is licensed under the GPLv3.

Since the Free Software Foundation considers the Apache License, Version 2.0 to be a free software license, compatible with version 3 of the GPL, smack-omemo-signal can implement smack interfaces and call smack methods (C).
Unfortunately the GPLv3 is incomaptible with the APLv2, so applications using GPLv3 code must be licensed under the GPLv3.

Legend:
- [GPLv3](https://www.gnu.org/licenses/gpl.html): GNU Public License, Version 3.0
- [APLv2](https://www.apache.org/licenses/LICENSE-2.0): Apache License, Version 2.0
- X <- Y: X uses Y