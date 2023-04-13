Pro přihlášení se ke správě uživatelů je nutné vytvořit ssh tunel, podobně jako pro připojení k bandasce. Pro tento tunel je login „bandaska“ a heslo, které se k Vám dostane jinou cestou (sms, telefonicky). Tento login a heslo jsou jen pro vytvoření tunelu a je společný pro všechny, kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. 

**Pro OS Windows lze použít volně dostupný program plink.exe. Příklad volání pro vytvoření tunelu:**

`plink -N -L 9090:127.0.0.1:9090 bandaska@bandaska.nkp.cz`

**Příklad volání pro OS Linux:**

`ssh -N -L 9090:127.0.0.1:9090 bandaska@bandaska.nkp.cz`

Na lokálním počítači se pak připojujeme na 127.0.0.1:9090. 

Místo IP 127.0.0.1 lze použít např. 127.0.0.240. Pak by tunel ve windows verzi vypadal takto:

`plink -N -L 127.0.0.240:9090:127.0.0.1:9090 bandaska@bandaska.nkp.cz`

**Změna hesla**

Otevřeme URL:  
http://127.0.0.1:9090/realms/Bandaska/account/?referrer=security-admin-console&referrer_uri=http%3A%2F%2F127.0.0.1%3A9090%2Fauth%2Fadmin%2FBandaska%2Fconsole%2F%23%2Fforbidden#/security/signingin

Zobrazí se přihlašovací stránka a je nutné se přihlásit svým uživatelským jménem a heslem.

![image](https://user-images.githubusercontent.com/73490378/182616865-e7110311-f6f9-49d6-8315-4aa5be5df2cb.png)

Zobrazí se stránka pro změnu hesla. Stisk tlačítka „Update“.

![image](https://user-images.githubusercontent.com/73490378/182616963-5f456e9d-38c1-4dfe-b73f-2db883ce7238.png)

Po stisku tlačítka „Update“ se zobrazí následující stránka, kde je možné zadat nové heslo.

![image](https://user-images.githubusercontent.com/73490378/182617040-92e28ed8-861d-4266-852a-11bd6c2b3ae5.png)

Heslo se aktualizuje a je možné ho použít pro další přihlášení.

**Zapomenuté heslo**

Vyžaduje, aby byla zadaná korektní mailová adresa u uživatele. 

Pro změnu hesla otevřeme URL:

http://127.0.0.1:9090/realms/Bandaska/login-actions/reset-credentials?client_id=account-console

Případně můžeme kliknout na "Zapomenuté heslo?" v přihlašovacím dialogu:

![image](https://user-images.githubusercontent.com/73490378/182617191-ed2ab4cb-2345-4b51-97b5-5bc45e8f0ef2.png)


Zobrazí se stránka „Zapomněli jste heslo?":

![image](https://user-images.githubusercontent.com/73490378/182617405-7e1af7fd-d7c7-4afe-b7bb-d3707361310e.png)

Po zadání přihlašovacího jména nebo e-mailu se zobrazí následující hláška:

![image](https://user-images.githubusercontent.com/73490378/182617504-3d891b3a-e1c8-4d5a-bd42-2cdaf21ab0c3.png)

Poté obdržíte následující mail:

![image](https://user-images.githubusercontent.com/73490378/182617604-4af4e1cb-ab6e-4b1b-aa7f-f500e89695d7.png)

Poznámka: Upozorňuji na čas, po který je aktivní odkaz pro „reset“ hesla - 5 minut.

Po kliknutí na „Odkaz na obnovení pověření“ se zobrazí stránka pro nastavení nového hesla:

![image](https://user-images.githubusercontent.com/73490378/182617753-e8ec2da4-c671-4e04-91e0-7f46edc4b4e4.png)

Po zadání nového hesla se zobrazí informace o provedené změně:

![image](https://user-images.githubusercontent.com/73490378/182617851-ca273f84-4bd9-4896-b447-9b9560a44910.png)

V případě problémů kontaktujte správce bandasky na emailu bandaska@cosmotron.cz