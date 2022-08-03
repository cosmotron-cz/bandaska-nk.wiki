Přístup na standardní sestavy

Pro přístup k standardním sestavám je nutné vytvořit „ssh“ tunel. Pro tento tunel je login „bandaska“ a heslo které, se k Vám dostane jinou cestou ( sms, telefonicky, … ). Tento login a heslo jsou jen pro vytvoření tunelu a je společný pro všechny (organizace, knihovníky), kdo jej budou používat. Technicky je možné tunel vytvořit různými programy nebo technikami. Zde uvedeme vzor pro OS Windows a free program plink.exe. 

vzor volání pro vytvoření tunelu je 
plink -N -L 127.0.0.240:8080:127.0.0.1:8080 -P 22 [bandaska@bandaska.nkp.cz](mailto:bandaska@bandaska.nkp.cz)
takže pak připojení je na lokálním počítači, kde byl spuštěn plink se připojujme na 127.0.0.240:8080 viz obrázek

![image](https://user-images.githubusercontent.com/73490378/182597101-25536aab-bae4-4ab0-93ca-0ade13f066ba.png)

(tzn. Po spuštění příkazu plink.exe se zadává heslo pro uživatele (login) bandaska. Po správném zadaní je vytvořen tunel z lokálního počítače na bandasku) 
Následně otevřeme prohlížeč z tímto URL 
http://127.0.0.240:8080/

A zobrazí se nám standardní sestavy

![image](https://user-images.githubusercontent.com/73490378/182597287-c610e0d3-92ef-4d2f-9a12-e37eda48beb7.png)
