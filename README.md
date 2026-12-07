# Přihořívá – strašidelný les

Mobilní webová hra. Celá hra je v souboru `index.html`. Nepotřebuje žádný framework, instalaci ani další soubory. Testovací hudbu vytváří prohlížeč.

## Nasazení přes GitHub a Cloudflare Pages

1. Rozbal ZIP a nahraj `index.html` a `README.md` do kořene repozitáře na GitHubu (ne do podsložky). Na GitHub nenahrávej samotný ZIP.
2. V Cloudflare otevři **Workers & Pages**, pokračuj do **Pages** a zvol import existujícího Git repozitáře. Vyber svůj repozitář.
3. Nastav produkční větev na `main` (nebo použij název své výchozí větve), **Framework preset** na `None`, **Build command** na `exit 0` a **Build output directory** na `.` (kořen repozitáře). Pokud je k dispozici zvláštní pole **Root directory**, nech ho prázdné.
4. Nasaď web a otevři přidělenou adresu `*.pages.dev` v telefonu. Další změny na produkční větvi spustí nové nasazení.

## Rychlý test bez GitHubu

U nového projektu v Cloudflare Pages můžeš místo napojení repozitáře zvolit **Direct Upload** / **Drag and drop your files** a nahrát celý ZIP přímo v dashboardu. Chceš-li automatická nasazení z GitHubu, použij rovnou postup výše.

## Ovládání

- Vyber si tuš černobílou nebo noční modř a stiskni **Vstoupit do lesa**. Tím se spustí i zvuk.
- Posouvej les tažením prstu do stran. Na počítači funguje myš i šipky. Když slyšíš víc nástrojů, jsi blíž. Hledej červené oči a ťukni na ně.
- Pokud hra na telefonu není plynulá, zkus v menu přepnout kvalitu na nízkou.

Na počítači si můžeš hru zkusit i tak, že rozbalený `index.html` otevřeš v prohlížeči.
