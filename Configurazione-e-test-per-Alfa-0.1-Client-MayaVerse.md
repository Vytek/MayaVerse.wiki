### Configurazione e test per Alfa 0.1 Client MayaVerse ###

1. Download del file Setup da: https://mayaverse.itch.io/mayaverselowpolyalfa?secret=PmozY9w1UdP99gesOnoAXHsa2oM
2. Scompattare il file in un'apposita cartella (e.g. MayaVerse)
3. Modificare o copiare il corretto file di test MayaVerseLowPoly.ini nella cartella: *Default Windows desktop 64-bit_Data*
4. Modificare i campi (Login e AvatarName devono essere uguali) del file configurazione come nell'immagine di seguito.
5. Lanciare il file "Default Windows desktop 64-bit.exe" (il software gira solo per Windows x64).
6. Attendere l'avvio dell'applicazione ed il collegamento al Server MayaVerse
7. Munirsi di una cuffia con microfono per la comunicazione in viva voce.

![Schermata 2017-10-03 alle 12.08.09.png](https://bitbucket.org/repo/647946A/images/2441211270-Schermata%202017-10-03%20alle%2012.08.09.png)

Per muoversi nell'ambientazione usare la classica combinazione da tastiera:

W - Avanti

S - Indietro

D - Destra

A - Sinistra

Con il Mouse è possibile ruotare a destra e sinistra.

Premendo il Tasto ALT (SINISTRO) è possibile attivare la modalità di simulazione movimento mani. La mano destra si muove con il mouse. Premere SHIFT (SINISTRO) per variare l'altezza della sfera che rappresenta la mano. Ri-premendo ALT (SINISTRO) si riattiva l'opzione di movimento/rotazione tramite tasti. Per afferrare gli oggetti muovere la sfera con il mouse e farla "entrare" nell'oggetto da afferrare. Questo cambierà colore e premendo il tasto sinistro del mouse sarà possibile spostare l'oggetto.

![Schermata 2017-10-03 alle 12.30.27.png](https://bitbucket.org/repo/647946A/images/1806268683-Schermata%202017-10-03%20alle%2012.30.27.png)

![Schermata 2017-10-03 alle 12.30.39.png](https://bitbucket.org/repo/647946A/images/1720880459-Schermata%202017-10-03%20alle%2012.30.39.png)

Premendo ALT (SINISTRO) e poi tenendo premuto il pulsante Q si abilita il "teleporting".

Per capire il funzionamento e le possibilità del VRSimulatorCameraRig:

https://www.youtube.com/watch?v=bxxGaJg75g4

**TEST DA EFFETTUARE**

* L'ambientazione ha un ciclo Notte/Giorno per ora non sincronizzato tra Client di circa 8 Minuti.
* Vicino agli archi è presente in-game un specchio per verificare che appaia sul proprio Avatar minimale (Un cubo per la testa con sopra la scritta del nome avatar e due piccole sfere per le mani) la scritta del proprio AvatarName ed un codice alfanumerico di identificazione univoca.
* Provare ad afferrare il cubo bianco al centro della scena e verificare che sia possibile il "grab" in VR oppure simulato in 3D e che in contemporanea gli altri utenti vedano muoversi l'oggetto correttamente.
* Sia la cascata che il falò hanno i relativi suoni in HRTF/Ambiosonic: verificare che spostandosi il suono cambia rimanendo stereo, che allontanandosi diminuisce e che i muri diminuiscano il suono diretto.
* L'audio Mumble posizionale è WIP verificare che tutto funzioni correttamente.