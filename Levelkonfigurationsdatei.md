**Ansprechpartner: S-Florian**

Einige Eigenschaften, wie z.B. die Beleuchtung des Levels können nicht im Levelbild dargestellt werden. Von daher ist es nun möglich, eine `.json` Datei zu erstellen, die für solche Einstellungen verantwortlich ist.

Hier die Konfigurationsdatei des Test_level:
```JSON
{
	"name": "Testlevel",
	"beleuchtung": {
		"sonnenlicht": true,
		"sonnenlichtRichtung": {
			"x": -1.0,
			"y": -1.0,
			"z": 0.5
		}
	}
}
```

Das sind alle möglichen Einstellung, die es momentan gibt. Selbstverständlich können noch weitere hinzugefügt werden.

Um eine Konfigurationsdatei zu benutzen, muss man sie im `LevelGenerator` angeben:
![](http://i.imgur.com/5KbXAjp.png)