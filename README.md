# Vento Live

Web app di Grana Racing che mostra il vento in tempo reale e ruota la bussola in base a come tieni il telefono.
La bussola è un contagiri: l'anello esterno gira col telefono e la freccia gialla punta nel verso in cui spinge il vento (le code sono dal lato da cui arriva), il quadrante interno segna la velocità. Sotto trovi se lo hai in faccia, alle spalle o al traverso.

- Dati: [Open-Meteo](https://open-meteo.com) (gratuito, senza chiave), aggiornati ogni 5 minuti
- Velocità in km/h, nodi o m/s, raffiche, scala Beaufort, previsione delle prossime ore
- Si installa come app: dal browser del telefono, "Aggiungi a schermata Home"

Serve HTTPS (GitHub Pages va bene): senza, il telefono blocca GPS e bussola.

Con il pulsante **Circuiti** scegli una pista del calendario MotoGP 2027 (provvisorio) e vedi il vento lì; l'ultima scelta resta salvata.

**Avviso raffiche**: scegli una soglia (si vede come tacca rossa sul contagiri). Quando le raffiche la superano compaiono un banner rosso, un segnale acustico, la vibrazione (dove il telefono la supporta) e una notifica se l'hai permessa. Le ore con raffiche oltre soglia sono evidenziate in rosso. Funziona con l'app aperta.
