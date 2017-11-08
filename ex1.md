# Modellazione di un dispenser di sapone
## Inserimento delle immagini 
Per iniziare bisogna inserire delle immagini guida.

Creo un piano e ne inserisco il materiale con il comando MATERIAL EDITOR. 

Successivamente utilizzo il comando ASSIGN MATERIAL TO SELECTION e SHOW SHADED MATERIAL IN VIEWPORT.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/1.png)

## Modellazione della base
Creo una box, seguendo l'immagine per decidere le misure.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/4.png)

Arrotondo i bordi della box selezionandoli e cliccando CHAMFER.

Seleziono poi il bordo inferiore e clicco EXTRUDE per creare un bordo interno.
 
Successivamente creo una rientranza selezionando il bordo appena creato e passando alla selezione delle sue facce interne. Lo alzo con il comando BEVEL (mantenendo la seconda misura nelle opzioni pari a zero).

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/7.png)

## Modellazione del corpo dell'oggetto
Copio la superficie superiore dell'oggetto precedente (SHIFT+MOVE) e utilizzo SCALE per aumentarne l'ampiezza.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/10.png)
Poi uso EXTRUDE per aumenterne l'altezza creando così un solido.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/13.png)

Ne chiudo la parte inferiore selezionando i bordi e unendoli tra loro usando il comando BRIDGE. 

![]( https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/chiusura%20base%20%20(1).png)
![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/chiusura%20base.png)

Per seguire la forma della foto seleziono le facce superiori del solido appena creato e utilizzo SCALE. In questo modo le dimensioni aumentano salendo.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/16.png)
![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/17.png)

## Modellazione parte metallica
Per la parte metallica inizio selezionando le facce superiori del mio oggetto e copiarle, creando così un piano nuovo.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/19.png) 
![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/20.png)
![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/21.png)

Poi utilizzo sul piano EXTRUDE per dare un'altezza. 

Chiudo poi la base del pezzo selezionando i vari bordi e facendo BRIDGE.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/26.png)
![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/27.png)

Allineo poi il corpo già creato con la parte nuove, utilizzando ALLIGN (ALT+A) con maximum.
 
Copio l'oggeto appena creato e lo scalo per diminuirne le dimensioni (SCALE) e lo allineo con quello precedente.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/24.png)

Creo un cilindro e lo posiziono sopra all'oggetto con ALLIGN (ALT+A), dopo averne scelto il pivot (HIERARCHY_EFFECT PIVOT ONLY).

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/29.png)

## Modellazione della parte curva metallica
Creo una box utilizzando le foto per ottenere una misura simile.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/32.png)

Ne inseriscono diversi loop (SWIFT LOOP o SHIFT+R) per modificarne la geometria. Lo seleziono e seleziono EDIT POLY.

Seleziono i vari loop nelle opzioni degli EDGE e con MOVE ricreo la curvatura della foto.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/41.png)

Creo un piccolo cilindro di cui ne modifico la forma allo stesso modo della box precedente e gli do la stessa curvatura (questi infatti saranno poi incastrati tra loro).

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/42.png)

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/40.png)

Dopo aver unito il piccolo cilindro e la box incurvata, ne seleziono i bordi della parte inferiore e utilizzo il comando EXTRUDE e successivamente BEVEL sulle facce interne create con extrude per poter creare una rientranza. 

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/50.png)

In questo modo ottengo una forma scavata al suo interno e con un bordo, nella quale è inserito il piccolo cilindro che diventa così visibile. 

## Fine della modellazione
Per migliorare l'oggetto modellato è possibile creare una rientranza per il primo cilindro metallico creato. 
Creo un cerchio (presente nelle SPLINES) e lo posiziono sopra la base metallica su cui poggi il cilindro, nella posizione desiderata.
Cambio categoria passando da STANDARD PRIMITIVES a COMPOUND OBJECTS. Seleziono la base metallica e clicco su SHAPE MERGE, PICK SHAPE e infine seleziono il cerchio. Ora, dopo aver cancellato la spline del cerchio, ho il cerchio disegnato sulla base e posso estrudelo creando una rientranza.

Allineo tutte le parti e le unisco con il comando ATTACH presente in edit poly.

![](https://github.com/GiorgiaValenti/labmod17_ex1/blob/master/img/tutorial/51.png)




