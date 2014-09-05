Widgete bi ob portanju morda tudi nekoliko poenostavili. Tule je seznam pripomb. Večina je površinskih in ne zadevajo funkcionalnosti, tako da se lahko o njih odločimo tudi po portanju, ne da bi zaradi tega metali delo stran.

## Data

### Že v 3.0 in OK

* File: OK
* Save: OK (morda bi ga bilo celo smiselno portati nazaj na 2.7)
* Info: OK
* Data Table: najbrž OK
* Select Attributes: najbrž OK


### Paint Data

Portan in najbrž OK, vendar trenutno ne deluje (najbrž nekaj s Settingi - javil Anžetu)


### Select Data

Potrebno polepšati. Problem je v tem, da sem ukinil škatle (ker ne izgledajo dobro), vendar potem Qt zamenja še "native" puščice z nekimi gršimi.

### Data Sample

Manjka še nekaj funkcij, ki jih še ni v Orange 3

### Merge Data

Ga potrebujejo predvsem biologi. Lahko ga damo na spisek kasneje in portamo takrat, ko portamo tudi bio zadeve.

### Multi-key Merge Data

Ni na prioriteti, lahko portamo kasneje.

### Rank

Box scoring: potrebno se bo odločiti ali
a) pustimo, kot je
b) vedno računa vse
c) računa vse, vendar v ločenem threadu in izpisuje mere, ko so na voljo

Poleg tega je potrebno razmisliti, ali pri kateri izmed metod ohranimo možnost nastavljanja parametrov. Pri ReliefF najbrž ne.

Sort by se ukine; stolpce sortiramo tako, da kliknemo v headerju.

Discretization: ukinemo, default je 4 (nekje se izpiše, da so zvezni atributi diskretizirani). Kdor hoče drugače, naj diskretizira s posebnim widgetom.

No. of decimals: ukinemo. Defualt je 3, če je več kot polovica manjša od 0.001, pa 5.

Score bars: se ukine in je vedno vključen

Select attributes: mogoče pustimo, samo button clear se zamenja z radio buttonom None. None, All in Manual so v isti vrstici, Best ranked je pod njimi.


### Purge Domain

To je delal Martin, vendar ne vem, ali je končan - potrebno ga je stestirati


### Concatenate

Relativno nedolžen widget, čeprav ni ravno zvezda.

* Data source IDs -> Source identification
* Name -> Feature name
* clusterId -> data source

Olepšati je potrebno layout.

Tole je bolj oblikovanje kot programiranje; lahko se sprogramira, pa potem izpilimo izgled.


### Discretize

Precej zapleten widget, vendar ni nesmiseln.

Ukinemo možnost shranjevanje konfiguracij, to je Custom 1, Custom 2, Custom 3 na levi strani; poleg tega bi preimenoval Custom 1 na desni v Manual, Custom 2 in Custom 3 pa ukinil.


### Preprocess

Tole bi bilo dobro prenesti in ga oživeti (v smislu kasnejšega dodajanja drugih filtrov). Je potreben widget, brez njega je prečno preverjanje s predprocesiranjem en sam overfitting.

### Continuize

Tole je bolj ali manj wrapper okrog DomainContinuizerja. Pustil bi ga, kot je. Po potrebi se še kaj dopolni DomainContinuizer.  --> naročil Martinu, vendar je opustil.


### Impute

Ta ni preprost, vendar mislim, da je OK in ga portamo takega, kot je.


### Outliers

Tole je lušten in uporaben widget, a dela samo za unsupervised. Bi bilo potrebno najprej ustrezno in dodatno podpreti v kodi, potem šele v widgetu, in razširiti za supervised case. Skratka, odložimo za kasneje.


### Feature Constructor

Ta je malo advanced, vendar je najbrž dobro imeti tudi takšen widget.

* "(all attributes)" bi bilo potrebno preimenovati v "insert variable"; atributi bi morali imeti ikonico s tipom
* "(all functions)" bi bilo potrebno preimenovati v "Insert function" in skrajšati seznam (trenutno potegne noter ves modul math in še bogvekaj, kar je malo preveč ;).

Vidim, da je Aleš že začel nekaj delati - če ima drugačno idejo od prejšnjega widgeta, tudi OK.


### Edit Domain

Na tem je pridno delal Aleš in najbrž bi ga portali takega, kot je.


### Python Script

Nisem čisto prepričan. Morda sodi v kakšen tab "Development". ;)

Predlagam, da portamo (Blaž). Precej uporabno za advanced userje. 


### Image Viewer

Portamo, nujno, gre za zelo uporaben widget.

## Classification

### Naive Bayes

Ukine se ločena izbira načina ocenjevanja verjetnosti. Opcije so relativna frekvenca, laplace ter m-ocena (pri čemer se za apriorno uporabi Laplace).

Ostalo ostane

Pa scikit-learn ima klasifikator, ki to podpira?


### Logistic regression

Ukinemo trenutni način izbire atributov in imamo namesto tega izbiro regularizacije.

V Imputation se ukine možnost "Classification trees".

Je potrebno dodati še kakšne opcije?

Vključiti softmax regression (Jure?).


### Nomogram

Ukine se "Vertical spacing" in "Height"


### Save Classifier

OK, samo malo razširiti (vsaj takrat, ko je prazen, je hecno ozek)


### Majority

OK


### kNN

Dela Martin S.; 

Ukine se:
* weighting by ranks
* Hammingova razdalja
* opcija za normalizacija zveznih atributov: normalizirati se morajo vedno
* "ignore unknown values"; scikit ne podpira nič takšnega; kaj dela, ne vem -- widget se prilagodi temu

Dobro bi bilo imeti Mahalanobisovo razdaljo (podpira scikit).


### Classification tree

Jure mora povedati, ali je so scikitova drevesa za nas OK. Kakor vidim, je drevo "skrito" (struktura ni dokumentirana). Najprej je potrebno napisati klasifikator, potem bomo gledali, kaj bo v widgetu


### Classification tree viewer

Tisti checkboxi niso kul, po drugi strani pa ne bi vedno kazal vsega, ker je preveč. Mogoče vseeno ostane, kot je.

### Classification tree graph

Precej šare, vendar je že veliko enostavnejši, kot je bil. Mogoče ostane, kot je.


### Interactive Tree Builder

Ostane, kot je.


### SVM

Polepšati box "SVM Type" in "Kernel"
Najbrž ukiniti "Options"


### CN2

Pravil Scikit nima. Lepo bi jih bilo imeti, za pedagoške potrebe, vendar jih bo potrebno programirati in to je resno delo, zato predlagam, da z njimi počakamo.


### CN2 rules viewer

Tisti checkboxi niso kul, po drugi strani pa ne bi vedno kazal vsega, ker je preveč. Mogoče ostane, kot je.


### Random forest

Najprej klasifikator. To bi bilo dobro čimprej imeti. Zadolžimo Jureta, ko pripravi temo.


### Ensemble

Tega nisem nikoli uporabil in nimam predstave, ali je OK.


### Neural network

O tem se je potrebno pogovoriti z Juretom.


## Evaluate

### Test Learners

Widget se preimenuje v ???Test algorithms???
Ukine se:
* MCC
* list view z merami: vedno se izračunajo in pokažejo vse
* Relative training set size se zamenja s spinom, da bo izgled manj razsut
* Ukine se Apply in Apply on any change; namesto tega dodamo "Enter button" na spinboxe


### Predictions

Options: radio buttoni "Show predictions", "Show probabilities". Pod drugim je list view. Če sta razreda samo dva, je izbor ekskluziven. Kadar je izbran samo en razred, kaže stolpec samo številko (verjetnost) v procentih, brez decimalk (opcija za nastavljanje števila decimalk se ukine). Če jih je izbranih več, se izpisuje podobno kot zdaj, a lepše (ne z -> temveč z dvopičji in v obratnem vrstnem redu kot zdaj).

Opcija, ali naj kaže atribute ali ne, se bodisi ukine (in vedno kaže atribute) bodisi zamenja s checkboxom in morda da v Options.

Opcija Replace/Add predicted class se ukine; napovedi se vedno dodajo kot meta atributi.


### Confusion matrix

OK.


### ROC Analysis

Vse gre v en tab. 
Analysis: ukine se Test sets (vedno so vsi). Vse ostalo gre v en box. Sliderji se zamenjajo s spini.
Settings: ostane samo poprečenje, morda kot Combo box; za ostalo se najdejo smiselni defaulti

A nisem vsega tega že enkrat naredil?!


### Lift Curve

Isto kot ROC


### Calibration plot

Isto kot ROC + nastaviti privzeto velikost


## Visualize

Tule bo najbrž potrebno začeti precej od začetka, tudi zato, da odstranimo vso kodo, ki je v Orangeu samo zaradi Gregorjevega doktorata in kodo, ki je tam zato, ker je ExampleTable ni bil implementiran z numpyjem. Anže je sicer že sportal toliko, da mu delajo paralelne koordinate. 

### Distributions

Blaž, ukinemo General graph settings? Kdor hoče dodati kakšne napise, bo to tako ali tako naredil v kakšnem drugem programu?

Podobno: v Show probabilities ukinem "Axis title"?

### Scatter plot

Od General Graph Settings ohranimo samo Show probabilities?

### Linear projection, Radviz, Polyviz, Survey plot, Sieve multigram

Ukinemo vse puščice in Show all; namesto tega imamo premikanje atributov med listboxi. Druga možnost je, da imamo samo en listbox in izbiramo atribute, ki naj se prikažejo. V obeh primerih je potrebno uvesti iskalnik atributov (v prvem primerju je nad Hidden attributes; nad Shown ni potreben, saj je tam manj atributov).

Ukine se Use antialiasing; ta naj bo vedno vključen.

### Parallel coordinates

To dela Anže.

### Correspondence analysis, Multi Correspondence Analysis, Mosaic Display

Lepo bi bilo, če bi se dalo skompresirati opcije tako, da bi prišli na eno stran. Vendar je to samo stvar GUIja, ne funkcionalnosti, tako da lahko to delam(o) tudi potem, ko so že sportani.