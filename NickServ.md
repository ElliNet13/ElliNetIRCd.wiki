# NickServ
NickServ is a built in bot on ElliNetIRCd

> [!NOTE]
> The idea of this bot is from Anope.

> [!WARNING]
> NickServ was added in version `v1.4.0.dev3`

> [!WARNING]
> NickServ was upgraded in version `v2.1.0`, this page is not updated yet, send HELP to NickServ for commands.

## NickServ accounts and operators
If you are a operator and you register you will only receive +o after logging in. 

## Commands

### HELP
See all commands in the current version of ElliNetIRCd.

Usage: `/msg NickServ HELP`

### REGISTER
Register with your password and optionally a email. Email does not yet have a purpose. Grants you mode +r when you register.

Usage: `/msg NickServ REGISTER <password> [email]`

### IDENTIFY/LOGIN
Logs you into the account of your nickname.

Usage: `/msg NickServ IDENTIFY <password>`