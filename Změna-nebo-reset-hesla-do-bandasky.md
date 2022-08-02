Změna nebo reset hesla do bandasky

Pro přihlášení se k správě uživatelů je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo které se k Vám dostane jinou cestou ( sms, telefonicky, … ). Tento login a heslo jsou jen pro vytvoření tunelu a je společný pro všechny kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. Zde uvedeme vzor pro OS Windows a free program plink.exe. 

vzor volání pro vytvoření tunelu je 
plink -N -L 127.0.0.240:9090:127.0.0.1:9090 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)
takže pak připojení je na lokálním počítači kde byl spuštěn plink se připojujme na 127.0.0.240:9090 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/182434353-264580b9-ac66-4677-94c5-893e2dd5fd54.png)

Pro správu uživatelů je nutné se přihlásit jako „admbandaskankp“ (má práva na správu uživatelů) link  

![image](https://user-images.githubusercontent.com/73490378/182434421-c2695afa-6c3e-41e3-b074-57ca8d580fd4.png)

Url pro přihlášení je http://127.0.0.240:9090/realms/Bandaska/protocol/openid-connect/auth?client_id=security-admin-console&redirect_uri=http%3A%2F%2F127.0.0.240%3A9090%2Fadmin%2FBandaska%2Fconsole%2F%23%2Frealms%2FBandaska%2Fusers&state=b19543c6-de03-48ea-9f82-d9c31b102f53&response_mode=fragment&response_type=code&scope=openid&nonce=c1b2b2b9-60e9-47ea-8db0-59a624b3c51f&code_challenge=wuuWCMRHpxrtY_X228YxUfbUUrqUNzt0cg4YyWWyXfM&code_challenge_method=S256

Po přihlášení se zobrazí následná obrazovka

![image](https://user-images.githubusercontent.com/73490378/182434514-a6b03e1a-017d-4a00-9a93-65186ec575a7.png)

Po zadání krátkého textu a dvojklik na „lupu“ (vyznačená červeně) vyhledá zadanou část ale jen v „Username“ (zjištěno experimentálně) 

![image](https://user-images.githubusercontent.com/73490378/182434590-d13cd10b-c4e7-4d45-a6db-db208d5e419b.png)


Po stisku tlačítka „View all users“ (vyznačená červeně)  zobrazí všechny záznamy a v dolní části jsou tlačítka pro pohyb v stránkach.

![image](https://user-images.githubusercontent.com/73490378/182434658-0b53aa65-798f-447b-b43f-096d072982b8.png)


Pro přidání nového uživatele je tlačítko „Add user“ (vyznačená červeně) 

![image](https://user-images.githubusercontent.com/73490378/182434715-a4e7d56b-101d-44b6-93ca-ebb2927973c9.png)

Po stisku se objeví základní formulář pro zadání nového uživatele. Uživatele je nutné zařadit do skupiny buď „standarduser“ nebo „superuser“. Klad bych značný důraz na korektní vyplnění emailu.
Poznámky:
pro výběr skupiny je nutné zadat alespoň jedno písmeno z názvu skupiny ja dávám „s“ přesně podle  vzorového zadávaní
ani jedna z těchto skupin nevytvoří uživatele, který bude moct editovat uživatele v „Realmu“ „Bandaska“
pro vytvoření uživatele, který umí editovat uživatele včetně zakládaní a mazání jsou nutné práva na úrovní správce celé instance KeyCloaku
také ve stávající konfiguraci, není možné nastavit správce „sigly“ který, by mohl spravovat knihovníky v rámci „sigly“
takže jsou zavedeni dva administrátoři pro správu uživatelů v rámci realmu „Bandaska“ a to „admbandaskankp“ a „admbandaskacosmotron“ 

![image](https://user-images.githubusercontent.com/73490378/182434785-b7a078fa-567f-464c-8d54-f34b7d5aab27.png)

Po stisku klávesy „Save“ se uloží základní informace o uživateli a je možné zadávat další parametry

![image](https://user-images.githubusercontent.com/73490378/182437477-a04854e4-94d3-44ab-b8ba-7784ed59537e.png)


Jako první se vyplní „Credentials“ . Takže heslo. Pokud necháme nabídku „Temporary“ na „ON“ tak dojde k ověření hesla tak jak jsme jej nastavily a obratem si systém vyžádá nastavení nového hesla které je po potvrzení platné. Pokud zůstane „Temporary“ na „OFF“ tak je heslo tak jak jej nastavíme. Samozřejmě uživatel si jej následně může změnit, podle popisu v dokumentu „Změna nebo reset hesla do bandasky.doc“

![image](https://user-images.githubusercontent.com/73490378/182437588-4c1db9fe-53d4-4745-b30c-e6c2d38a938d.png)

po stisku tlačítka „Set Password“ je nutné opětovně potvrdit nastavení hesla

![image](https://user-images.githubusercontent.com/73490378/182437655-1fa6de2b-8e40-427a-95a5-2d7c4b7c9cf3.png)

Po opětovném potvrzení se nám zobrazí následující obrazovka

![image](https://user-images.githubusercontent.com/73490378/182437724-b8f181f3-e89a-48be-9d12-e10a4d3fc8c2.png)


Takto nastavený uživatel (je založen a má nastavené heslo ) se přihlásí ale nemůže provést žádnou „extend service“ operaci tzn. Vložení záznamu nebo update existujícího. Pro plné aktivování je nutné zavést „Attributes“ standardně jsou prázdné.

![image](https://user-images.githubusercontent.com/73490378/182437886-3e66778f-31ff-4d3a-b43c-e0b2bd2c24c9.png)


Vzor korektně vyplněných „Attributes“

![image](https://user-images.githubusercontent.com/73490378/182437936-f636d58a-a53a-4182-bfef-b6741aac2821.png)


Až budou vyplněny attributy „sigla“ a „supervisor“ tak uživatel může provádět update nebo insert do „bandasky“
Význam jednotlivých attributu:
„locale“ mělo by být vyplněno „cs“ je to čeština. To znamená že texty pokud nalezen jejich překlad do češtiny tak  budou vypsány česky.
„sigla“ měla by být sigla knihovny neprovádí se žádná kontrola správnosti 
„supervisor“ musí být „0“ nebo „1“ tzn. buď  je nebo není supervizor.
Teoreticky je možné přidávat i další attributy ale nezpracovávají se, ale zůstávají uloženy u uživatele. Mohla by to být „poznamka“, „telefon“ 

Poznámka:
**Pokud uživatel bude ve stavu „že si musí změnit heslo“ systém ho bere jako nenastaveného tzn. nepovolí provádět operace nad bandaskou.**