**Inloggen (alleen met pin)**
> AT+CPIN=1234

**Bellen**
> ATD0031612345678

**Sms**
> AT+CMGF=1\n\n

> AT+CMGS=”0031612345678"

> .> bericht

_Ctrl-z + Enter (werkt niet in Android)_

**Gprs**
> AT+CGDCONT=1,”IP”,”free”

> AT+CSTT=”free”,”raymond”,”password”

> AT+CIPSTART=”TCP”,www.google.com”,80

> AT+CIFSR