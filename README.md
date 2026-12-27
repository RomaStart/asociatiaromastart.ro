# asociatiaromastart.ro

Site-ul Asociației Roma Start. Site static (HTML + CSS), fără pas de build.

## Structura

- `index.html` – Acasă
- `despre-noi/`, `proiecte/`, `implica-te/`, `contact/`, `protectia-datelor/` – paginile site-ului
- `rs-act/index.html` – microsite-ul cu ghidul juridic integral (aici duce codul QR: nu schimbați adresa)
- `rs-act/RS-ACT-ghid-de-buzunar.pdf` – broșura de buzunar (PDF)
- `rs-act/modele/` – modelele de sesizare în format Word
- `assets/` – stiluri (`site.css` comun, `pagini.css` pentru paginile din afara ghidului), fonturi, logo-uri, imagini
- `assets/trei-d.js` – medalionul și obiectele 3D din pagini (three.js); dacă 3D-ul nu pornește, paginile rămân complete, cu sigla ca imagine
- `_schite/` – schițe care NU se publică (vezi `.assetsignore`)
- `sitemap.xml`, `robots.txt` – pentru motoarele de căutare

Meniul și subsolul se repetă în fiecare pagină. Dacă schimbați ceva în ele, schimbați peste tot.

## Proiectul RS-ACT+

Proiectul se prezintă doar pe pagina `rs-act/`, aprobată de finanțator. Celelalte pagini doar trimit acolo.
Blogul se adaugă când există primul articol: modelul este în `_schite/model-articol.html`.

## Cum se modifică

1. Editați fișierul dorit direct pe GitHub (iconița creion) sau încărcați o versiune nouă (Add file > Upload files).
2. Salvați cu „Commit changes”.
3. Cloudflare publică automat versiunea nouă în 1–2 minute.

## Găzduire

- Cloudflare > Workers & Pages > proiectul `asociatiaromastart`, legat de acest repository, branch-ul `main`.
- Configurarea publicării este în `wrangler.jsonc` și `.assetsignore`: nu ștergeți aceste fișiere.
- Domeniul este înregistrat la Romarg și folosește nameserverele Cloudflare
  (`abdullah.ns.cloudflare.com`, `dolly.ns.cloudflare.com`).
- Vizitele se văd în Cloudflare > Web analytics.

## Reguli de vizibilitate (proiectul ROVA)

Pe pagina `rs-act/` trebuie să rămână: sigla UE și sigla EVZ (sus), siglele Nevo Parudimos, ERGO Network și ROVA,
plus textul complet de finanțare și disclaimerul (jos). Orice modificare majoră a site-ului se trimite
pentru aprobare la granturi@nevoparudimos.ro cu minimum 10 zile înainte de publicare.
