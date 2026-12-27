# DIALVAL release notes

> New accounts confirm an email address or cell phone number with a code
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALVAL\DIALVAL.RLN.

## v1.1.4 (2026-12-27) Emails and texts go out again

> Emails and texts go out again: 1.1.2 and 1.1.3 waited for an answer that never came

Fixed
- **1.1.2 and 1.1.3 sent no email on our v10 test board.** Every try, also the
  Sysop's test (key T), ended with "connecting: no answer in time". The BBS made
  the connection, but did not tell DIALVAL about it the way the guide
  describes. DIALVAL now asks in a way that works. Text messages use the same
  connections and get the same fix.
- The BBS's "(N)onstop, (Q)uit, or (C)ontinue?" no longer shows up above
  DIALVAL's windows.
- Empty lines are back in the windows and in the emails. In "Type Your Code"
  the address ran into the next sentence.

Nothing else has changed. Your settings, texts you edited and data stay as they
are.

## v1.1.3 (2026-12-26) NEXT and BACK no longer lock the settings pages

> Turning from one settings page to the next no longer locks up the line

Fixed
- Choosing **NEXT** or **BACK** in the Exit field of a settings page locked up
  the Sysop's line until it was hung up. 1.0, 1.1.1 and 1.1.2 have this
  fault. The page now closes the way SAVE does, is saved, and the other page
  opens.
- If the line drops while a settings page is open, nothing on that page is
  saved. Before, a page that was only half filled in could be.

Nothing else has changed. Your settings and data stay as they are.

## v1.1.2 (2026-12-24) No more Windows threads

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

## v1.1.1 (2026-12-24) New installer

> A new installer and uninstaller, with the Dialsoft logo animation

- Every build now has a revision number of its own, such as 1.1.1. The last
  number goes up with each build, and the file name, the setup and uninstall
  windows, Windows Settings, the program and these notes all show it.
- **New installer.** It checks your folder as you type, finds the version you have, and says what to do next when it is done. Your settings and data are kept, as before.
- **It notices a running BBS**, waits until you have shut it down, and never replaces files under it. That also holds for a silent installation (`/S`).
- **New uninstaller.** It lists what goes and what stays. Your data is only deleted when you tick the box and confirm it.
- **Listed in Windows Settings > Apps**, so you can remove it there too. For this, Setup now writes one registry entry.
- `DIALINST.LOG` in the DIALVAL folder records what Setup did.
- The module itself has not changed.

## v1.0 (2026-12-23) First release

> New callers prove they are real: we send a code by email or text message, and they type it in

For callers
- Right after signing up, a new caller picks email or text message, gets a
  code, and types it in. After that they are never asked again.
- Hanging up is fine: log on again with the code and carry on.
- Every page says why it asks, what can go wrong and what to do about it.
- Validated callers can move their account to another address or number.

For the sysop
- Email through Gmail or any other mail server with encryption, or through the
  BBS's own internet mail. Text messages through Twilio Verify (a paid service).
- Nobody is asked anything until email or text messages are set up. Accounts
  that existed before DIALVAL are left alone unless you say otherwise, and
  Sysops are never asked.
- Limits per account, address, caller and day, so nobody can run up your text
  bill. Numbers outside the countries you allow are refused.
- One account per address or number (you can change that), and a list of
  throwaway email services that are refused.
- If the mail or text service is down, new callers can come in for that visit.
  You can also approve anybody by hand.
- An optional key for validated accounts, to lock menu pages with.
- Three settings pages, a waiting list, a done list, a reset, and a test
  message that shows exactly what the server answered.
- The mail password and the Twilio token are stored encrypted and never shown
  or logged. Codes are never stored readable.

Good to know
- The check runs at terminal logons. FTP, POP3 and web logons are not checked by
  the BBS's module interface; lock those areas with the key for validated
  accounts.
- Tested on a simulated BBS and against stand-in mail and Twilio servers. It has
  not run on a real board or against the real Gmail and Twilio services yet, so
  send yourself a test message (key T) after setting it up.
