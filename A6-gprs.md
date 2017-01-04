[AT commands] (http://www.elecrow.com/download/A6%20module%20AT%20commands.pdf)
[AT commands chinees](http://www.elecrow.com/download/A6%20module%20AT%20commands.pdf)

**Inloggen (alleen met pin)**
> AT+CPIN=1234

**Bellen**
> ATD0031612345678

> ATH // ophangen

**Sms**
> AT+CMGF=1

> AT+CMGS=0031612345678

> .> bericht

Serial.println((char)26);

0x1A

_Ctrl-z + Enter (werkt niet in Android)_

**Gprs**
> AT+CGDCONT=1,”IP”,”free”

> AT+CSTT=”free”,”raymond”,”password”

> AT+CIPSTART=”TCP”,www.google.com”,80

> AT+CIFSR