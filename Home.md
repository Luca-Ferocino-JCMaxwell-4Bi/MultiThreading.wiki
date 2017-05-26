<h1> Concetti base dei threads e monitor </h1>
<p>Cos’ ’è un Thread  </p><br> <p> Un thread  è una sequenza di istruzioni di un programma in corso di esecuzione.  Praticamente  il  flusso esecutivo di un un processo  viene  scomposto  in più più flussi  concorrenti .</p> <br> <p>I Threads  di  uno stesso processo condividono l'area  dati e   codice .</p> <br> <p> È, pertanto  , necessaria  una sincronizzazione nell'accesso ai dati  globali. il vantaggio e il cambio di contesto tra threads è più veloce che tra i processi </p>
<h1> monitor </h1>
<p>     I MONITORs sono OGGETTI che mettono a disposizione  loro variabili ad altri OGGETTI  all'interno di THREADs.
L'accesso alle variabili condivise dal MONITOR, i vari OGGETTI nei THREADs, dovranno usare solo ESCLUSVAMENTE i METODI messi a disposizione dal monitor. </p> <br>
I metodi del MONITOR che danno accesso alle variabili condivise saranno dette CRITICHE e saranno contraddistinte dalla parola-chiave SYNCHRONIZED.
La parola SYNCRONIZED chiude l'accesso alla variabile condivisa agli altri THREADs che vogliono usare la stessa risorsa MENTRE IN USO da un THREAD.  