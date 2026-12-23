# DIALVAL release notes

> New accounts confirm an email address or cell phone number with a code
>
> By Marc (Dialsoft) and Claude (Anthropic AI).

Newest first. Each `## vX.Y` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALVAL\DIALVAL.RLN.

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
