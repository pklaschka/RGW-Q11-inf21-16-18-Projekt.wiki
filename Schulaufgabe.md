# Schulaufgabe am 22. Mai 2017

## Stoff
- Die Datenstruktur *Graph*:
  - Klassendiagramme
  - Objektdiagramme
  - Adjazenzmatrix
  - Programmierung der verschiedenen Methoden
  - Graphendurchlauf (Tiefensuche u.Ä.)
- Softwareentwicklung *(Buch S.130 ff.)*
  - Vorgehensmodelle
- Entwurfsmuster
  - Singleton-Pattern *(Buch S. 147)*

## Erläuterungen
### Singleton
#### Ziel
Das Ziel ist es, dass nur eine Instanz der Klasse Bank exitiert, die von überall aus aufgerufen werden kann.

#### Die Klasse ```BANK```
```java
class BANK {
    private static BANK dieEinzigeBank = new BANK("Die einzige Bank");
    private String bankname;

    private BANK(String banknameNeu) {
        bankname = banknameNeu;
    }

    public String BanknameGeben() {
        return bankname;
    }

    public static BANK get() {
        return BANK.dieEinzigeBank;
    }
}
```
#### Die Klasse ```TEST```
```java
class TEST {
    static void test() {
        BANK ersteBank = BANK.get();
        BANK zweiteBank = BANK.get();
        System.out.println(ersteBank == zweiteBank); // Gibt true aus, da ersteBank == zweiteBank
    }
}
```