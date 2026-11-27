# Plan projekta

Radni dokument. Ovde beležimo odluke, redosled rada i otvorena pitanja. Struktura knjige živi u [`sadrzaj.md`](sadrzaj.md).

---

## Cilj

Napisti praktičnu knjigu o bulinu za prosečnog penjača. Ton: tečan knjiški prozni stil (ne uputstvo, ne slang) — vidi `stil.md`.

## Publika

- Svi nivoi (od početnika do iskusnih)
- Svi stilovi penjanja
- Jezgro zajedničko za sve; razlike po stilu u poglavlju „Bowline u penjanju“

## Tehnologija

- Markdown fajlovi
- Git + GitHub za verzije
- Kasnije opciono: Quarto ili mdBook za PDF/HTML
- Folder `publish/` se ne dira ručno (ako se pojavi pri deploy-u)

---

## Dogovorene odluke

1. **Naslov:** Šta sve prosečan penjač treba da zna o Bulinu a nije znao koga da pita
2. **Sadržaj vs plan:** `sadrzaj.md` = mapa knjige; `PLAN.md` = radni dogovori i status
3. **Osmica:** nije varijanta bulina. Ide u poglavlje Varijante, u odeljak „iste namene, drugi čvor“
4. **Backup:** opisuje se uz pojedinačne varijante (nije univerzalno isti). U Čestim greškama samo unakrsne greške
5. **Poglavlje 7 (druge oblasti):** za sada opciono / dodatak — ne sme da odvuče fokus sa penjanja
6. **Ponavljanja:** „kako vezati“ živi u Klasičnom / Varijantama; u „Bulin u penjanju“ ide kontekst; u **Sistemima** ide sklop (sidrišta…), ne ponavljanje vezivanja
7. **Istorija u penjanju:** opšta istorija = poglavlje 1; istorija upotrebe u penjanju = poglavlje 5 (u 1. samo najava)
8. **Citate:** za sada ne koristimo; eventualno kasnije (izvori / Ashley i sl.)
9. **Obraćanje:** bez „ti“ — impersonalno / penjač / knjiga
10. **Mnemotehnika:** ne kao uputstvo za vezivanje. Izuzetak: gl. 2 — zec/rupa/drvo jednom kao most ka anatomiji; dalje samo termini
11. **Orijentacija:** klasični bulin = rep u omči; levi i desni (ogledalo) oba su klasični i OK. Cowboy = rep van omče (nije samo ogledalo). Varijante od klasičnog osim ako piše drugačije.
12. **Prozni stil:** tečan knjiški tekst (uzor gl. 3); ne stil uputstva; ne slang — detalj u `stil.md`
13. **Sistemi (gl. 6):** sidrišta i sklopovi sa bulinom — posle „Bulin u penjanju“

---

## Redosled rada

1. [x] README, sadržaj, plan
2. [ ] Dopuniti celine u `sadrzaj.md` za ostala poglavlja (5–9); gl. 1–3 draft
3. [ ] Odlučiti sudbinu poglavlja 7 / druge oblasti (puno / dodatak / izbaciti)
4. [x] Lokalni Git (`git init`, `.gitignore`)
5. [ ] Povezati GitHub remote (ručno ili kad bude `gh`)
6. [x] Folder `poglavlja/` + `stil.md` (fajlovi poglavlja tek kad pišemo)
7. [ ] Pisati poglavlje po poglavlje (predlog: 4 → 5 → 6 Sistemi → 9 → 8 → 7…)
8. [ ] Proći deduplikaciju među poglavljima
9. [ ] (opciono) Build (Quarto / mdBook)

---

## Otvorena pitanja

- [ ] Da li poglavlje 7 (druge oblasti) ostaje, postaje dodatak, ili se briše?
- [ ] Lista varijanti u `sadrzaj.md` — potvrditi / izbaciti (posebno EBSB i Scott’s locked)
- [ ] Koje konkretne sisteme (pored sidrišta) ulaze u gl. 6?
- [ ] Da li greške (9) ostaju na kraju, ili idu odmah posle klasičnog bulina?
- [ ] Jezik termina u tekstu: prioritet srpski, engleski u zagradi — potvrditi
- [ ] Da li knjiga ima i štampani PDF kao cilj od prvog dana?

---

## Status

| Stavka             | Stanje                                         |
| ------------------ | ---------------------------------------------- |
| README             | urađeno                                        |
| Sadržaj (mapa)     | gl. 6 Sistemi dodato; brojevi 7–9 pomereni |
| Plan               | v1.1                                           |
| Tekstovi poglavlja | folder prazan — fajlovi kad krenemo pisanje    |
| `stil.md`          | urađen (v1)                                    |
| Git (lokalno)      | inicijalizovan                                 |
| GitHub             | nije povezano (`gh` nije dostupan u okruženju) |

---

## Beleške / izmene

- 2026-07-23 — Predgovor `00-predgovor.md`: za koga jeste/nije tekst; bezbednosna napomena unutra.
- 2026-07-23 — Ton: lagani penjački slang OK u tragovima (`stil.md`); ne „hali“ / jako opušten.
- 2026-07-23 — Gl. 2: napomena o terminima; odeljak zec/rupa/drvo kao most ka anatomiji; `stil.md` izuzetak.
- 2026-07-15 — Kreiran projekat; dogovorena tehnologija i okvirni sadržaj.
- 2026-07-15 — `git init`, `.gitignore`; radna lista varijanti u `sadrzaj.md`.
- 2026-07-15 — Folder `poglavlja/` i `stil.md`; skeleti poglavlja obrisani (kreiraju se uz rad).
- 2026-07-15 — Poglavlje 1: penjačka istorija skraćena na najavu; detalj ostaje za poglavlje 5.
- 2026-07-15 — Poglavlje 1: merge — Smith 1627 + stariji tragovi + „zašto je važno“, bez duplikata.
- 2026-07-15 — Proba jako opuštenog tona odbijena; vraćena prethodna verzija gl. 1. Traži se sredina.
- 2026-07-15 — Dogovor: bez obraćanja na „ti“.
- 2026-07-15 — YouTube / slični izvori OK uz preciznu formulaciju (nije isto što i opušteni ton).
- 2026-07-16 — Početak rada na poglavlju 2: celine u `sadrzaj.md`, fajl `02-kako-funkcionise.md`.
- 2026-07-16 — Gl. 2: opšti termini pre anatomije bulina i mehanike (bez odvojenog poglavlja).
- 2026-07-16 — Gl. 2 edit-pass završen (termini, bez ti/vi, format, usklađen sadržaj).
- 2026-07-17 — Početak gl. 3: `03-klasicni-bulin.md` (draft), celine + orijentacija/cowboy.
- 2026-07-17 — Ispravka: levi/desni = ogledala klasičnog; cowboy = rep van omče (ne ogledalo).
- 2026-07-17 — Zaključan prozni stil knjige (tečan, ne uputstvo) u `stil.md`; uzor gl. 3.
- 2026-07-17 — Novo poglavlje 6 **Sistemi** (sidrišta/sklopovi); druge oblasti → 7, testovi → 8, greške → 9.
- 2026-07-17 — Gl. 4: kreiran `04-varijante.md` + celine (cowboy prvi posle uvoda).
