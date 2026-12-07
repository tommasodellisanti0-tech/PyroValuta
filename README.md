# \[PyroValuta]

\##01. Descrizione in una sola frase
\[Questo prototipo didattico d'intelligenza artificiale mostra tutte le informazioni necessarie su un determinato lotto di plastica (la resa dell’olio stimata, le emissioni parametriche di CO2 del processo, l’idoneità del lotto per essere utilizzato per il processo di riutilizzo)]

## 02\. Il problema in fase di risoluzione

\[Il problema riguarda operatori del riciclo e ricercatori che devono valutare l'idoneità di ogni nuovo lotto o cambiamento della sua composizione.
Alcune volte, manca un metodo strutturato e, senza di esso, si rischiano valutazioni incoerenti, mancata individuazione dei rischi e scelte di trattamento non adeguatamente motivate. PyroValuta è un workflow AI di supporto decisionale che aiuta queste nei controlli deterministici, generazione del report e memoria dei lotti ed è privo di qualsiasi autonomia nella gestione di un impianto.]

## 03\. Come funziona l'agente

* **Input:** \[L’agente riceve tutte le informazioni riguardanti il lotto in questione (codice, composizione polimerica…)]
* **Elaborazione:** \[L’agente fa l’analisi del lotto attraverso ricerche approfondite]
* **Output:** \[L’agente mostra all’operatore tutti i risultati finali dell’analisi]

## 04\. Fonti di dati e API utilizzate

* **\[@google/genai (gemini-3.1-flash-lite)]:** \[Dati simulati e/o reali] – *Note termini di servizio: \[uso gratuito]*
* **\[googleSearch]:** \[Dati reali] – *Note termini di servizio: \[uso gratuito]*
* **\[GEMINI\_API\_KEY]:** \[Dati simulati e/o reali] – *Note termini di servizio: \[uso gratuito]*

## 05\. Limitazioni note e casi limite

\[L’agente non controlla, eventualmente, l'attendibilità delle informazioni date dall'utente. Inoltre: analizza solo la presenza di PE, PP, PS, PET e PVC; non prende in considerazione alcuni fattori industriali (come il consumo energetico, smaltimento dei materiali in eccesso e, eventualmente, pericolosi…); non gestisce la tracciabilità dei rifiuti e, se c'è contraddizione tra testo e numeri (tipo quando si scrive "scarti di PVC al 50%" nelle note lasciando "PVC= 0%), il sistema "va in crisi". Tuttavia, partiamo da questi presupposti:

* L'utente dovrebbe conoscere già le frazioni polimeriche reali su base secca e riferire correttamente alla sola frazione polimerica priva di acqua e inerti.
* La miscela si dovrebbe comportare come somma pesata indipendente di 6 coefficienti fissi, ignorando temperatura scelta, reattore e interazioni tra polimeri.
* Tutto il cloro dovrebbe derivare da PVC rigido ideale stechiometrico, ignorando PVC plastificato (con meno cloro), additivi alogenati non-PVC o sali inorganici.
* L'agente presuppone un fabbisogno termico fisso, un HHV fisso del syngas, una formula parametrica fissa per la CO₂e/t, un riferimento fisso di incenerimento, soglie interne fisse del prototipo come filtro cautelativo preliminare (assumendo che ogni conferma operativa venga demandata a laboratorio e impianto reale.
* L'agente presuppone che "GEMINI\_API\_KEY" sia disponibile sul server e che Gemini rispetti le istruzioni di sistema e lo schema JSON senza introdurre prescrizioni operative o fonti inventate.]

## 06\. Revisione etica

\[Per quanto riguarda l'aspetto etico, possiamo dire questo:

* **Privacy**: L’app non ha login e non raccoglie informazioni sull'account, email o profili personali. Accede solo ai dati inseriti nel modulo. Inoltre, I record sono salvati in chiaro nel database "SQLite" locale (durante l’analisi, composizione, massa e note vengono inoltre inviati ai server di Google tramite @google/genai. I dati, dunque, rimangono lì fino a quando l'utente non li elimina dallo "Storico"). Per finire, nell’interfaccia non è presente alcuna informativa privacy né una casella di consenso prima di salvare i dati o inviarli alle API server-side di Gemini.
* **Pregiudizi**: L’agente si basa su regole deterministiche e coefficienti lineari fissi scritti nel codice (per PE, PP, PS, PET, PVC, Altri), una base statica ispirata esclusivamente alla normativa UE (Dir. 2008/98/CE, Dir. 2018/851, Dec. 2019/1004) e un modello Gemini pre-addestrato di cui non controlliamo il dataset originale.
* **Trasparenza**: L’interfaccia mostra il workflow a 6 passi, distingue sempre "DATI UTENTE", "ESEMPIO DIMOSTRATIVO", "MOTORE A REGOLE" e "TESTO GEMINI", elenca gli allarmi con codice/regola e segnala esplicitamente eventuali errori della ricerca web. Tuttavia, il ragionamento interno di Gemini resta una “scatola nera” e i coefficienti numerici esatti delle formule di resa/energia/CO₂e non sono tutti mostrati in UI. Inoltre, il report include già motivazione tecnica, limiti e JSON esportabile, ma non esiste una funzione interattiva per fare domande di chiarimento né un canale di spiegazione verso un esperto umano.
* **Responsabilità**: Essendo un prototipo didattico senza autonomia impiantistica, la responsabilità operativa di eventuali decisioni errate ricade su chi utilizza il risultato senza verifiche analitiche e ingegneristiche reali, mentre la responsabilità dei difetti software ricade sull’autore/progettista del prototipo. Tuttavia, né in "README.md", né in "BRIEF.md", né nell’interfaccia è indicato il nome, recapito o E-mail della persona responsabile.
LINK: https://ai.studio/apps/f40d816e-5c16-409f-ab69-639a59eb7300
