> Questa è la wiki del progetto SE-BarAdvisor

# Sezione introduttiva

## Team Members

- Giovanni Foletto, 218065, @giovannifoletto
- Giuseppe Ostacchini, 218812, @beppeOsta
- Daniele Carraro, 218542, @diocarro

## Project idea

La project idea, BarAdvisor, è un'applicazione in cui i Gestori dei Locali possono, in modo facile e intuitivo, pubblicizzare le proprie attività quali il proprio Locale e gli Eventi organizzati. Allo stesso tempo, i Clienti possono trovare tutte le informazioni necessarie in un unico posto insieme alla garanzia della massima qualità tramite il sistema di recensioni e ranking.

## Links e documentazione

- Apiary: https://baradvisor.docs.apiary.io/
- Heroku: https://se-baradvisor.herokuapp.com/

Documenti:

Sprint Backlog #1 - https://docs.google.com/document/d/1O-MFFwRIaYNcgZgootyXmMyA0EN6aQWXyLxU_jJNu2A/edit?usp=sharing

# Sezione generale

## Organizzazione Repository

Nella repository avremo la seguente struttura:
- file README.md
- directory frontend
    - file server.js
    - directory APIv1

- directory backend
    - file server.js
    - directory controllers (viene messa tutta la logica dietro gli endpoint)
    - directory middleware (vengono messe quelle funzioni di middleware come il check dell'autenticazione)
    - directory models (vengono salvati i modelli del database)
    - directory routes (vengono salvati i vari file in cui vengono specificati gli endpoint)


## Strategia di branching

La nostra strategia di branching è la GitFlow Workflow. Di fatto quindi manterremo queste branch:  
- main (che conterrà il codice production-ready)
- development (che conterrà il codice in development)
- feature branches (saranno più di una e conterranno una feature per branch)

Per ogni feature verrà aperta una branch dal development e quando sarà finita allora si mergerà di nuovo nel development.
La branch main di base conterrà sempre il codice di ogni release.

## Product backlog

https://docs.google.com/document/d/16rehLyABzN7Js_ZVhloJa-OQath7OSZhOE8YumTBFcE/edit?usp=sharing

## Definizione di "Fatto"

Nel nostro progetto utilizzeremo i seguenti parametri per definire il lavoro completato:
- Una feature completa è stata implementata e pronta a essere mergata nel development branch.
- Codice testato e funzionante
- Codice commentato adeguatamente
- Codice scritto secondo le regole di linting definite nella root directory
- API documentata secondo gli standard openAPI.

# Sezione Sprint #1

## Goal

Il goal di questo sprint è quello di riuscire ad implementare le funzioni base dell'applicazione, ovvero registrazione e login, e la back-bone del progetto quindi gli schemi del Locale e dell'Evento. Inoltre, l'implementazione del routing tra gli elementi/ le pagine creati a livello frontend e tutti gli endpoint a livello backend. Infine, una versione non completa dei componenti più complessi come il profilo Locale e il profilo Evento.
Abbiamo corretto lo product backlog (minestrone #4) perché ci siamo accorti solo iniziando questo sprint che avevamo sbagliato a compilarlo.

## Sprint planning

- Sprint planning: https://docs.google.com/spreadsheets/d/1H1t9FGW3eCfxdHbUJt08vVwTrv169JhIcOzZGdPh1jQ/edit?usp=sharing

## Test cases

https://docs.google.com/spreadsheets/d/1iJQsxkhdVOzT24k7C1QqwF9Zj3NriDJ-ztCm1HWQhnM/edit?usp=sharing

## Sprint review

Durante lo sprint review abbiamo utilizzato la demo dell'applicazione, svolgendo tutti i task che ci eravamo prefissati di implementare. In questa fase abbiamo corretto gli ultimi bug sull'integrazione backend-frontend e abbiamo constatato che il prodotto funziona. 

## Product backlog refinement

Durante il meeting non abbiamo avuto particolari aggiunte al product backlog, e quindi possiamo continuare a sviluppare seguendo la tabella di marcia prestabilita.

## Sprint retrospective

Durante il meeting finale siamo riusciti a notare delle mancanze di alcune funzionalità e abbiamo corretto piccoli errori di implementazione, trovati durante la demo.
Durante lo sprint abbiamo usato la piattaforma Trello che ha fornito un supporto per il metodo di sviluppo agile molto importante per mentenere il focus sugli obiettivi e le funzionalità da implementare.

Non abbiamo riscontrato particolari problemi in questa fase e siamo riusciti a completare tutti gli obiettivi che ci eravamo prefissati per questo sprint, pur partendo con un po' di ritardo.

# Sezione Sprint #2

## Goal

L'obiettivo di questo sprint è il completamento dell'implementazione delle funzioni pianificate nello sprint planning, che consistono in funzioni aggiuntive rispetto a quelle base implementate nel primo sprint che consentono l'aggiunta di funzionalità utili per l'utente e previste dal product backlog. L'obiettivo principale è quello dell'implementazione delle API a backend ovvero la creazione e il testing degli endpoint previsti per la corretta esecuzione delle funzionalità. Si cercherà comunque di sviluppare la parte frontend il più possibile; inoltre il deploy dell'applicazione su Heroku e la realizzazione della parte di testing automatico.

## Sprint planning

- Sprint planning: https://docs.google.com/spreadsheets/d/1nYADwwiMMgtxhnrGiP8T5aY0JUH6ubG8jYyQ8DMP5T0/edit?usp=sharing

## Test cases
https://docs.google.com/spreadsheets/d/1_R5MSdJ5yri0sUWBgFbSzsIKR1iwaD1mVD_7qnxDy9U/edit?usp=sharing

## Sprint review
Durante le varie riunioni è emersa la necessità di rifare il frontend dall'inizio. Abbiamo quindi dovuto rivedere lo sprint backlog, riadattandolo al nuovo carico di lavoro. Per questa motivazione alcune feature, inizialmente in programma, non saranno implementate in questo sprint. 

## Product backlog refinement

Come già specificato nello sprint review, a causa del cambio di programma dovuto al rifacimento del frontend alcune feature quali la gestione delle segnalazioni e la parte riguardante il "passaporto dei bar" non verranno implementate, essendo state considerate di minor importanza rispetto ad altre feature.

## Sprint retrospective

Il gruppo ha dimostrato ottima coesione e si è ben suddiviso i compiti ottenendo un risultato soddisfacente. Abbiamo applicato la metodologia agile separando i compiti in micro-task, rendendo più facile dividersi il carico di lavoro e l'implementazione delle varie componenti tra loro. Inoltre ciò ci ha permesso di rivalutare un'intera parte del codice, senza compromettere il proseguimento delle altre attività.

# Stack Tecnologico Utilizzato

Nel progetto abbiamo utilizzato le seguenti tecnologie. 
Per il frontend il framework `Vue3` con state manager (`Vuex Store`) e router integrato (`Vue Router`).
Per il backend abbiamo usato `Nodejs`, con `express` come server http e `MongoDB` come database. Per la gestione della sicurezza abbiamo utilizzato i `JsonWebToken`. Inoltre utilizziamo la libreria `multer` per la gestione dei dati `formdata/multipart` e `Nodemailer` per l'invio delle email di notifica.

# Diagramma infrastrutturale del deploy finale
Il deploy viene organizzato in questo modo. 
Sulla piattaforma Heroku si effettua l'hosting dell'api che risponde a tutte le route `/api/v?`, mentre il frontend viene compilato e iniettato a buildtime nella cartella `static` che risponde all'endpoint `/` del server.
Il processo di rilascio viene sviluppato secondo questa pipeline:
- ogni branch parte dal developmente e implementa una feature completamente
- quando una feature è completa si effettua il merging nel development.
- Se tutti i test del development passano, allora si effettua il merging nel main
- Il codice nel main viene rilasciato sulla box di heroku automaticamente nella fase di staging, dove si effettua un testing manuale dell'interfaccia
- Se l'ultimo tipo di test funziona, allora si rilascia il sito in production.

# CI/CD
Il testing viene eseguito in automatico ogni push o pull request sulle branch: main, development.
Ogni push sul main, corrisponde a una nuova buil dell'applicazione su heroku.





