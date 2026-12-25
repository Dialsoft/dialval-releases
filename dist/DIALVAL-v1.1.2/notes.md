
> Emails and texts now go out through the BBS's own internet routines

- **No Windows threads any more.** Before, every email or text message ran in
  a Windows thread of its own. Now DIALVAL uses the BBS's own non-blocking
  connections (GALTCPIP) and name lookup (GALDNS), as section 32.2 of the v10
  Developer's Guide asks. Each step does what is ready and returns, so callers
  are never held up.
- **Shutting down is immediate**, also while a message is on its way.
- **Connections are as secure as before.** Windows still does the encryption
  (TLS 1.2), and a password is still only sent after the server's certificate
  was checked against its name and the authorities Windows trusts. That check
  now uses only what is already on the computer, because a download could hold
  up the BBS.
- **Email through Gmail fixed.** Gmail asks every program for a certificate of
  its own, and earlier versions gave up there instead of going on without one
  ("no TLS here", Windows error 00090320).
- Clearer answers when a test fails: "no answer in time", "server name not
  found", "the BBS has no name server set".
- DIALVAL now needs the BBS modules GALTCPIP and GALDNS (TCP/IP and Domain Name
  Service). They are part of The Major BBS v10. Servers are looked up through
  the name server set in the BBS, no longer through Windows.
- Texts no longer use a proxy server set in Windows.
- Settings, data and `DIALVAL.MSG` options have not changed.

