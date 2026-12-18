<h1 align="center">Valerio Evangelista</h1>

<p align="center">
  Junior Backend Developer - Java / Spring Boot<br>
  Roma · Disponibile da subito, in sede, in modalità ibrida o da remoto · Referenze disponibili
</p>

<p align="center">
  <a href="https://valeva.dev"><img src="https://img.shields.io/badge/valeva.dev-111827?style=for-the-badge&logo=googlechrome&logoColor=white" alt="valeva.dev"></a>
  <a href="https://www.linkedin.com/in/valerio-evangelista/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  <a href="mailto:valerioevangelistakk@gmail.com"><img src="https://img.shields.io/badge/valerioevangelistakk@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="valerioevangelistakk@gmail.com"></a>
</p>

---

## Profilo

Sviluppatore backend Java, al terzo anno di Ingegneria Informatica; dal 2023 al 2025 ho gestito una sede di autoscuola.
Oggi sviluppo, dai requisiti al rilascio, la piattaforma di Fabricamente e il sistema di voto online di AIF.
In Java ho sviluppato un gestionale modulare con Spring Boot.

## Competenze tecniche

**Linguaggi**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)

**Backend**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring_Data_JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Spring Modulith](https://img.shields.io/badge/Spring_Modulith-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![OAuth](https://img.shields.io/badge/OAuth-4B5563?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)

**Dati e test**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit_5-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=for-the-badge)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)

**Strumenti**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=for-the-badge&logo=intellijidea&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)

**Frontend**

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Payload CMS](https://img.shields.io/badge/Payload_CMS-000000?style=for-the-badge&logo=payloadcms&logoColor=white)

## Esperienza

### Sviluppatore full-stack · Fabricamente, Roma
*12/2025 - oggi*

- Unico sviluppatore del sito aziendale e della piattaforma del centro di orientamento universitario: sito con CMS headless e dashboard gestionale di 37 pagine su PostgreSQL.
- Processi aziendali nel backend: CRM dei lead, provvigioni dei consulenti con approvazione a stati, contabilità verso gli atenei con quadratura fatture-rendiconti, previsioni degli incassi.
- Integrazioni: lead Facebook con Meta Graph API, estensione Chrome che legge i portali degli atenei, server MCP per interrogare i dati con Claude, agente vocale AI con ElevenLabs (non ancora attivo).

<details>
<summary><b>Mostra il dettaglio della piattaforma</b> (11 punti)</summary>

*Next.js 16 · TypeScript · PostgreSQL · Payload CMS*

- CRM dei lead: pipeline a stati con chiusure automatiche, assegnazione ai consulenti, import ed export con mappatura configurabile di colonne, stati e consulenti, email automatiche e notifiche push web, anche su Android.
- Lead Facebook (Meta Lead Ads, Graph API): webhook con verifica della firma HMAC e job notturno che recupera i lead che il webhook non consegna, senza creare duplicati.
- Provvigioni dei consulenti: flusso a stati in cui il consulente si attribuisce l'iscrizione e il titolare conferma, corregge, riassegna e paga; aliquote configurabili con storico.
- Contabilità verso gli atenei: studenti per anno accademico, rendiconti e fatture con quadratura, storico e previsioni degli incassi, divisi tra certi e stimati.
- Statistiche sui lead per stato, provenienza e consulente, con query aggregate su PostgreSQL in Server Components e cache lato server.
- Estensione Chrome che legge i portali degli atenei con la sessione dell'operatore e porta in dashboard iscritti e rette; il suo pacchetto è generato dalla build del sito.
- Server MCP remoto (Streamable HTTP) collegato a Claude come connettore: accesso OAuth con il login della dashboard e i permessi del singolo account, per interrogare lead, provvigioni e contabilità.
- Agente vocale AI (ElevenLabs, telefonia Telnyx) che chiama i nuovi lead e fissa appuntamenti; non ancora attivo.
- Import dello storico delle fatture da Excel: uno script prova l'import su una copia locale del database e produce un unico file SQL con controlli, applicato solo dopo la prova.
- Operazioni: 4 job notturni pianificati su Vercel, backup del database con GitHub Actions, migrazioni in produzione da un solo comando che verifica host e database prima di scrivere, invii e chiamate verso l'esterno abilitati solo nel deploy pubblico.
- Qualità: TypeScript strict, test con Vitest, controlli automatici sull'architettura (struttura delle cartelle, import tra aree, log senza dati personali).

</details>

### Sviluppatore e responsabile tecnico del voto online · AIF - Associazione Italiana Formatori
*10/2026 - oggi*

- Sistema di voto a scrutinio segreto per circa 2.000 soci, in TypeScript, Next.js e PostgreSQL; primo voto previsto a marzo 2027.
- Voto cifrato nel browser, che il server non vede mai in chiaro; spoglio con due dei tre membri della commissione elettorale; un voto per socio garantito da una transazione.

<details>
<summary><b>Mostra il dettaglio del sistema di voto</b> (4 punti)</summary>

*TypeScript · Next.js · PostgreSQL · Drizzle*

- Ogni socio riceve via email un codice personale, che viaggia solo nella parte del link che il browser non invia al server; il database ne conserva solo l'hash.
- Il browser cifra la scheda con AES-256-GCM e divide la chiave in tre parti (Shamir, 2 su 3), ciascuna cifrata con RSA-OAEP per un membro della commissione; lo spoglio avviene nei browser di due membri.
- Ricevuta per ogni scheda, registro delle azioni, cancellazione automatica dei dati un anno dopo la chiusura.
- Le schede coprono le votazioni dello statuto: consiglio nazionale fino a 7 preferenze, revisore, presidente e referendum. Email con Resend e notifiche di consegna; guida per la commissione elettorale.

</details>

### Istruttore di guida e insegnante di teoria · Autoscuola, Roma
*01/2023 - 09/2025*

- Gestione di una sede con tre persone: pianificazione delle guide, esami, rapporto con allievi e famiglie, primo contatto commerciale con i clienti potenziali.
- Circa 100 allievi l'anno, con oltre il 90% di promossi all'esame.

## Progetti

### Gestionale per autoscuole
*Java 21 · Spring Boot 3.5 · Spring Modulith*

- Monolite modulare in 9 moduli con Spring Modulith, dipendenze tra moduli verificate a build time.
- Ruoli con Spring Security e JWT, rate limiting, cache, audit log, documentazione OpenAPI, migrazioni Flyway.
- Test di integrazione con Testcontainers su PostgreSQL.

Il codice di questi progetti è in repository privati.

## Formazione

- **Universitas Mercatorum** · Laurea triennale in Ingegneria Informatica (L-8) · *3° anno, in corso*
- **ITS Academy Lazio Digital** · Tecnico superiore Sviluppatore software (V livello EQF) · *in corso*
- **ITI Pacinotti-Archimede, Roma** · Perito elettronico ed elettrotecnico · *2019*

## Lingue e certificazioni

Italiano madrelingua · Inglese C1 - Cambridge English: C1 Advanced (CAE), 2019
