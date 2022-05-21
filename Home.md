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
- Heroku: 

Documenti:

- (da eliminare, è questo documento) Deliverable #5: Sprint Backlog - https://docs.google.com/document/d/1O-MFFwRIaYNcgZgootyXmMyA0EN6aQWXyLxU_jJNu2A/edit?usp=sharing

# Sezione generale

## Organizzazione Repository

Nella repository avremo la seguente struttura:
- file README.md
- directory frontend
    - file server.js
    - directory APIv1

- directory backend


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

## Sprint planning

(Commentare aspetti rilevanti del meeting + inserire link allo Sprint Backlog con tabella e burndown chart)
- Sprint planning: https://docs.google.com/spreadsheets/d/1H1t9FGW3eCfxdHbUJt08vVwTrv169JhIcOzZGdPh1jQ/edit?usp=sharing

## Test cases

https://docs.google.com/spreadsheets/d/1iJQsxkhdVOzT24k7C1QqwF9Zj3NriDJ-ztCm1HWQhnM/edit?usp=sharing

## Sprint review

(Commentare aspetti rilevanti del meeting: demo e discussione successiva)

## Product backlog refinement

(Commentare aspetti rilevanti del meeting e variazioni al product backlog)

## Sprint retrospective

(Commentare conclusioni del meeting, cosa ha funzionato, cosa no, adozione di pratiche “agile”, dinamiche di gruppo, spunti per il prossimo sprint, etc.)
