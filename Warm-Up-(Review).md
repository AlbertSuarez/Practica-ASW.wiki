#REVIEW
Considerem haver aconseguit tots els criteris de la història d'usuari descrita.

En primer cas s'ha implementat tota la base de dades requerida per la funcionalitat en concret. Se'ns plantejava dues opcions a l'hora de construir les classes necessaries. La primera d'elles consistia en crear una classe User i tres més Submissions, Comments and Replies. En canvi, la segona opció plantejada és el mateix per agrupant les tres classes associades al User en una sola amb el nom de Contribution.

Finalment vam decidir per la primera opció per tal de simplificar més les _foreign keys_ i evitar la gestió de _null values_.

Em pres la decisió conjuntament de no utilitzar una base de dades _NoSQL_ per mantenir la normalització de les dades en forma _BCNF_ (Boyce-Codd Normal Form). Per tant, hem decidit utilitzar _PostgreSQL_.

Respecte la funcionalitat descrita, anem a analitzar els respectius criteris d'acceptació:
- Es pot llistar totes les _submissions_ del sistema.
- Es pot veure els comentaris d'una _submission_ en concret.
- Es pot comentar una _submission_ determinada.
- Es pot fer un _reply_ d'un comentari.

En tots els casos, tal i com es deia en Atenea, la interficie mostrada en la pàgina web és similar a la de [Hacker News](https://news.ycombinator.com/). Considerem que hem lograt validar tots els criteris d'acceptació tal i com ens ho describiem. Es pot mostrar dins la pàgina de [Heroku](http://enigmatic-dusk-22745.herokuapp.com/).

A l'hora de repartir la feina, ens vam repartir les [tasques](https://github.com/AlbertSuarez/Practica-ASW/wiki/Sessi%C3%B3-2:-Warm-Up-%28Tasks%29) a fer durant aquesta Warm-up.

Per tant, per acabar, considerem satisfactoria la implementació d'aquesta historia d'usuari. I llavors, donem per tancada la versió 0.1 de la WepApp Hacker News.