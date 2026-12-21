# Checklist operativa AI Act per PMI (Regolamento UE 2024/1689)

Questa checklist serve a mappare in modo ordinato gli strumenti di intelligenza artificiale già presenti in azienda, chiarire il ruolo dell'organizzazione rispetto al Regolamento (UE) 2024/1689 e individuare le priorità tecniche e organizzative prima di coinvolgere consulenti legali o avviare nuove integrazioni.

> **Nota sul perimetro:** strumento di autovalutazione tecnica e organizzativa curato da [EMPV](https://empv.it/it/consulenza-ai-act/). Non sostituisce una consulenza legale formale né costituisce certificazione di conformità.

---

## 1. Censimento strumenti e Shadow AI

Prima di valutare gli obblighi, serve sapere che cosa gira davvero nei reparti. Quasi ogni PMI scopre almeno tre o quattro strumenti AI già attivi senza un censimento ufficiale.

- [ ] È stato creato un registro interno dei sistemi AI (puoi partire da [`templates/ai-system-inventory.csv`](templates/ai-system-inventory.csv)) aggiornato con una data e un referente.
- [ ] Sono stati interpellati i responsabili di direzione, commerciale, amministrazione, ufficio tecnico, HR e customer care per censire account personali o gratuiti (ChatGPT, Claude, Copilot, Gemini, trascrittori di call, generatori grafici).
- [ ] Sono stati verificati i moduli AI integrati nei software già in abbonamento (CRM, ERP, ATS per selezione personale, piattaforme email/ticketing, suite office).
- [ ] Per ogni strumento sono stati registrati: fornitore, finalità operativa, reparti utenti, tipi di dati inseriti (dati personali, dati particolari/sanitari, disegni tecnici, listini, segreti industriali) e luogo di elaborazione (UE, extra-UE o locale/on-premise).

---

## 2. Definizione del ruolo AI Act (Deployer vs Provider)

Gli obblighi cambiano in modo netto a seconda del ruolo ricoperto per ciascun singolo sistema; la stessa azienda può essere *deployer* su uno strumento e *provider* su un altro.

- [ ] Per ogni sistema nel registro è stato indicato se l'azienda agisce come **Deployer** (usa un sistema sviluppato da terzi nella propria attività professionale).
- [ ] È stato verificato se l'azienda sviluppa internamente (o fa sviluppare su misura per immetterlo sul mercato o usarlo con proprio nome/marchio) un sistema AI, assumendo il ruolo di **Provider**.
- [ ] È stato controllato l'Art. 25: l'azienda ha modificato sostanzialmente un sistema AI ad alto rischio di terzi, o ha cambiato la finalità d'uso di un sistema generico trasformandolo in un uso ad alto rischio? Se sì, va valutato il passaggio agli obblighi da Provider.
- [ ] È stato chiarito il confine rispetto all'eventuale ruolo di importatore o distributore se l'azienda rivende software o macchinari di terzi con componenti AI.

---

## 3. Controllo pratiche vietate (Art. 5 — applicabile dal 2 febbraio 2025)

Verificare l'assenza di utilizzi vietati in azienda, anche indirettamente tramite plugin o fornitori esterni:

- [ ] Nessun sistema effettua riconoscimento delle emozioni dei dipendenti sul luogo di lavoro o in contesti educativi (salvo eccezioni mediche o di sicurezza esplicitamente ammesse).
- [ ] Nessuno strumento assegna punteggi comportamentali ("social scoring") che producano trattamenti sfavorevoli sproporzionati o fuori contesto.
- [ ] Nessun software applica categorizzazione biometrica per inferire dati sensibili (es. orientamento politico, sindacale, religioso) o scraping indiscriminato di volti da internet/telecamere.
- [ ] Nessuna automazione commerciale usa tecniche subliminali o manipolative progettate per sfruttare vulnerabilità specifiche.

---

## 4. Screening sistemi ad alto rischio (Allegato III e Allegato I)

Segnalare subito qualsiasi caso d'uso che rientri nelle aree ad alto rischio, perché comporta obblighi specifici anche per i *deployer* (supervisione umana qualificata, conservazione log, informativa ai lavoratori/interessati, FRIA nei casi previsti):

- [ ] **Risorse umane e gestione del personale:** usiamo sistemi AI per filtrare CV, classificare candidati, valutare colloqui, assegnare turni/task sulla base di tratti comportamentali o monitorare/valutare le prestazioni dei dipendenti?
- [ ] **Accesso a credito, assicurazioni o servizi essenziali:** il sistema contribuisce a decidere affidabilità creditizia, pricing assicurativo salute/vita o priorità di accesso a servizi essenziali?
- [ ] **Componenti di sicurezza in prodotti regolamentati (Allegato I):** integriamo modelli AI in macchinari, dispositivi medici, automazione industriale o prodotti soggetti a marcatura CE di sicurezza?
- [ ] Per ogni eventuale sistema ad alto rischio individuato, è stata richiesta al fornitore la documentazione tecnica/istruzioni d'uso AI Act per verificare i limiti operativi dichiarati?
- [ ] Se si usa un sistema ad alto rischio sul luogo di lavoro, è prevista l'informativa preventiva ai lavoratori e ai loro rappresentanti prima della messa in servizio (Art. 26(7))?

---

## 5. Obblighi di trasparenza (Art. 50)

- [ ] Gli utenti esterni o interni che interagiscono direttamente con un chatbot o assistente vocale AI sono informati in modo chiaro che stanno parlando con un sistema automatizzato (salvo quando risulti ovvio dal contesto).
- [ ] I contenuti audio, immagini o video generati o manipolati in modo sintetico (deepfake o media realistici) usati in comunicazione o marketing rispettano i requisiti di etichettatura/tracciabilità applicabili.
- [ ] I testi generati da AI pubblicati con finalità informativa di interesse pubblico sono sottoposti a revisione umana ed editorialmente validati, oppure chiaramente segnalati.

---

## 6. Alfabetizzazione AI — Art. 4 (obbligo già in vigore dal 2 febbraio 2025)

L'Art. 4 impone a provider e deployer di adottare misure per garantire un livello sufficiente di alfabetizzazione in materia di AI al personale e alle persone che si occupano del funzionamento e dell'utilizzo dei sistemi AI per loro conto, tenendo conto delle conoscenze tecniche, dell'esperienza e del contesto d'uso.

- [ ] È stato definito un piano di formazione differenziato per ruolo (direzione/responsabili di processo vs personale operativo di reparto), evitando un webinar generico uguale per tutti.
- [ ] I partecipanti conoscono i limiti concreti degli strumenti usati (allucinazioni, errori su numeri/clausole, bias, riservatezza dei prompt) e sanno quali controlli umani sono obbligatori prima di inviare un output a clienti o scriverlo sul gestionale.
- [ ] Le sessioni svolte, i materiali distribuiti e le presenze sono tracciati in un registro interno (es. [`templates/ai-literacy-tracker.csv`](templates/ai-literacy-tracker.csv)) con cadenza di aggiornamento per nuovi assunti e nuovi strumenti.

---

## 7. Governance tecnica, sicurezza dati e raccordo GDPR

L'AI Act non sostituisce il GDPR: nella pratica aziendale i due piani vanno gestiti insieme.

- [ ] Esiste una policy interna scritta sull'uso consentito dell'AI ([bozza di struttura qui](templates/internal-ai-policy-outline-it.md)), comunicata a tutto il personale.
- [ ] Sugli account cloud aziendali (ChatGPT Business/Enterprise, Claude Team/Enterprise, Copilot, API) è verificata contrattualmente e tecnicamente la disattivazione dell'addestramento sui dati aziendali (zero-data-retention o opt-out esplicito) e la presenza di un DPA coerente con il GDPR.
- [ ] Per documenti riservati, proprietà intellettuale o dati sensibili è stata valutata un'architettura dedicata o [AI locale / on-premise](https://empv.it/it/intelligenza-artificiale-locale-aziende/) con controllo accessi per ruolo sui documenti indicizzati (RAG).
- [ ] Le integrazioni tra AI ed ERP/CRM mantengono validazioni deterministiche e approvazione umana sui passaggi critici (ordini, offerte vincolanti, variazioni contabili, risposte legali).
- [ ] Sono attivi log tecnici minimi (chi ha interrogato quale strumento/versione, quando, eventuali errori o override umani) coerenti con la conservazione richiesta.
- [ ] Esiste un processo semplice per approvare nuovi strumenti AI prima che vengano adottati da un reparto, evitando il ritorno dello Shadow AI dopo 3 mesi.

---

## Prossimi passi consigliati

1. Completare le sezioni 1, 2 e 3 entro 2 settimane: è la fotografia minima per prendere decisioni sensate.
2. Mettere in sicurezza subito gli obblighi già in vigore (Art. 4 alfabetizzazione + policy interna + verifica opt-out training sui tool cloud).
3. Pianificare gli interventi tecnici e documentali sui sistemi ad alto rischio o sulle automazioni verso clienti/ERP in vista delle scadenze 2026–2027.

Per approfondire il percorso operativo e tecnico: [Consulenza e adeguamento AI Act — EMPV](https://empv.it/it/consulenza-ai-act/) · [Formazione AI aziendale](https://empv.it/it/formazione-ai-aziendale/).
