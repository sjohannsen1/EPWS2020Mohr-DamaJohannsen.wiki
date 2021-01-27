# JSON

JSON steht für "Javascript Object Notation" und ist ein Datenformat indem Daten strukturiert beschrieben werden können. <br>
Dabei ist das JSON Format nicht auf JavaScript beschränkt, verwendet aber eine abgeleitete Syntax. Das JSON Format findet hauptsächlich in der <br> Webentwicklung Verwendung, da jede JSON Datei auch gültiger JavaScript Code darstellt.<br>
<br>
## Wofür wird JSON verwendet? 
Das JSON Datei Format wird überall dort eingesetzt, wo Daten in einer strukturierten Form gespeichert werden sollen und anschließend <br>
weiter verarbeitet werden. Ein großer Vorteil dabei ist, das JSON Dateien Strings sind und diese somit nur wenig Speicherplatz benötigen.   <br>
<br>
Mögliche Anwendungsgebiete wären damit REST-APIs, Konfigurations Dateien oder zum speichern von Objekten.<br>
<br>
## Datentypen von JSON
* Zahlen (0, 1, 2, 4.5, -10 )
* Strings ("Hallo Welt")
* Booleans (true, false)
* Arrays [0,1,2]
* null (leerer Wert)
<br>

## Beispiel JSON Datei
<br>

    [  //Bildet ein Array aus Objekten
       {  //Bildet ein Objekt

         "Name": "Mike Miller",    //"Name" = Schlüssel / Variablen Name "Max Mustermann" = String, Wert der Variable 
         "Age": 30,
         "IsMarried": true,
         "Hobbies": ["Painting", "Hiking"]
    
       },
       {

         "Name": "Alice Brown",
         "Age": 20
         "IsMarried": false,
         "Hobbies": null
       }

    ]
<br>


