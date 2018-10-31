Übungsblatt Klassendiagramme Aufgabe 4
(leider lässt sich die Einrückung nicht besser lösen)

<pre><code>
public class Konto { 
  private String bezeichnung;

  public GeldBetrag saldo() {
	return this.saldo;
  }
  public void einzahlen (GeldBetrag eingezahlterBetrag) {
	GeldBetrag =+ eingezahlterBetrag;
  }
}

abstract class Kunde { 
}

public class Privatkunde implements Kunde { 
  private String vorname; private String nachname; 
}

public class Geschaeftskunde implements Kunde { 
  private String firmenname; 
}

public class Adresse { 
  private String strasse; 
  private int hausnummer; 
  private String plz; 
  private String ort; 
}
</code></pre>