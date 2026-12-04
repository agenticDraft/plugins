Ceo plan. Proverio sam oba repoa, pa su detalji konkretni: stari sajt je na `gh-pages` grani demo repoa i ima 7 fajlova (`index.html`, `post-6` … `post-10`, `.nojekyll`). Fajlovi su samostalni, bez slika, i koriste samo relativne linkove (`../`, `post-N/`), pa se kopiraju bez izmena. U `plugins` repou `docs/` još ne postoji.

## Faza 1: Migracija sajta u `plugins`

1. Kopiram 7 fajlova sa `gh-pages` u `plugins/docs/`, bajt po bajt, sa istim putanjama (`docs/post-6/index.html` …), da se adrese mapiraju 1:1.
2. PR u `agenticDraft/plugins` (grana `docs-pages-site`).

   - `docs/` nije pod `plugins/`, pa ne treba version bump, tag ni `check-no-narrative`. To ću proveriti pokretanjem `check-plugin-versions.sh` pre PR-a.
3. **Ti:** merge, pa Settings → Pages → `main` / `/docs`.
4. Provera: `agenticdraft.github.io/plugins/` i svih 5 postova se otvaraju, a linkovi „nazad” rade.
5. Adresa `agenticdraft.github.io/plugins/`, postovi zadržavaju imena `post-6` … `post-10`
6. Arhitekturna stranica na `/how-it-works/`
7. Tri PR-a (migracija, arhitektura, početna) ili jedan veliki? Preporučujem tri, lakše se pregledaju.

## Faza 2: Preusmeravanja sa starog sajta

LinkedIn postovi linkuju na staru adresu, pa nijedan link ne sme da pukne.

1. Na `gh-pages` u demo repou svaki od 6 fajlova zamenjujem malom stranicom koja odmah prebacuje na novu adresu (meta refresh, `canonical` i vidljiv link za slučaj da preusmeravanje ne radi).
2. PR u `gh-pages`, **tek kada je Faza 1 živa**. Inače bi preusmeravanje vodilo na 404.

## Faza 3: Jedna spojena arhitekturna stranica

`docs/how-it-works/index.html`, na engleskom kao ostatak sajta, u istom tamnom stilu kao početna.

**Izvori:** Delivery Core Architecture, Agentic Delivery Core i `plugin-implement-ticket-flow.html`.

**Struktura:**

**Deo 1, Core (ne zavisi od platforme)**

1. *Šta je ovo i koji problem rešava*: kratko, iz Agentic Delivery Core.
2. *Kako se dizajn poklapa sa Anthropic preporukama*: tabela iz Delivery Core Architecture.
3. *Tri sloja*: skripte, contracts, driver, sa granicom determinizma i tačnim mestom gde je potreban model.
4. *Jedan run, korak po korak*: **novi dijagram**.
   - Kolone su 3 sloja plus pack-ovi.
   - Numerisani koraci odozgo nadole.
   - Pozadinske trake razdvajaju „jednom” (setup, kraj) od „po fazi” (glavna petlja).
   - **Ljubičasto = odlučuje model, tirkizno = deterministički kod.**
   - Grananje posle readiness-a (pravljenje grane) označeno posebno.
5. *Rečnik core-a*: 15 stage id-jeva, 4 uloge i njihove operacije, envelope, verdikti, `error_class`.
6. *Gate-ovi i terminalna stanja*: `delivered | blocked | failed`, šta svaki znači.
7. *Odbačene alternative*: shell petlja, liveness probe, drugi state fajl.

**Deo 2, Platform pack: primer `agentic-eds`**

- Jasna napomena: **EDS je jedan zamenljiv platform pack.** Core ima zatvorenu listu od 15 faza, a pack ih implementira ili odbija, nikad ne dodaje nove (D42). Sutra React ili Next.js pack može da veže iste faze na svoj način, bez izmene core-a.
- Dijagram rute sa 15 faza i uslovima `when:` (iz flow fajla, osvežen).
- Gate reviewer agent, conventions podagenti, budžeti izmena.

**Šta se izbacuje:** sve istorijsko i statusno (Redrawn, Absorbed, Where it stands, Extraction plan, Test plan, Verification, mapiranje starog toka, kartice „built on branch”).

**Šta se osvežava:** nazivi pack-ova (`eds` → `agentic-eds`…) i rezolucija preko registra umesto `..` putanja, prema `plugins/README.md`. Brojke (skripte, contracts) proveravam u repou na `main`, ne prepisujem iz artifakata.

Pre PR-a: jedan pregled renderovane stranice (desktop i telefon), pa PR u `plugins`.

## Faza 4: Ažuriranje početne stranice

1. `docs/index.html`: kartica **„How the delivery core works”** u praznom desnom delu, kako si označio. Kratak opis, link ka stranici iz Faze 3 i, opciono, umanjen prikaz novog dijagrama. Na telefonu ide ispod liste delova.
2. `plugins/README.md`: link „Short presentation” vodi na novu adresu, plus link ka „How it works”.
   - `plugins/README.md` nije unutar nekog plugin-a, ali proveravam da li `check-plugin-versions` to vidi drugačije.

## Faza 5: Čišćenje

1. Tri stara artifakta dobijaju traku na vrhu: „Zamenjeno ovom stranicom → link”. Ne brišem ih.
2. Demo repo `docs/agentic-core/` (`plugin-architecture-diagram.html`, `plugin-implement-ticket-flow.html`): zamena linkom ili brisanje. **Ovo prepuštam agentu sa codebase-om**, jer `check-status-claims.mjs` i `diagram-drift` čitaju te fajlove.
3. Done zapis po fazi (šta je urađeno i zašto) u opisu svakog PR-a, po pravilu demo repoa za projekat za učenje.
4. repo /Users/zoranmarkovic/github/agenticDraft/agentic-job-search updejtovati novi repo gde se prave github strane u plugins repou.
5. **Novi repo za sajt:** [github.com/agenticDraft/agentic-delivery-factory](https://github.com/agenticDraft/agentic-delivery-factory), naziv za prikaz „Agentic Delivery Factory”. Sajt (`index.html`, part-1 … part-5, arhitekturna stranica) ide tamo, a `plugins/docs/` se ne pravi. `plugins` repo ostaje samo za pluginove i njihov katalog.
6. **Adresa:** `agenticdraft.github.io/agentic-delivery-factory/`, umesto `agenticdraft.github.io/plugins/`. **Ti:** kreiraš repo, pa Settings → Pages → `main` (root ili `/docs`, po izboru); ja ne pravim repo ni ne menjam Pages podešavanja.
7. **Linkovi u `plugins`:** `plugins/README.md:5` i `plugins/agentic-core/README.md:3` menjaju `/plugins/` u `/agentic-delivery-factory/` tek kada je nova adresa živa. Do tada ostaju stari.

## Redosled i šta čeka tebe

```text
Faza 1 (PR) → ti: merge + uključi Pages → Faza 2 (PR) → Faza 3 (PR) → Faza 4 (PR) → Faza 5
```

Faze 1 i 3 mogu paralelno. Faza 3 je najveći posao.

**Odluke pre početka:**

1. Adresa `agenticdraft.github.io/plugins/`, postovi zadržavaju imena `post-6` … `post-10`. U redu?
2. Arhitekturna stranica na `/how-it-works/`?
3. Tri PR-a (migracija, arhitektura, početna) ili jedan veliki? Preporučujem tri, lakše se pregledaju.

Krećem sa Fazom 1 čim potvrdiš.
