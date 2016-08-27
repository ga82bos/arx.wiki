## 1. Einzigartige Werte innerhalb einer equalityClass berechnen
Ich zähle für jede equalityClass die Tupel, bei denen die Elemente verschieden voneinander sind, also  
`Tupel := (x,y), wobei x != y; x,y aus eqClass`  
z.B. `[2,3] = aa bb cc` ergibt:

Erstes _a_:

    (a,a),  
    (a,b),(a,b),  
    (a,c),(a,c)   
Ergibt `1 * (2 + 2) = 4` einzigartige Tupel.  
Das Ganze 2 mal, da wir 2 _a's_ `aa` haben, also `2 * (2 + 2) = 8`

Für die _b's_ müssen wir jetzt nur noch mit den _c's_ vergleichen.
Also: `2 * (2) = 4`
Für die _c's_: `2 * 0 = 0`

Ergebnis: `12 einzigartige Tupel` gesamt.

**Allgemein:**  
![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/uniqueTuplesOfOneClass.png)
  
## 2. Einzigartige Werte innerhalb einer equalityClass mit Berücksichtigung der restlichen Werte:
Ich schneide vom eqClassesArray jeweils die ersten 2 Einträge ab (also z.B. `[2,1,3,2,5,4] head: [2,1]; tail: [3,2,5,4]` und lasse darauf den obigen Algorithmus laufen, mit einer Änderung: Wir müssen die anderen Werte mit einbeziehen.  
Und zwar so oft, wie groß die `equalityClass` ist, also `size * recordsLeft`

    recordsLeft := eqClass_1.size * eqClass_1.count + ... + eqClass_n.size * eqClass_n.count

Obiger Algo angepasst:
![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/uniqueTuplesOfOneClassPlusRecordsLeft.png)

Da wir keine Berechnung auf equalityClasses mit classCount = 1 berechnen (da ein Faktor, count,  sonst 0 werden würde) müssen wir noch ein size*recordsLeft hinzuaddieren. Also: 
 ![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/uniqueTuplesOfOneClassPlusRecordsLeftComplete.png)

## 3. Über alle einzigartigen Tupel aller equalityClasses aufaddieren:
Wir gehen das `equalityClasses` Array durch, berechnen für jede einzelne equalityClass mit obiger Formel die einzigartigen Tupel und addieren über alle auf.  
![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/loop.png)

## 4. Anzahl Vergleiche gesamt:
![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/sum_func.png)

Bei `n` Werten haben wir `n-1` Vergleiche, ergo

![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/anzahlVergleiche.png) 

## 5. Ergebnis: `alpha-separation`:  

![](https://raw.githubusercontent.com/ga82bos/arx/ae20d9e61206fa5d6dfed509c488d04802f39da6/alphaseparation.png)
![](https://raw.githubusercontent.com/ga82bos/arx/e2719ac10e0f046a66c249885d3e0fc691aa342d/separationfunc_formula.png)

## Iterativer Ansatz:
![](https://raw.githubusercontent.com/ga82bos/arx/7bad7cc1ae5943d9849bcc2b11ac6308137fce00/iterativerAnsatz.png)

## Ganze Funktion:
![](https://raw.githubusercontent.com/ga82bos/arx/7bad7cc1ae5943d9849bcc2b11ac6308137fce00/separationfunc.png)