---
title: PushQuantum Hackathon 2026 a Monaco
description: "Due sfide, di Planqc e Quantinuum: un compilatore per un computer quantistico ad atomi neutri e la preparazione di stati termici."
date: 2026-11-20
endDate: 2026-11-22
dateLabel: 20–22 novembre 2026
location: Research Campus Garching (Monaco di Baviera)
result: 2° posto nella sfida Quantinuum e menzione d'onore nella sfida Planqc
gallery:
  - src: ./images/team.jpg
    alt: Otto membri di QubiTO con la maglietta viola del team intorno al roll-up di PushQuantum, alcuni in piedi e altri seduti sul pavimento di un atrio del campus.
  - src: ./images/stage.jpg
    alt: Quattro membri di QubiTO con la maglietta viola sul palco di un'aula insieme ad altre quattro persone, sotto la scritta «QubiTO-gether» proiettata sullo schermo.
  - src: ./images/certificates.jpg
    alt: Quattro membri di QubiTO con la maglietta viola mostrano i certificati del secondo posto e dei Babbo Natale di cioccolato, in fila sul palco con altre cinque persone.
---

Nel terzo weekend di novembre il nostro team ha avuto l'occasione di partecipare al PushQuantum Hackathon di Monaco, organizzato dal team studentesco PushQuantum. In tre giorni abbiamo conosciuto studenti da tutta Europa e affrontato diverse sfide sulle tecnologie quantistiche, ottenendo risultati notevoli.

Per la sfida di Planqc, in cui abbiamo ottenuto una menzione d'onore, siamo partiti da un'osservazione spesso trascurata: su un processore ad atomi neutri, il circuito migliore sulla carta raramente è il più efficiente sull'hardware reale. Per risolvere, su un'architettura a due zone, un problema di ottimizzazione logistica legato alle fermate degli autobus, abbiamo lavorato su due fronti. Sfruttando la struttura del grafo, abbiamo compresso la codifica da 12 a 8 qubit senza perdere informazione, progettando un ansatz variazionale su misura. In parallelo, abbiamo sviluppato un compilatore che ottimizza gli spostamenti degli atomi unendo i movimenti e riducendo al minimo i trasferimenti (shuttling) tra le due zone: ha superato del 79,83% il compilatore naïve di riferimento e ha ridotto di un fattore 54 la distanza percorsa rispetto al circuito iHVA fornito.

Quantinuum ci ha chiesto di progettare un algoritmo scalabile per simulare uno stato misto di 16 spin a diverse temperature. Al crescere della temperatura i qubit accumulano incertezza ed evolvono in stati misti, notoriamente difficili da simulare. Dopo aver esaminato gli approcci noti in letteratura, come i VQA e gli algoritmi dissipativi, abbiamo sviluppato una soluzione basata sull'ottimizzazione QUBO. Generando un insieme di stati puri e combinandoli tramite QUBO in un unico stato misto, ottimizzando le variabili macroscopiche che con i metodi convenzionali di solito si perdono, abbiamo ottenuto punteggi alti e simulazioni più realistiche. Con questa soluzione ci siamo classificati secondi nella sfida.

Il nostro più sincero ringraziamento va a tutti i partecipanti, alle aziende partner e soprattutto al team di PushQuantum per averci regalato un'esperienza indimenticabile.
