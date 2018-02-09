# MODELLAZIONE DI UN MESTOLO 

## La modellazione di questa tipologia di mestolo, caratterizzata da una forma molto caria, avverrà prima in bidimensionale in modo da 
## rispattare le proporzioni e l'esatta misurazione dello stesso, e poi in tridimensionale permettendo all'utente di modificarne e 
## correggerne i volumi.


# LAVORAZIONE DELL'IMMAGINE IN BIDIMENSIONALE - TOP

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_1.PNG)

### -Pongo le unità di misura in cm ed inserisco l'immagine dell'oggetto e la posiziono al centro del mio spazio 
### [x=0cm  y=0cm  z=0cm] Nel caso in cui l'oggetto rappresentato non sia contrato e/o parallelo agli assi dello spazio
###  lo sistemo mediante il comando "move" o "ruota"

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_2.PNG)

### -Creo un piano al di sopra della foto dell'oggetto in corrispondenza del centro del mio elaborato.
### Visualizzazione [+] [TOP] [STANDARD] [EDGE FACE]
###                 [+] [PERSPECTIVE] [STANDARD] [EDGE FACE]

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_3.PNG)

### Mediante il comando "edit Poly" opero sui lati del piano poggiato sull'immagine.
### Continuo utilizzando i comandi "moove", "scale" e "chamfer" in modo da costruire l'oggetto in 2 dimensioni.

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_4.PNG)

### Selezionando uno dei lati posti parallelamente all'asse y mi sposto sulla barra "selection" e clicco su "ring"
### questo comando selezionerà tutti i lati paralleli a quello selezionato in origine; Una volta fatto questo vado a cliccare su "connect"
### posto nella sezione "edit selection", questo andrà a creare dei loop orizzontali che mi permetteranno la lavorazione della mia figura.
### Il prossimo passo è intercambiare le sezioni "edge", "vertex" e "polygon" ed i comandi "move", "scale" e "canc" per creare la mia superficie esatta.

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_5.PNG)

# LAVORAZIONE DELL'IMMAGINE IN BIDIMENSIONALE - LATERAL VIEW 

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_6.PNG)

### Dopo ver inserito l'immagine dell'oggetto visto lateralmente lo sistemiamo in modo da poter riprodurne esattamente la fisionomia
### Per ricrearne la curvatura totale usiamo la selezione "vertex" in "edit poly" e andiamo a spostare i punti creando ad esempio la concavità
### della parte di testa o l'onda della parte dell'impugnatura. 

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_7.PNG)

# LAVORAZIONE DELL'IMMAGINE TRIDIMENSIONALE - PERSPECTIVE VIEW

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_8.PNG)

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_8.1.PNG)

### Selezionando il corpo e cliccando il comando "shell" nella barra di scorrimento laterale vado a creare la terza dimensione dell'oggetto
### scegliendo la profondità che secondo noi ripropone lo spessore minimo dell'oggetto.
### -Cliccando su "Edit Poly" si seleziona un lato verticale del nostro oggetto e si ripete il procedimento di "ring" e "connect"
### gia visto nel passaggio preceente che mi porterà, cliccando "connect edges" a creare uno o piu loop circonferenziali.

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_9.PNG)

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_10.PNG)

### Per rifinire la figura utilizzo i comandi "move" e "scale" andando a modificare il mio corpo e portando la modellazione a rispecchiare 
### la foto inserita in origine.
### Controllando poi con "turbo Smooth" che il risultato sia ottimale potete passare ai dettagli che porteranno al termine la vostra modellazione. 

![](https://github.com/alessandrociprian/labmod17_ex1/blob/master/img/tutorial/868624_11.PNG)

### Una volta ottenuta la forma e sottoposta alla docenza è nata la necessità di modificare la disposizione e il numero di loop del'oggetto.
### -Ho eliminato i loop verticali che non avevano nessuna funzione formale eliminando anche i dot rimanenti.
### -Ho unito i punti lasciti vuoti in direzione orizzontale in modo da avere facce quadrate. 
### -Nella parte della testa del cucchiaio ho taglito i loop centrali attraverso il comando cut, ho eliminato i loop in eccesso e ho unito i nuovi punti che chiudevano i loop mantenendoli solo nella parte iniziale (di testa) dell'elaborato.
