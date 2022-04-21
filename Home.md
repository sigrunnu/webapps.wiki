Welcome to the webapps wiki!

For å kjøre mot database, så bruker vi dette (alt står i application.properties-filen):

* brukernavn: 22_appweb29
* passord: WXBkreav

Databasen heter: 22_appweb29a

For å kjøre et database-kall, kjør dette i terminalen:

`echo 'SELECT * FROM user;' | mysql -h mysql -u 22_appweb29 -p -D 22_appweb29a`


Brukere som alt er i databasen (det er bare til å lage flere): 

username : password

emilie@emilie.no : emilie

venn@venn.no : venn
