Připojení k bandasce

Pro přihlášení se k „bandasce“ je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo, které se k Vám dostane jinou cestou (sms, telefonicky … ). Tento login (a heslo) je jen pro vytvoření tunelu a je společný pro všechny (organizace, knihovníky), kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. Zde uvedeme vzor pro OS Windows a free program plink.exe. 

vzor volání pro vytvoření tunelu je 
plink -N -L 8888:127.0.0.1:8888 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)

![image](https://user-images.githubusercontent.com/73490378/185912948-dc081e46-60b1-478d-baaf-07f632bf8086.png)

takže pak připojení je na lokálním počítači kde byl spuštěn plink.exe se připojujme na 127.0.0.1:8888 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/185913272-c7ad28f4-b6fd-4f01-a83e-765a9ae6dd7c.png)


Pro demonstraci připojení byl použit standardní yaz-client.exe. Z3950, který je použitý pro „bandasku“ sice reaguje na search, scan … ale plně funkční je jen pro extendService (insert a update). Pro ostatní příkazy ale jen na „pevně naprogramované“ data. Takže jen na ověření funkčnosti.


Pro připojení ke správě uživatelů je nutný další tunel který se vytvoří obdobně ze stejným heslem jenom je použitý port 9090. Vzor volání pro vytvoření tunelu je 

plink -N -L 9090:127.0.0.1:9090 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)
takže pak připojení je na lokálním počítači kde byl spuštěn plink se připojujme na 127.0.0.1:9090 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/185913846-5428e8ca-69c3-4891-bc4e-12c4a96cbe02.png)

