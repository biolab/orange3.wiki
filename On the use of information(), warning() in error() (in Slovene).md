V OWBaseWidget so definirane funkcije information(), warning() in error(), ki so namenjene prikazu dodatnih informacij (opozoril) o trenutnem delovanju widgeta. 

Klic teh funkcij ima lahko dva ucinka. Glede na nastavitve v Canvasu (Options/Canvas Options/Output Handling) se lahko ob njihovem klicu prikaze v Canvasu ikona nad widgetom, lahko pa se opozorilo izpise tudi v statusbaru widgeta.

Najenostavnejsi primer klica funkcije error bi bil recimo naslednji:

 if not data.domain.classVar: 
     self.warning("The dataset has no class")
 else:
     self.warning()

Pomembno je, da ne pozabimo na klic

 self.warning()

saj sicer nihce ne bo skril opozorila tudi ko bodo podatki vsebovali razred.

Tak klic funkcije bi bil primeren samo v primeru, ko bi bil to edino opozorilo, ki ga widget nastavlja. V primeru, da ima widget vec vrst opozoril je potrebno pri klicu nastaviti tudi id. Primer:

 if not data.domain.classVar: 
     self.warning(0, "The dataset has no class")
 else:
     self.warning(0)
 
 if len(data.domain.attributes) > 100:
     self.warning(1, "The dataset has a large number of attributes.")
 else:
     self.warning(1)


=== Uporaba ===
Kdaj uporabiti information(), kdaj warning() in kdaj error()?
Predlog:

* information()
** Mozaicni diagram: Continuous attributes were discretized using entropy discretization.
** Mozaicni diagram: Examples with missing classes were removed.
** Mozaicni diagram: Unused attribute values were removed.

* warning()
** Naivni Bayes: Parameter m should be positive.
** Naivni Bayes: Window proportion for LOESS should be between 0.0 and 1.0.
** Impute: The imputed values for some attributes (%s, ...) are not specified. Averages and/or majority values are used instead.
** Mosaicni diagram: There are no examples with valid values for currently visualized attributes. Unable to visualize.

* error()
** Vsi klasifikatorji: The received data does not contain a class variable.
