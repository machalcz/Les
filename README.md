# Přihořívá – strašidelný les (v4)

Mobilní webová hra v jediném souboru `index.html`. Nepotřebuje žádný build ani další soubory.

## Novinky ve verzi 4
- **15 úrovní.** Úroveň stoupne po každých 3 chyceních. Na 15. úrovni je obtížnost maximální a dál se nemění.
- **Srnka** se objevuje ve vrstvách 2–5, tedy i úplně vpředu. Ve vzdálenějších vrstvách je menší. Jakmile ji zahlédneš, vyplaší se a uteče.
- **Sova (návnada)** sedí na větvi v některé ze vzdálenějších vrstev. Když se dostane do záběru a není schovaná za bližšími stromy, nebo když na ni ťukneš, otočí hlavu, ukáže oranžové oči, zahouká a zase se odvrátí.
- **Netopýr** občas proletí lesem.
- **Některé větve** se jemně pohupují ve větru.

## Úrovně (vybrané hodnoty)
| Úroveň | Čas na nalezení | Velikost oček | Sytost oček | Schovávání za kmen | Vzdálenější vrstva | Sovy |
|---|---|---|---|---|---|---|
| 1 | 7,0 s | 100 % | 70 % | – | – | 1 |
| 5 | 5,8 s | 89 % | 61 % | – | – | 1 |
| 6 | 5,5 s | 86 % | 59 % | 20 % | – | 1 |
| 7 | 5,2 s | 84 % | 57 % | 23 % | – | 2 |
| 10 | 4,3 s | 76 % | 51 % | 31 % | 25 % | 2 |
| 15 (max) | 2,8 s | 62 % | 40 % | 45 % | 45 % | 2 |

S úrovní také přibývá mrkání, strašidlo utíká dál a očka mohou být níž nebo výš nad zemí.

## Nasazení přes GitHub a Cloudflare Pages
1. Nahraj `index.html` a `README.md` do kořene repozitáře na GitHubu. Pokud už web běží, stačí nahradit `index.html`.
2. V Cloudflare Pages nastav Framework preset na `None`, Build command na `exit 0` a Build output directory na `.`.
