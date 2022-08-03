Založení kompletního uživatele do bandasky

Pro přihlášení se k správě uživatelů je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo které se k Vám dostane jinou cestou ( sms, telefonicky, … ). Tento login a heslo jsou jen pro vytvoření tunelu a je společný pro všechny kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. Zde uvedeme vzor pro OS Windows a free program plink.exe. 

vzor volání pro vytvoření tunelu je 
plink -N -L 127.0.0.240:9090:127.0.0.1:9090 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)
takže pak připojení je na lokálním počítači kde byl spuštěn plink se připojujme na 127.0.0.240:9090 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/182618402-83b81ef7-183b-423d-8638-73f219c8e840.png)

Pro správu uživatelů je nutné se přihlásit jako „admbandaskankp“ (má práva na správu uživatelů) link  

![image](https://user-images.githubusercontent.com/73490378/182618571-dff75f6b-9a1b-4daa-9f92-fafe17277917.png)

Url pro přihlášení je http://127.0.0.240:9090/realms/Bandaska/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=http%3A%2F%2F127.0.0.240%3A9090%2Fadmin%2FBandaska%2Fconsole%2F%23%2Frealms%2FBandaska%2Fusers&state=b19543c6-de03-48ea-9f82-d9c31b102f53&response_mode=fragment&response_type=code&scope=openid&nonce=c1b2b2b9-60e9-47ea-8db0-59a624b3c51f&code_challenge=wuuWCMRHpxrtY_X228YxUfbUUrqUNzt0cg4YyWWyXfM&code_challenge_method=S256

Po přihlášení se zobrazí následná obrazovka

![image](https://user-images.githubusercontent.com/73490378/182618670-71c205de-879d-47a1-89fd-5b1f5f83b1bc.png)

Po zadání krátkého textu a dvojklik na „lupu“ (vyznačená červeně) vyhledá zadanou část ale jen v „Username“ (zjištěno experimentálně) 

![image](https://user-images.githubusercontent.com/73490378/182618721-54d51f2e-6f9f-4a7e-9138-18c4663afd3b.png)

Po stisku tlačítka „View all users“ (vyznačená červeně)  zobrazí všechny záznamy a v dolní části jsou tlačítka pro pohyb v stránkach.

![image](https://user-images.githubusercontent.com/73490378/182618799-29d87a8b-339b-40c5-8185-90f89d867f73.png)

Pro přidání nového uživatele je tlačítko „Add user“ (vyznačená červeně) 

![image](https://user-images.githubusercontent.com/73490378/182618907-4220f6e7-1b32-43ac-aebe-52b367da7edc.png)

Po stisku se objeví základní formulář pro zadání nového uživatele. Uživatele je nutné zařadit do skupiny buď „standarduser“ nebo „superuser“. Klad bych značný důraz na korektní vyplnění emailu.
Poznámky:
pro výběr skupiny je nutné zadat alespoň jedno písmeno z názvu skupiny ja dávám „s“ přesně podle  vzorového zadávaní
ani jedna z těchto skupin nevytvoří uživatele, který bude moct editovat uživatele v „Realmu“ „Bandaska“
pro vytvoření uživatele, který umí editovat uživatele včetně zakládaní a mazání jsou nutné práva na úrovní správce celé instance KeyCloaku
také ve stávající konfiguraci, není možné nastavit správce „sigly“ který, by mohl spravovat knihovníky v rámci „sigly“
takže jsou zavedeni dva administrátoři pro správu uživatelů v rámci realmu „Bandaska“ a to „admbandaskankp“ a „admbandaskacosmotron“ 

![image](https://user-images.githubusercontent.com/73490378/182619035-42d164fd-8436-4003-ab8a-74a0e116551e.png)

Po stisku klávesy „Save“ se uloží základní informace o uživateli a je možné zadávat další parametry

![image](https://user-images.githubusercontent.com/73490378/182619082-778b6c6f-747e-4145-9fa0-4bf1d9f75700.png)

Jako první se vyplní „Credentials“ . Takže heslo. Pokud necháme nabídku „Temporary“ na „ON“ tak dojde k ověření hesla tak jak jsme jej nastavily a obratem si systém vyžádá nastavení nového hesla které je po potvrzení platné. Pokud zůstane „Temporary“ na „OFF“ tak je heslo tak jak jej nastavíme. Samozřejmě uživatel si jej následně může změnit, podle popisu v dokumentu „Změna nebo reset hesla do bandasky.doc“

![image](https://user-images.githubusercontent.com/73490378/182619167-74b77b3d-5e30-4c12-bfda-92243b3d18c3.png)

po stisku tlačítka „Set Password“ je nutné opětovně potvrdit nastavení hesla

![image](https://user-images.githubusercontent.com/73490378/182619222-e50ae2e7-8d93-4111-8d9b-0b4fee8916ca.png)

Po opětovném potvrzení se nám zobrazí následující obrazovka

![image](https://user-images.githubusercontent.com/73490378/182619298-b947cc89-36f0-4fba-8077-109520590804.png)


Takto nastavený uživatel (je založen a má nastavené heslo ) se přihlásí ale nemůže provést žádnou „extend service“ operaci tzn. Vložení záznamu nebo update existujícího. Pro plné aktivování je nutné zavést „Attributes“ standardně jsou prázdné.

![image](https://user-images.githubusercontent.com/73490378/182619391-cb26355c-4b44-463e-9925-4a8491b9aee9.png)

Vzor korektně vyplněných „Attributes“

![image](https://user-images.githubusercontent.com/73490378/182619445-b33255e8-ef91-4cc0-845c-4e54cd506b28.png)

Až budou vyplněny attributy „sigla“ a „supervisor“ tak uživatel může provádět update nebo insert do „bandasky“
Význam jednotlivých attributu:
„locale“ mělo by být vyplněno „cs“ je to čeština. To znamená že texty pokud nalezen jejich překlad do češtiny tak  budou vypsány česky.
„sigla“ měla by být sigla knihovny neprovádí se žádná kontrola správnosti 
„supervisor“ musí být „0“ nebo „1“ tzn. buď  je nebo není supervizor.
Teoreticky je možné přidávat i další attributy ale nezpracovávají se, ale zůstávají uloženy u uživatele. Mohla by to být „poznamka“, „telefon“ 

Poznámka:
Pokud uživatel bude ve stavu „že si musí změnit heslo“ systém ho bere jako nenastaveného tzn. nepovolí provádět operace nad bandaskou.