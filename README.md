# profil

Den kanoniske offentlige profilen, det visuelle temaet, fargepalettene og
merkevareressursene for **Teknologipunktet AS**.

Dette repositoriet er kilden til sannhet for merkevarelaget som deles av
selskapets programvare. Det er først og fremst en referanse, ikke en pakke.
Selskapsprosjekter kan kopiere det de trenger; eksterne lesere bør behandle det
som referansen og spørre før de gjenbruker noe.

## Innhold

| Sti | Formål |
| --- | --- |
| [`PROFILE.md`](PROFILE.md) | Selskapsidentitet, offentlige fakta, språk og tone. |
| [`profile.json`](profile.json) | De samme offentlige faktaene som maskinlesbare data. |
| [`THEME.md`](THEME.md) | Det felles visuelle systemet og reglene for paletten. |
| [`tokens/tokens.json`](tokens/tokens.json) | Kanoniske verdier for palett, typografi, form og avstand. |
| [`tokens/theme.css`](tokens/theme.css) | Nettklare CSS-variabler med roller for lyst og mørkt tema. |
| [`assets/`](assets/README.md) | Logoer, ikoner, bilder og Roboto Mono-filene. |

## Slik bruker du det

- Les `PROFILE.md` før du skriver tekst for selskapet.
- Les `THEME.md` før du designer eller styler noe.
- Selskapsprosjekter kan kopiere ressurser fra `assets/`; behold mappenavnene,
  og ikke eksporter dem på nytt der de ligger.
- Bruk `tokens/tokens.json` for verdier, eller `tokens/theme.css` for
  egendefinerte CSS-egenskaper. Skriftfilene ligger i
  `assets/fonts/Roboto_Mono/`.

## Kanonisk, ikke en pakke

Applikasjoner kan sette sammen layoutene på ulike måter, men de må ikke finne
opp en ekstra aksentfarge, skrifttype eller palett. Produktspesifikke varianter
hører hjemme i produktets eget designdokument og må bevare den felles
identiteten intakt.

Det finnes med vilje ingen byggesteg, npm-/Go-pakke, forhåndsvisningsside eller
automatisk synkronisering ennå. Repositoriet er en referanse som fremtidig
verktøy kan bygge videre på.

## Offentlig repositorium

Dette repositoriet er offentlig. Legg aldri til påloggingsinformasjon,
hemmeligheter, kundedata, interne endepunkter, privat konfigurasjon eller noe
som ikke allerede er offentlig eller trygt å publisere. Alle kontaktopplysninger
og portrettet her er allerede publisert på `teknologipunktet.no`; se
[`assets/README.md`](assets/README.md) for opphav.

## Rettigheter

© Teknologipunktet AS. Alle rettigheter forbeholdt. Offentlig synlighet gir
ikke tillatelse til å gjenbruke merkevareressursene eller tekstene. Det gis
ingen gjenbrukslisens. Roboto Mono er lisensiert under SIL Open Font License
1.1; se [`assets/fonts/Roboto_Mono/OFL.txt`](assets/fonts/Roboto_Mono/OFL.txt).

## Opphav

Ressursene er byte-for-byte-kopier av filer som allerede brukes av selskapets
applikasjoner. Logoen er en 256×256 PNG; det finnes ennå ingen vektormaster.
Nettstedet og OMS har sine egne appspesifikke manifest og designdokumenter.
