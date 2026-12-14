# Podaci za V10

Rečenice iz treebanka **UD Croatian SET** (Universal Dependencies): hrvatske vijesti s portala SETimes.

* `hr_train.txt` — 6914 rečenica za učenje, `hr_test.txt` — 1136 rečenica za testiranje; jedna rečenica po retku, tokeni odvojeni razmakom (isto kao u V5).
* `brown_lm.pt` — težine mreže `BrownLM` iz 5. dijela bilježnice (studenti ih dotreniraju još 2 epohe), naučene 7 epoha na 80 % rečenica korpusa Brown (NLTK), s rječnikom od 10 000 najčešćih riječi; u datoteci su i rječnik (`words`) i broj epoha (`epoch`). Korpus Brown bilježnica preuzima sama (`nltk.download("brown")`).

Izvor SET: https://github.com/UniversalDependencies/UD_Croatian-SET
Licencija SET: CC BY-SA 4.0 (vidi `LICENSE.txt`)
