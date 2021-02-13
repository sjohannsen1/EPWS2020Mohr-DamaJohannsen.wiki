# GeoJSON

GeoJSON basiert auf dem JSON Format und somit ebenfalls auf JavaScript ist aber auf den Austausch von Geodaten spezialisiert. <br>
Mithilfe von verschiedenen JSON-Objekten können Daten mit den Entitäten Geografische Merkmale, Eigenschaften geografischer Merkmale sowie Räumliche<br> Ausdehnung geografischer Merkmale dargestellt werden. <br> 
<br>
Unterstütze Geometrien:.<br>
* Punkte - z.B. Adressen<br>
* Linien - z.B. eine Route
* Polygone - z.B Länder oder Stadtgrenzen
<br>


## Beispiel GeoJSON Datei
<br>

        { "type": "FeatureCollection",
      "features": [
        { "type": "Feature",
          "geometry": {"type": "Point", "coordinates": [102.0, 0.5]},
          "properties": {"prop0": "value0"}
        },
        { "type": "Feature",
          "geometry": {
            "type": "LineString",
            "coordinates": [
              [102.0, 0.0], [103.0, 1.0], [104.0, 0.0], [105.0, 1.0]
            ]
          },
          "properties": {
            "prop0": "value0",
            "prop1": 0.0
          }
        },
        { "type": "Feature",
          "geometry": {
            "type": "Polygon",
            "coordinates": [
              [ [100.0, 0.0], [101.0, 0.0], [101.0, 1.0],
                [100.0, 1.0], [100.0, 0.0] ]
            ]
          },
          "properties": {
            "prop0": "value0",
            "prop1": {"this": "that"}
          }
        }
      ]
    }
<br>
[Quelle](https://de.wikipedia.org/wiki/GeoJSON)<br>
<a href="https://de.wikipedia.org/wiki/GeoJSON">Quelle</a>


