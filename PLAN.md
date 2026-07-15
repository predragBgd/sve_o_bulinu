# Plan projekta

Radni dokument. Ovde beležimo odluke, redosled rada i otvorena pitanja. Struktura knjige živi u [`sadrzaj.md`](sadrzaj.md).

---

## Cilj

Napisti praktičnu knjigu o bulinu za prosečnog penjača — odgovori na pitanja koja inače nema koga da pita. Ton: jasan, bez elitskog žargona, sa jasnim bezbednosnim granicama.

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
5. **Poglavlje 6 (druge oblasti):** za sada opciono / dodatak — ne sme da odvuče fokus sa penjanja
6. **Ponavljanja:** „kako vezati“ živi u Klasičnom / Varijantama; u „Bowline u penjanju“ ide kontekst i situacije

---

## Redosled rada

1. [x] README, sadržaj, plan
2. [ ] Dopuniti celine u `sadrzaj.md` za ostala poglavlja (1–3, 5–8)
3. [ ] Odlučiti sudbinu poglavlja 6 (puno / dodatak / izbaciti)
4. [x] Lokalni Git (`git init`, `.gitignore`)
5. [ ] Povezati GitHub remote (ručno ili kad bude `gh`)
6. [ ] Napraviti `poglavlja/` i fajlove po poglavljima
7. [ ] Pisati poglavlje po poglavlje (predlog: 2 → 3 → 8 → 4 → 5 → 7 → 1 → 6)
8. [ ] Proći deduplikaciju među poglavljima
9. [ ] (opciono) Build (Quarto / mdBook)

---

## Otvorena pitanja

- [ ] Da li poglavlje 6 ostaje, postaje dodatak, ili se briše?
- [ ] Lista varijanti u `sadrzaj.md` — potvrditi / izbaciti (posebno EBSB i Scott’s locked)
- [ ] Da li greške (8) ostaju na kraju, ili idu odmah posle klasičnog bulina?
- [ ] Jezik termina u tekstu: prioritet srpski, engleski u zagradi — potvrditi
- [ ] Da li knjiga ima i štampani PDF kao cilj od prvog dana?

---

## Status

| Stavka | Stanje |
|--------|--------|
| README | urađeno |
| Sadržaj (mapa) | v1.1 — poglavlje 4 (Varijante) dopunjeno |
| Plan | v1.1 |
| Tekstovi poglavlja | nisu počeli |
| Git (lokalno) | inicijalizovan |
| GitHub | nije povezano (`gh` nije dostupan u okruženju) |

---

## Beleške / izmene

- 2026-07-15 — Kreiran projekat; dogovorena tehnologija i okvirni sadržaj.
- 2026-07-15 — `git init`, `.gitignore`; radna lista varijanti u `sadrzaj.md`.
