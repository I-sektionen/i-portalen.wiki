## TL;DR
  * __Master__ är huvudbranchen vilken vid en push byggs av Jenkinsservern till prodoktionssidan __[i-portalen.se](https://www.i-portalen.se)__. Du pushar __ALDRIG__ direkt till master utan för att få in features ska de gå via en _pull requset_ från __Development__.
  
  * __Development__ är den andra viktiga branchen vilken vid en push byggs av Jenkinsservern till Utvecklingssidan __[development.i-portalen.se](https://development.i-portalen.se)__.  Du pushar (nästan) __ALDRIG__ direkt till development utan för att få in features ska de gå via en _pull requset_ från en feature branch.
  * __Feature branch__: När en ändring ska göras eller en ny funktion ska tas fram så ska det skapas en ny branch från development.
 
 I PyCharm gör ni detta genom att klicka nere i höger hörn där det står `Git: *branch name*` välja Development och checka ut. Där efter klickar ni på den blå pilen i snabbmenyn för att hämta de senaste ändringarna sedan klickar ni nere i höger hörn igen och väljer `+ New branch`
 
 Skapa sedan en _pull request_ från er feature branch till development.
 
* __gh-pages__ en special branch som __inte__ ska mergas in med någon annan. Med denna branch sköter vi [användarmanualen](https://i-sektionen.github.io/i-portalen/) den uppdateras direkt någon pushar till denna branch.