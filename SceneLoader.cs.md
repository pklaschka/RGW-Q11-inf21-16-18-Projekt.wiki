**Ansprechpartner: pklaschka**

Ich habe ein kleines Script verfasst, mit dem man vergleichsweise einfach bestimmte Szenen (/Level) mit kleinem Ladebildschirm inkl. Fortschrittsleiste laden kann.

## Nutzung
Das Script kann auf jedes Objekt angewandt werden, am sinnvollsten ist dies aber z.B. im Menü auf einen Button.

### Parameter
Das Skript besitzt drei "Parameter", welche individuell eingestellt werden müssen. dies sind ein Hintergrundbild für den Ladebildschirm, den Ladebalken (ein "Slider") sowie einen String, der den Namen der zu ladenden Szene enthält.

### Funktionsweise
Das Hintergrundbild sollte am Anfang deaktiviert sein -> unsichtbar, um dann, wenn die entsprechende Methode im Script aufgerufen wird, zusammen mit dem Slider sichtbar zu werden. Daraufhin wird die Szene geladen, und, sobald bereit, gestartet.