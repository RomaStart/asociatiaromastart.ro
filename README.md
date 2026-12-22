# asociatiaromastart.ro

Site-ul Asociației Roma Start. Site static (HTML + CSS), fără pas de build.

## Structura

- `index.html` – prima pagină (Acasă, Despre noi, Contact)
- `rs-act/index.html` – pagina proiectului RS-ACT+, cu ghidul juridic integral
- `rs-act/RS-ACT-ghid-de-buzunar.pdf` – broșura de buzunar (PDF)
- `rs-act/modele/` – modelele de sesizare în format Word
- `assets/` – stiluri (`site.css`), fonturi (Archivo, Unbounded), logo-uri și fotografii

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
