# Přihořívá – strašidelný les (v3)

Mobilní webová hra. Celá hra je v jediném souboru `index.html` a nepotřebuje žádný build, framework ani další soubory. Les, hudba i zvuky lesa vznikají přímo v prohlížeči.

## Co je nového ve verzi 3
- Les je kreslený tuší: stromy, smrky, břízy, kapradí, keře, pařezy a padlé kmeny se při načtení nakreslí tahy pera.
- Les je delší: 24 šířek obrazovky místo 14.
- Strašidlo je mnohem méně nápadné. Hlavní nápovědou je hudba.
- Občas se objeví pasoucí se srnka. Když se na ni díváš déle nebo na ni ťukneš, uteče.
- Přibyly tiché zvuky lesa: vítr, šumění listí, cvrčci, sova a praskání větviček. Vypnout je jde v menu.

## Nasazení přes GitHub a Cloudflare Pages
1. Nahraj `index.html` a `README.md` do kořene repozitáře na GitHubu (ne samotný ZIP).
2. V Cloudflare otevři Workers & Pages → Pages → Import an existing Git repository a vyber repozitář.
3. Nastav Framework preset na `None`, Build command na `exit 0` a Build output directory na `.`.
4. Po nasazení otevři adresu `*.pages.dev` v telefonu.

Když už máš projekt napojený na GitHub, stačí v repozitáři nahradit `index.html` novou verzí. Cloudflare pak nasadí změnu sám.

## Ovládání
- Swipuj do stran (na PC myš nebo šipky). Ťukni na červená očka. Tlačítko 🎨 přepíná styl, tlačítko ♪ zapne ladicí panel.
- Pokud hra na telefonu není plynulá, přepni v menu kvalitu na nízkou.
