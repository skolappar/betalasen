# Betala sen? – vad kostar det egentligen

Betala sen? – vad kostar det egentligen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://betalasen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/betalasen

> Räkna ut vad betala sen, delbetalning och minsta belopp egentligen kostar – gör en budget, se skulden växa och lär dig vad en betalningsanmärkning är.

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

Räkna ut vad betala sen, delbetalning och minsta belopp egentligen kostar – gör en budget, se skulden växa och lär dig vad en betalningsanmärkning är.

![Betala sen? – vad kostar det egentligen](https://www.skolappar.org/images/bcd619cc3045d747aab9a2186c7c8361.png)

**Spela:** https://betalasen.skolappar.org · **På Skolappar:** [skolappar.org/app/betalasen](https://www.skolappar.org/app/betalasen) · öppen källkod (MIT)

## Om appen

I en påhittad kassa väljer eleven hur hen betalar för en hoodie, en mobil eller en konsertbiljett. Kvittot visar avgifter, ränta och hur många procent dyrare köpet blir – också när man glömmer att betala. Eleven gör en månadsbudget med veckopeng, sommarjobb och abonnemang, ser hur en kortskuld växer med ränta på ränta när man bara betalar minsta beloppet och lägger stegen från påminnelse till betalningsanmärkning i rätt ordning. Till sist jämför eleven tre sätt att köpa samma sak. Appen tränar procent och förändringsfaktor i privatekonomi.

## Läroplanen

Betala sen? följer Lgr22 och tränar det här centrala innehållet:

- **Hem- och konsumentkunskap, åk 7–9 – Privatekonomi och konsumtion:** Ungas privatekonomi. Konsumtion och ekonomisk planering, däribland att göra en budget. (HKK.7-9.2.1)
- **Hem- och konsumentkunskap, åk 7–9 – Privatekonomi och konsumtion:** Att handla på kredit, teckna abonnemang samt låna och spara pengar. (HKK.7-9.2.2)
- **Matematik, åk 7–9 – Samband och förändring:** Procent och förändringsfaktor för att uttrycka förändring samt beräkningar med procent i vardagliga situationer och inom olika ämnesområden. (MA.7-9.5.3)
- **Matematik, åk 7–9 – Problemlösning:** Enkla matematiska modeller och hur de kan användas i olika situationer. (MA.7-9.6.3)
- **Samhällskunskap, åk 7–9 – Samhällsresurser och fördelning:** Hur hushållens, företagens, bankernas och det offentligas ekonomi hänger samman. Orsaker till förändringar i samhällsekonomin och vilka effekter de kan få. (SH.7-9.2.1)

## Om Skolappar

Betala sen? är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Betala sen? körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Stations

Each station starts with a live model to try (and, in one, a prediction first), then a challenge of
5–6 generated tasks that climb from Nivå 1 to a Kluring. A first miss gives a hint (and, for typical
mistakes, a note on that mistake); a second miss shows the worked solution and the task comes back at the
end with new numbers. Only right-on-the-first-try counts for the stars. Each result ends with
"Det här kan du nu".

1. **Kassan** – an invented checkout: a hoodie, a phone or a concert ticket; pay now, invoice in 30 days,
   split in 3 or 12-month instalments; on time, one reminder or forgotten completely. The receipt shows
   fees, interest, the total and how many per cent more it costs.
2. **Månadsbudgeten** – sliders for veckopeng (×52/12), extra jobs and a summer job spread over 12 months
   against subscriptions, mobile plan, food, clothes and saving; a stacked bar and what is left.
3. **Skulden som växer** – predict first how long the minimum payment (3 %, at least 100 kr) takes, then a
   model with debt, monthly rate and payment; a chart of a fixed payment against the minimum payment.
4. **Kreditkollen** – order the chain from a missed due date to a betalningsanmärkning (drag or arrow
   buttons), then five true/false statements about credit checks and records of non-payment.
5. **Planera köpet** – one purchase three ways (save first, instalments, invoice in 30 days) on a timeline,
   with the cost and when the thing is yours; ends with a discussion question.
6. **Slutkollen** – eight mixed questions from a bank of 25 (the starter's quiz).

## Facts used (Sweden)

Reminder fee at most 60 kr (only if agreed beforehand); collection fee (inkassokrav) at most 180 kr;
default interest is the reference rate + 8 percentage points unless agreed otherwise; for a private person
a betalningsanmärkning can be registered by a credit reference agency once Kronofogden has decided the debt
must be paid, and it stays three years; the person gets a copy when a credit check is made; under 18 no debt
without the guardian's consent; from 16 you decide over money you earned by your own work; the cost cap for
high-cost credit. Simplifications (also in the teacher view): interest is added once a month, instalments
are straight amortisation, default interest is not computed in kronor.

## Files

`app.js` content (models, task generators, task runner), `core.js` the starter's engine (unchanged),
`index.html`, `style.css` (starter) + `app.css` (this app), `icon.svg`, `manifest.webmanifest`,
`curriculum.json`, `card.png`. Play data via `window.skolappar?.event(...)`: `round_start`, `level`,
`hint`, `round_done`, `sound_off`. Nothing typed is stored; only stars and the sound setting in localStorage.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
