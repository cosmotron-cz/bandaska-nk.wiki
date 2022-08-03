Změna nebo reset hesla do bandasky

Pro přihlášení se k správě uživatelů je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo které se k Vám dostane jinou cestou ( sms, telefonicky, … ). Tento login a heslo jsou jen pro vytvoření tunelu a je společný pro všechny kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. Zde uvedeme vzor pro OS Windows a free program plink.exe. 

vzor volání pro vytvoření tunelu je 
plink -N -L 127.0.0.240:9090:127.0.0.1:9090 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)
takže pak připojení je na lokálním počítači kde byl spuštěn plink se připojujme na 127.0.0.240:9090 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/182616660-9e14f990-6e1c-4d17-8350-14835dd0d463.png)

Změna hesla :
po aktivaci tunelu otevřeme url  http://127.0.0.240:9090/realms/Bandaska/account/?referrer=security-admin-console&referrer_uri=http%3A%2F%2F127.0.0.240%3A9090%2Fauth%2Fadmin%2FBandaska%2Fconsole%2F%23%2Fforbidden#/security/signingin

Následně se zobrazí standardní přihlašovací stránka a je nutné se přihlásit korektním loginem (Username) a heslem.

![image](https://user-images.githubusercontent.com/73490378/182616865-e7110311-f6f9-49d6-8315-4aa5be5df2cb.png)

Zobrazí se stránka pro změnu hesla. Stisk tlačítka „Update“

![image](https://user-images.githubusercontent.com/73490378/182616963-5f456e9d-38c1-4dfe-b73f-2db883ce7238.png)

Po stisku tlačítka „Update“ se zobrazí následující stránka kde je možné zadat nové heslo.

![image](https://user-images.githubusercontent.com/73490378/182617040-92e28ed8-861d-4266-852a-11bd6c2b3ae5.png)

Po zadání nového hesla se aktualizuje a je jej možné použít pro další přihlášení.

Zapomenuté heslo
Vyžaduje aby byla zadaná korektní e-mail adresa u uživatele. Otevřeme url: 
Odkaz vede přímo na stránku „Zapomněli jste heslo"
http://127.0.0.240:9090/realms/Bandaska/login-actions/reset-credentials?client_id=account-console
Odkaz vede na standardní stránku pro přihlášení kde je nabídka „Zapomenuté heslo?“
http://127.0.0.240:9090/realms/Bandaska/protocol/openid-connect/auth?client_id=account-console&redirect_uri=http%3A%2F%2F127.0.0.240%3A9090%2Frealms%2FBandaska%2Faccount%2F%23%2F&state=617bb424-89c9-453b-84b4-942a5f788068&response_mode=fragment&response_type=code&scope=openid&nonce=ea17911d-a538-4327-81a4-99701de44896&code_challenge=txtUqtxEudlE0SzRW1U_anMv8PjbyhEs0WGeVAP9T8Y&code_challenge_method=S256

Po otevření uvedeného odkazu se zobrazí standardní přihlašovací stránka kde je i odkaz
„Zapomenuté heslo?“ ( označené červeně )

![image](https://user-images.githubusercontent.com/73490378/182617191-ed2ab4cb-2345-4b51-97b5-5bc45e8f0ef2.png)

Po kliknutí se zobrazí stránka  „Zapomněli jste heslo" 

![image](https://user-images.githubusercontent.com/73490378/182617405-7e1af7fd-d7c7-4afe-b7bb-d3707361310e.png)

Po zadání korektního přihlašovacího jména - loginu (Username)  nebo e-mailu se zobrazí následující hláška.

![image](https://user-images.githubusercontent.com/73490378/182617504-3d891b3a-e1c8-4d5a-bd42-2cdaf21ab0c3.png)

A dojde na zadaný e-mail(ale musí existovat v „Realmu Bandaska“) nebo login (ten ale musí existovat v „Realmu Bandaska“ a musí mít vyplněn e-mail ).  Pokud je splněna alespoň jedna podmínka  dojde následný email:

![image](https://user-images.githubusercontent.com/73490378/182617604-4af4e1cb-ab6e-4b1b-aa7f-f500e89695d7.png)

Poznámka:
Upozorňuji na čas po který je aktivní odkaz pro „reset“ hesla  ( 5 minut ).

Po kliknutí na „Odkaz na obnovení prověření“  se zobrazí stránka pro nastavení nového hesla

![image](https://user-images.githubusercontent.com/73490378/182617753-e8ec2da4-c671-4e04-91e0-7f46edc4b4e4.png)


Po zadání nového hesla korektně se zobrazí informace o provedené změně.

![image](https://user-images.githubusercontent.com/73490378/182617851-ca273f84-4bd9-4896-b447-9b9560a44910.png)


Doporučuji obratem ověřit správnou změnu hesla na url http://127.0.0.240:9090/realms/Bandaska/account/#/

V případě problémů kontaktovat správce „bandasky“  na emailu bandaska@cosmotron.cz