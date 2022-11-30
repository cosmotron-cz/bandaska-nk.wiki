Pro přihlášení se k „bandasce“ je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo, které se k Vám dostane jinou cestou (sms, telefonicky… ). Tento login (a heslo) je jen pro vytvoření tunelu a je společný pro všechny (organizace, knihovníky), kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. 

**Pro OS Windows lze použít volně dostupný program plink.exe. Příklad volání pro vytvoření tunelu:**

`plink -N -L 8888:127.0.0.1:8888 bandaska@bandaska.nkp.cz`

![obrazek](https://user-images.githubusercontent.com/99790649/204805200-457121e1-a987-47fa-adec-fa854b37eedd.png)

**Příklad volání pro OS Linux:**

`ssh -N -L 8888:127.0.0.1:8888 bandaska@bandaska.nkp.cz`


Na lokálním počítači se pak z39.50 klient připojuje na 127.0.0.1:8888: 

![image](https://user-images.githubusercontent.com/73490378/185913272-c7ad28f4-b6fd-4f01-a83e-765a9ae6dd7c.png)

Pro demonstraci připojení byl použit standardní yaz-client.exe. Z3950, který je použitý pro bandasku, sice reaguje na search, scan atd. Plně funkční je ale jen pro insert a update (extendService). Pro ostatní příkazy jen na „pevně naprogramovaná“ data, tzn. pouze na ověření funkčnosti.

