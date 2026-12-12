# Minusgradern

Minusgradern is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://minusgradern.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/minusgradern

> Negativa tal, bråk och decimaltal för högstadiet – utforska en modell, gissa först och räkna sedan allt svårare uppgifter.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Negativa tal, bråk och decimaltal för högstadiet – utforska en modell, gissa först och räkna sedan allt svårare uppgifter.

![Minusgradern](https://www.skolappar.org/images/ab58215e72ebe837efa6ae6204349cb3.png)

**Spela:** https://minusgradern.skolappar.org · **På Skolappar:** [skolappar.org/app/minusgradern](https://www.skolappar.org/app/minusgradern) · öppen källkod (MIT)

## Om appen

Fem stationer och en blandad utmaning för kapitlet Tal och räkning, gjord för åk 8: termometern och tallinjen, räkna med minus, bråk och blandad form, räkna med bråk, samt decimaltal och avrundning. Varje station börjar med en modell att utforska och en gissning, och har sedan sex uppgifter som klättrar från Nivå 1 (åk 7) till Kluring. Eleven svarar på en knappsats med minustecken, decimalkomma och bråk, eller väljer bland svar byggda på vanliga misstag. Fel svar får en förklaring av just det misstaget, ledtrådar finns i tre steg och missade uppgifter kommer tillbaka. Lgr22 matematik 7–9: MA.7-9.1.1, 1.4 och 1.5. Inga konton, ingen reklam.

## Läroplanen

Minusgradern följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Reella tal och deras egenskaper samt talens användning i matematiska situationer. (MA.7-9.1.1)
- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Matematiska lagar och regler samt deras användning vid beräkningar med tal i bråk-, decimal- och potensform. (MA.7-9.1.4)
- **Matematik, åk 7–9 – Taluppfattning och tals användning:** Metoder för beräkningar med tal i bråk- och decimalform vid överslagsräkning, huvudräkning och skriftlig beräkning. Användning av digitala verktyg vid beräkningar. (MA.7-9.1.5)

## Om Skolappar

Minusgradern är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Minusgradern körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Upplägg

Varje station börjar med en **modell att utforska** och en fråga där eleven gissar först. Ett räknat exempel finns
att öppna. Sedan kommer sex uppgifter som klättrar från **Nivå 1 (åk 7)** via Nivå 2 (åk 8) och Nivå 3 (åk 9) till
**Kluring**. Rätt på första försöket ger en nivå upp, två missar en nivå ned. Ledtrådar finns i tre steg
(knuff → metod → ett löst steg), en omgång utan ledtrådar ger en extra stjärna, missade uppgifter kommer tillbaka
som repetition, och fyra rätt i rad gör stationen "klar". Varje station slutar med "Det här kan du nu".

Uppgifterna skapas slumpmässigt och räknas med exakta bråk, så svar och förklaringar alltid stämmer. Eleven svarar
med en sifferknappsats med minustecken, decimalkomma, bråkstreck och blandad form – eller väljer bland svar där de
felaktiga bygger på vanliga misstag (lägga ihop nämnarna, −3 − 5 = 2, avrunda 2,449 i två steg till 2,5). Ett fel
svar får en förklaring av just det misstaget. Är värdet rätt men formen fel (11/4 när blandad form efterfrågas)
säger appen det utan att räkna det som fel. När uppgiften är klar ritas den i modellen.

## Stationer

1. **Tallinjen och termometern** – dra i en termometer, markera en temperatur och se skillnaden till en annan,
   delad vid 0. Läsa av tallinjen, jämföra, skillnad och förändring, mitt emellan, medeltemperatur och SMHI:s
   rekord (Kluring).
2. **Räkna med minus** – hopp på tallinjen för + och −, och "gånger" som upprepade hopp. Två tecken i rad,
   skulder, teckenreglerna för · och /, uttryck i flera steg, potenser med negativ bas och saknade tal.
3. **Bråk och blandad form** – staplar delade i bitar och samma tal på tallinjen, även negativt. Avläsa bråk,
   byta mellan bråkform och blandad form, förkorta och förlänga, jämföra, mitt emellan och saknade tal.
4. **Räkna med bråk** – två bråk som bitar: gemensam nämnare för + och −, en del av en del för ·, "hur många
   gånger ryms" för /. Blandad form, negativa bråk, problem i text och att ordna bråk.
5. **Decimaltal och avrundning** – en tallinje att zooma från heltal till tusendelar, där de två strecken och
   mitten mellan dem syns. Avrunda (även negativa tal), bråk ↔ decimal, avrunda bråk, jämföra och räkna med
   decimaltal, vilka tal som avrundas till ett givet tal.
6. **Blandad utmaning** – åtta uppgifter från alla stationer, från Nivå 2.

## Integritet

Inget konto, ingen reklam, inga uppgifter om barn. Stjärnor, nivåer och ljudval sparas bara i `localStorage`
(nycklar som börjar med `minusgradern:`). Den enda externa filen är Skolappars `kotten.js` (anonyma räkningar av
omgångar). Ingen talsyntes och inga ljudfiler; ljuden görs i webbläsaren.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
