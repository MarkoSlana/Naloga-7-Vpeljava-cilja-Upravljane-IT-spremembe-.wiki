# COBIT 2019: Podprtost cilja BAI06 - Upravljane IT spremembe (GitHub)

Ta stran opisuje, kako storitev **GitHub** podpira cilj **BAI06 - Upravljane IT spremembe** pri projektu **eFDI** (nadgradnja z GDPR zahtevami). Osredotočamo se na prakse **BAI06.01-BAI06.04** in na metrike, ki jih GitHub omogoča samodejno.

---

## 1) Katere prakse cilja BAI06 so podprte s storitvijo GitHub in v kolikšni meri?

### BAI06.01 - Evaluate, prioritize and authorize change requests  
**Ocena podprtosti: visoka (z dopolnitvami procesa).**

**Kako GitHub podpira prakso:**
- **Issues** delujejo kot formalni “change requesti” (zahteve za spremembe / napake).  
- **Strukturiran opis issue-ja** (predpogoji, koraki, expected/actual, posnetki, logi) omogoča oceno vpliva.
- **Labels** (npr. `gdpr`, `security`, `cookies`, `privacy-policy`) omogočajo kategorizacijo in hitro filtriranje.
- **Projects (board)** omogoča prioritetizacijo in načrtovanje (premikanje kartic po fazah).
- **Milestones** povežejo spremembe v večje pakete (npr. M1-M4).
- **Assignees + komentarji** omogočajo dodelitev odgovornosti in usklajevanje.

**Kaj je delno podprto (odvisno od dogovorjenega procesa):**
- “Formalna odobritev” in analiza vpliva (impact analysis) nista avtomatski funkciji GitHuba, vendar ju zagotovimo s:
  - obvezno uporabo issue predloge,
  - obveznim PR pregledom (review) pred vključitvijo spremembe.

---

### BAI06.02 - Manage emergency changes  
**Ocena podprtosti: srednja.**

**Kako GitHub podpira prakso:**
- Nujne popravke lahko obravnavamo kot posebne **Issues** z labelom `high-risk` ali `bug` (npr. “urgent GDPR fix”).
- **Pull requests** omogočajo kontrolirano uvedbo spremembe tudi pri nujnih popravkih (hitrejši review, jasna sled).
- **Reverts** (povratne spremembe) so sledljive skozi commit/PR zgodovino.

**Kaj je delno podprto:**
- COBIT pri urgentnih spremembah zahteva jasno definicijo “kaj je emergency”, postopek odobritve in post-implementacijski pregled. GitHub to podpira posredno:
  - dogovorimo se, da imajo emergency spremembe poseben label in krajši tok (npr. “Emergency → Review → Done”),
  - po zaključku dodamo komentar “post-implementation review” (kaj je šlo narobe, kaj izboljšamo).

---

### BAI06.03 - Track and report change status  
**Ocena podprtosti: zelo visoka.**

**Kako GitHub podpira prakso:**
- **Project board** (faze/stolpci) je neposreden mehanizem za sledenje statusu sprememb (Backlog → In progress → Review → Done).
- **Issue status** (open/closed) + povezave **issue ↔ PR ↔ commit** omogočajo sledljivost od zahteve do realizacije.
- **Milestones** prikazujejo napredek (koliko nalog je dokončanih v okviru mejnika).
- Zgodovina komentarjev in sprememb v issue-jih predstavlja komunikacijo o statusu.

---

### BAI06.04 - Close and document the changes  
**Ocena podprtosti: visoka.**

**Kako GitHub podpira prakso:**
- **Zapiranje issue-jev** s PR referenco (npr. “Fixes #6”) zagotovi, da je sprememba povezana s konkretno implementacijo.
- **PR opis + review komentarji** dokumentirajo razloge in način izvedbe.
- **Wiki/README/docs** omogočajo posodobitev dokumentacije (npr. Izjava o zasebnosti, Izjava o piškotkih, opis revizijske sledi).
- **Tags/Releases** (če jih uporabimo) delujejo kot povzetek dokončanih sprememb.

**Kaj je delno podprto:**
- Pravilnik o hrambi dokumentacije (retention) in formalni postopki so organizacijska zadeva; GitHub zagotavlja verzioniranje in zgodovino, politika hrambe pa je stvar pravil projekta.

---

## 2) Katere metrike cilja BAI06 so na storitvi GitHub podprte samodejno?

Spodaj so metrike, ki jih GitHub nudi že z osnovnimi funkcijami (Issues/PR/Milestones/Projects), brez posebnih dodatnih orodij.

### Metrike povezane z BAI06.01 (zahteve, ocena, prioritizacija)
- **Število change requestov**: število odprtih issue-jev v določenem obdobju.
- **Porazdelitev po kategorijah**: število issue-jev po labelih (npr. `gdpr`, `security`, `cookies`).
- **Delež odobrenih sprememb (posredno)**: število merge-anih PR-jev glede na odprte PR-je.
- **Neuspešne spremembe (posredno)**: PR-ji zaprti brez merge / revert PR-ji / ponovno odprti issue-ji (reopened).

### Metrike povezane z BAI06.02 (urgentne spremembe)
- **Število urgentnih sprememb**: issue-ji z labelom `high-risk` ali dogovorjenim `emergency`.
- **Delež urgentnih sprememb**: urgentne spremembe / vse spremembe v obdobju.
- **Čas do implementacije urgentne spremembe**: od odprtja issue-ja/PR do merge.

### Metrike povezane z BAI06.03 (sledenje in poročanje statusa)
- **Število in starost backloga**: število odprtih issue-jev + čas od odprtja (“age”).
- **Lead time / cycle time (posredno)**:
  - čas od odprtja issue-ja do zaprtja,
  - čas od odprtja PR do merge.
- **Napredek po mejnikih**: GitHub sam prikaže % dokončanih nalog v milestone-u.
- **Status poročanje**: stanje kartic v Project boardu (kolikšen del je v kateri fazi).

### Metrike povezane z BAI06.04 (zapiranje in dokumentiranje)
- **Število zaprtih sprememb**: closed issue-ji v obdobju.
- **Povezanost sprememb z implementacijo**: issue-ji, ki so zaprti preko PR (“Fixes #…”).
- **Dokumentacijska aktivnost**: PR-ji/commiti, ki spreminjajo wiki ali docs (če uporabljamo label `documentation`).
- **Napake v dokumentaciji (posredno)**: število review komentarjev na dokumentacijskih PR-jih ali število popravkov pred merge.

---

## Kako je to uporabljeno v projektu eFDI (GDPR nadgradnja)
V eFDI projektu so spremembe vezane na GDPR funkcionalnosti (piškotki, izjave, minimizacija, revizijska sled, RBAC). GitHub zagotavlja:
- sledljivost od ideje do implementacije (issue -> PR -> merge),
- pregled nad statusom (project faze),
- dokazljivost in dokumentiranje (wiki + komentarji + zgodovina),
kar podpira BAI06 in hkrati pomaga pri nadzoru skladnosti.