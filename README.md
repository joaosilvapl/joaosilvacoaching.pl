# Joao Silva — Coaching Profile (GitHub Pages pack)

Business coaching profile page for Joao Silva: engineering leadership coaching,
IT career mentoring and Business English for IT. Bilingual EN/PL, single static
page, no backend needed.

## Files in this pack

| File | Purpose |
|---|---|
| `index.html` | The whole page (self-contained; photo inlined). Upload as-is. |
| `joao-silva.jpg` | Portrait used by social-share previews (`og:image`). Keep next to `index.html`. |
| `CNAME` | Tells GitHub Pages your custom domain. Currently `joaosilvacoaching.pl` — edit if you buy a different domain. |
| `.nojekyll` | Tells GitHub Pages to serve files exactly as uploaded. |
| `README.md` | This guide. |

## Publish on GitHub Pages (5 minutes)

1. On github.com (account **joaosilvapl**), create a new **public** repository,
   e.g. `joaosilva-coaching`.
2. Upload `index.html`, `joao-silva.jpg`, `CNAME` and `.nojekyll` to the
   repository root (Add file → Upload files).
3. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch = `main`,
   Folder = `/ (root)`. Save.
4. In the same Pages settings, set **Custom domain** to `joaosilvacoaching.pl`
   (after DNS below is in place), then tick **Enforce HTTPS** once the
   certificate is issued (can take up to an hour).
5. Open `https://joaosilvacoaching.pl` and test: EN/PL toggle, contact form (opens
   your email app), LinkedIn / Preply / Medium links.

No custom domain yet? The page also works immediately at
`https://joaosilvapl.github.io/joaosilva-coaching/` — just delete the `CNAME`
file until the domain is bought.

## DNS records (at home.pl, same as your other domains)

| Type | Host | Value | TTL |
|---|---|---|---|
| A | @ | 185.199.108.153 | 3600 |
| A | @ | 185.199.109.153 | 3600 |
| A | @ | 185.199.110.153 | 3600 |
| A | @ | 185.199.111.153 | 3600 |
| AAAA | @ | 2606:50c0:8000::153 | 3600 |
| AAAA | @ | 2606:50c0:8001::153 | 3600 |
| AAAA | @ | 2606:50c0:8002::153 | 3600 |
| AAAA | @ | 2606:50c0:8003::153 | 3600 |
| CNAME | www | joaosilvapl.github.io | 3600 |

Domain prices verified at home.pl on 19 Dec 2026 (gross, incl. VAT):

| Domain | Status | Year 1 | Renewal/yr |
|---|---|---|---|
| joaosilva.pl | available | 14.76 zł on your account* | 221.39 zł |
| silvacoaching.pl | available | 14.76 zł on your account* | 221.39 zł |
| **joaosilvacoaching.pl (chosen)** | available | 14.76 zł on your account* | 221.39 zł |
| joaosilvacoaching.com | available | 49.08 zł | 221.39 zł |
| joaosilva.coach | available | 429.27 zł | 650.67 zł |
| joaosilva.eu | taken | — | — |

\* The search card shows a 1.22 zł promo, but that tier covers only the
first five .pl domains and your account is past it — your two .pl purchases
on 19 Dec 2026 both charged 14.76 zł. Expect a single-domain checkout total
of about 16.61 zł gross (domain + service fee + VAT); confirm the exact
total in the cart before paying.

Renewal strategy: home.pl renews .pl at 221.39 zł/yr; OVH renews at
72.56 zł/yr with a free transfer. Buy at home.pl, transfer to OVH before
the first renewal. Three-year cost for joaosilvacoaching.pl: ~459 zł staying at
home.pl vs ~162 zł via OVH.

## Before you publish — 3 edits

1. **Domain note — already removed.** The preview version carried a private
   "domain shortlist" note; this pack's `index.html` has it stripped out and
   is publish-ready as-is.
2. **Set your prices.** Find "Current pricing shared on the intro call" and
   replace with real numbers when ready. Suggested starter pricing
   (Polish market: private sessions typically 250–500 zł):
   - Founding clients (first 5): 300 zł / session, 4-pack 1,000 zł
   - Regular: 400 zł / session, 4-pack 1,400 zł
   - Company-paid (B2B): 600 zł netto / session
3. **Check the CNAME domain** matches the domain you bought. If you chose a
   different domain, also replace `joaosilvacoaching.pl` in the meta / Open Graph /
   JSON-LD tags at the top of `index.html`.

## Contact form upgrade (optional)

The form currently opens the visitor's email app (mailto) — zero setup, works
on GitHub Pages. For a real form later: create a free form at formspree.io,
then point the form `action` to your Formspree endpoint. Muse can wire this
in for you.

## LinkedIn launch post — ready to paste

### English

> After years of leading engineering teams, hiring for R&D and holding the
> difficult conversations that come with delivery pressure, I'm opening a few
> coaching and mentoring spots for IT professionals.
>
> I help engineering managers and tech leads with their first 90 days,
> feedback conversations, stakeholder communication — and senior engineers
> with promotion paths, job changes and interview preparation. Sessions are
> 1:1, online, in Polish, English or Portuguese.
>
> First step is a free 20-minute intro call, no obligation:
> https://joaosilvacoaching.pl
>
> Founding-client rates apply to the first five clients. If you know someone
> stepping into a leadership role in tech, feel free to pass this on.

### Polski

> Po latach prowadzenia zespołów inżynierskich, rekrutacji do zespołów R&D
> i trudnych rozmów, które niesie presja delivery, otwieram kilka miejsc na
> coaching i mentoring dla specjalistów IT.
>
> Pomagam managerom inżynierii i tech leadom w pierwszych 90 dniach,
> rozmowach feedbackowych i komunikacji ze stakeholderami — a senior
> inżynierom w awansach, zmianach pracy i przygotowaniu do rozmów
> kwalifikacyjnych. Sesje 1:1 online, po polsku, angielsku lub portugalsku.
>
> Pierwszy krok to bezpłatna 20-minutowa rozmowa wstępna, bez zobowiązań:
> https://joaosilvacoaching.pl
>
> Dla pierwszych pięciu klientów obowiązują stawki founding. Jeśli znasz
> kogoś, kto wchodzi w rolę lidera w IT, przekaż mu proszę tę wiadomość.

## Facts used on the page (verified 19 Dec 2026)

- Email: joao.warszawa@gmail.com
- LinkedIn: https://www.linkedin.com/in/joao-silva-89a604/
- Preply: https://preply.com/en/tutor/9089831
- Medium: https://medium.com/@joao.warszawa
- Credentials wording is intentionally honest: coaching/mentoring based on
  leadership practice, formal certification path in preparation (ALK
  Koźmiński decision early 2027). Update the credentials box after enrolment.
