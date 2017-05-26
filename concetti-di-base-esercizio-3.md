<h1> concetti principali <h1>
<p> in generale i metodi elencati qua sotto hanno lo scopo comune di gestire i threads </p>
<br>

<h1> Wait <h1>
<p> dice al thread corrente (cioè che legge la chiamata a questo metodo) di abbandonare il monitor e porsi in pausa finché qualche altro thread non entra nello stesso monitor e chiama notify o sopraggiunga un timeout. 



<h1> Notify <h1>
<p> risveglia un unico thread in attesa sul monitor dell’oggetto in questione. Se più thread sono in attesa, la scelta avviene in maniera arbitraria , dipendente dall’implementazione della macchina virtuale Java. Il thread risvegliato compete con ogni altro thread, come di norma, per ottenere la risorsa protetta</p>
<br>
<h1>Notifyall<h1>
<p> richiama dalla pausa tutti i thread che hanno chiamato wait() in quello stesso oggetto. Viene fra questi eseguito per primo quello a più alta priorità.</p>
<br>
<h1> Enum <H1>
<p> è un tipo speciale introdotto nelle ultime versioni di java (disponibili dalla versione 1.5 del JDK (JavaSE Development Kit)) che nasce dalla necessità di associare ad una variabile un ben definito range di valori . </p>
<br>
<h1> come usiamo questi metodi nel nostro programma<h1>

![Wait](http://i.imgur.com/g0hxVY1.png)
<p> il metodo wait() in questo programma serve a gestire i filosofi veniva applicato sul metodo aspettaForchetta() poiché
un filosofo senza 2 forchette non poteva mangiare e quindi doveva entrare in attesa</p>
<br>

![NotifyALL](http://i.imgur.com/G1Qiel4.png)
<p> il metodo NotifyAll() serve ad avvisare i filosofi che uno di loro ha smesso di mangiare e quindi un altro (scelto dal computer) può iniziare a mangiare </p>
<br>

![Enum](http://i.imgur.com/3qXOSRR.png)

<p> nel nostro caso il programmatore associa le azioni a dei valori in modo tale da semplificare e rendere più leggibile il codice, tanto il programma grazie al tipo <b>ENUM</b> associa le azioni a una serie di numeri definita </p>