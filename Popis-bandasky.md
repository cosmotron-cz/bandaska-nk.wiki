### Formát záznamů

Bandaska přijímá záznamy v MARC21.

### Znaková sada

Je podporováno UTF-8 kódování.

### Povolené typy záznamů

* jmenné autority - jména, korporace, akce (100, 110, 111)
* věcné autority - geografické a formální autority (151, 155)

### Kontroly záznamů

* Kontrola záznamů je řešena na straně Alephu v NK.
* Pokud jde o aktualizaci záznamu autority (nejde o návrh nové autority) není povolena změna polí: 000 (návěstí), 001, 005, 008, 040 (lze přidat podpole $e s hodnotou "rda"), 906 (lze pouze přidat nové pole 906 s vyplněným podpolem $c), 920, 930.

### Příklad návrhu nové autority
<pre>
000    -----nz--a22-----n--4500
001    new
005    20220219163837.3
008    220219|n|aznnnaabn-----------n-a|a------
040    $a ABG001 $b cze $e rda
100 1  $a Sedlatý, Bohuslav, $d 1920-2005
370    $a Nymburk, Česko $b Městec Králové, Česko $c Československo $c Česko
372    $a hudba $a hra na hudební nástroje $a dirigování $a aranžování hudby
374    $a hudebníci $a dirigenti $a hráči na hudební nástroje
375    $a muž
377    $a cze
400 1  $i Pseudonym: $a Sedlatý, Bogan, $d 1920-2005
670    $a Sedlatý, Bohuslav: Májová noc. In: Zpíváme s kytarou 13 [hudebnina], 1959
670    $a www(Sedlatý, Bohuslav, 1920-2005), cit. 19. 2. 2022 $b autoritní forma, odkaz viz, data, biografické údaje $u https://ipac.svkkl.cz/arl-kl/cs/detail-kl_us_auth-p0015350-Sedlaty-Bohuslav-19202005/
675    $a NKP, cit. 19. 2. 2022
678 0  $a Narozen 15.03.1920 v Nymburce, zemřel 22.03.2005 v Městci Králové. Český hudebník, multiinstrumentalista, hudební skladatel a dirigent, autor hudebních úprav.
</pre>

### Příklad návrhu na opravu autority

<pre>
000    00379nz  a2200145n  4500
001    jo2016000960
003    CZ PrNK
005    20160126150300.0
008    160126|n|aznnnaabn           n a|a
040    $a ABA001 $b cze
100 0  $a Krakonoš $c (fiktivní postava) $7 jo2016000960
368    $c fiktivní postavy
370    $a Česko $f Krkonoše, Česko a Polsko : pohoří
678 0  $a Bájný duch vyskytující se v oblasti Krkonoš
906    $a za20160126 $b batch
</pre>

### Příklad odeslání návrhu nové autority

K odeslání použijeme YAZ klienta (https://www.indexdata.com/resources/software/yaz):
<pre>
yaz-client.exe -a apdu.log

Z> authentication login pwd
Authentication set to User (login), Pass (pwd)

Z> open tcp:127.0.0.1:8888
Connecting...OK.
Sent initrequest.
Connection accepted by v3 target.
ID     : 06/81
Name   : Cosmotron Bohemia s.r.o/GFS/YAZ
Version: 4.2022/5.31.0 68aec05a20d4056c4658faa272253fa7bac751fb
Options: search present delSet triggerResourceCtrl scan sort extendedServices namedResultSets

Z> update insert new &lt;nazev_souboru_se_zaznamem_v_iso_formatu
Got extended services response
Status: done
</pre>


### Příklad odeslání návrhu na opravu autority

<pre>
yaz-client.exe -a apdu.log

Z> authentication login pwd
Authentication set to User (login), Pass (pwd)

Z> open tcp:127.0.0.1:8888
Connecting...OK.
Sent initrequest.
Connection accepted by v3 target.
ID     : 06/81
Name   : Cosmotron Bohemia s.r.o/GFS/YAZ
Version: 4.2022/5.31.0 68aec05a20d4056c4658faa272253fa7bac751fb
Options: search present delSet triggerResourceCtrl scan sort extendedServices namedResultSets

Z> update replace id_zaznamu_v_NK &lt;nazev_souboru_se_zaznamem_v_iso_formatu
Got extended services response
Status: done
</pre>
