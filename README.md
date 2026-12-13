# NFC Lab

A dependency-free Web NFC explorer for Android Chrome over HTTPS. Enable NFC in Android settings, open the page, start scanning and hold an NDEF-compatible tag near the phone. No backend or persistent storage. Session history is capped at 100 reads; exported JSON may contain private tag contents. Never share exports indiscriminately.

Read-only by default. Optional text, HTTP(S) URL and JSON writer replaces existing NDEF contents after confirmation. Only write to tags you own. No raw sector access, payment card access, emulation or irreversible locking. Binary records are shown as hex with a best-effort text preview. Nested records are not expanded in v0.1.

Deploy via GitHub Pages from the root of the default branch.
