# Joao Silva — Coaching Profile (GitHub Pages pack)

Business coaching profile page for Joao Silva: engineering leadership coaching,
IT career mentoring, conflict resolution & workplace mediation and Business
English for IT. Bilingual EN/PL, single static page, no backend needed.
Live at https://joaosilvacoaching.pl (/pl Polish, / English, Enforce HTTPS on)
since 20 Dec 2026. Free intro call: 30 minutes. Founding prices (first 5 clients):
300 zł / session, 4-pack 1,000 zł; regular 400 zł / 1,400 zł; B2B 600 zł netto.

## Files in this pack

| File | Purpose |
|---|---|
| `index.html` | The whole page. Upload as-is. |
| `joao-silva.jpg` | Hero portrait (NC profile photo, light blue shirt). Keep next to `index.html`. |
| `og-image.jpg` | Social-share image (1200×630) with the same photo. |
| `robots.txt`, `sitemap.xml` | SEO: crawler rules + sitemap with EN/PL hreflang. |
| `pl/index.html`, `en/index.html` | Language-URL stubs: /pl → Polish, /en → English. |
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

## Status (20 Dec 2026)

Published and verified live: founding prices on the page, practising-manager
positioning (no R&D/hiring references), conflict resolution & workplace
mediation service, free 30-minute intro call, NC profile photo in hero and share
image, /pl and /en language URLs, SEO meta + JSON-LD. The private domain
shortlist note from the preview build is stripped from `index.html`.

Still open: the page contact email is joao@joaosilvacoaching.pl until the
joao@joaosilvacoaching.pl mailbox finishes Gmail Send-as verification; then
swap it in `index.html` and re-upload. The booking buttons are mailto-only;
a Google Calendar appointment-schedule link for the free 30-minute intro call
is proposed but not yet added (needs availability windows).

## Contact form upgrade (optional)

The form currently opens the visitor's email app (mailto) — zero setup, works
on GitHub Pages. For a real form later: create a free form at formspree.io,
then point the form `action` to your Formspree endpoint. Muse can wire this
in for you.

## LinkedIn launch post — ready to paste

Revised 20 Dec 2026 (evening) to match the v4 site positioning: open to all
IT professionals, roles named explicitly, practising-manager wording,
conflict line included, free 30-minute intro call. These revised drafts still
need Joao's approval of the exact text before posting.

### English

> I'm a practising engineering manager. After years of leading engineering teams and holding the difficult conversations that come with delivery pressure, I'm opening a few coaching and mentoring spots for IT professionals.
>
> You don't need a leadership title to work with me. I help programmers, testers, UX designers, business analysts and software architects grow their influence, salary conversations and next step — and leads and managers with their first 90 days, feedback conversations, conflict handling and mediation, and stakeholder communication. Sessions are 1:1, online, in Polish, English or Portuguese.
>
> First step is a free 30-minute intro call, no obligation:
> https://joaosilvacoaching.pl
>
> Founding-client rates apply to the first five clients. If you know someone in IT at a crossroads — promotion, a change, or running low — feel free to pass this on.

### Polski

> Jestem aktywnym engineering managerem. Po latach prowadzenia zespołów inżynierskich i trudnych rozmów, które niesie presja delivery, otwieram kilka miejsc na coaching i mentoring dla specjalistów IT.
>
> Nie potrzebujesz tytułu lidera, żeby ze mną pracować. Pomagam programistom, testerom, projektantom UX, analitykom biznesowym i architektom oprogramowania budować wpływ, rozmowy o wynagrodzeniu i kolejny krok — a liderom i managerom w pierwszych 90 dniach, rozmowach feedbackowych, rozwiązywaniu konfliktów i mediacji oraz komunikacji ze stakeholderami. Sesje 1:1 online, po polsku, angielsku lub portugalsku.
>
> Pierwszy krok to bezpłatna 1-godzinna rozmowa wstępna, bez zobowiązań:
> https://joaosilvacoaching.pl
>
> Dla pierwszych pięciu klientów obowiązują stawki founding. Jeśli znasz kogoś z IT na rozdrożu — awans, zmiana albo kończąca się energia — przekaż mu proszę tę wiadomość.

## Facts used on the page (verified 20 Dec 2026)

- Email on page: joao@joaosilvacoaching.pl (swap to joao@joaosilvacoaching.pl
  after Gmail Send-as verification; mailbox itself works since 20 Dec 2026)
- LinkedIn: https://www.linkedin.com/in/joao-silva-89a604/
- Preply: https://preply.com/en/tutor/9089831
- Medium: https://medium.com/@joao.warszawa
- Credentials wording is intentionally honest: coaching/mentoring based on
  leadership practice, formal certification path in preparation (ALK
  Koźmiński decision early 2027). Update the credentials box after enrolment.
