# Update log

Every version of the website gets an entry here, a git tag `vX.XXX` and a GitHub release.

## 1.008 — 2026-12-22

The site's email addresses now use the Trust's own domain.

### Changed
- Every email link (footer, Contact, Donate, POSH, POCSO, Volunteer) now uses contact@vinyasvastha.org.

### Added
- Footer line "Found a problem with this website? Write to webmaster@vinyasvastha.org" (English and Hindi).

## 1.007 — 2026-12-18

The website is now a mirror of the Trust's main website, in English and Hindi.

### Changed
- All pages replaced by the Trust's new site: Home, About, Trustees, Programmes, Our Apps, Bookmark Brain, Gallery, News, Volunteers, Donate and Contact, each in English (`en/`) and Hindi (`hi/`).
- The old single pages (`about.html`, `contact.html`, the app pages and `style.css`) and the `images/` folder are removed; app details are now on **Our Apps**.

### How to test
- Open https://vinyasvastha.github.io: it opens the English home page; switch to हिन्दी from the menu.

## 1.004 — 2026-12-13

New app page: Bookmark Brain (coming soon), and the Divyangjan Calculator moving to the 2026 guidelines.

### Added
- **Bookmark Brain** page (`bookmark-brain.html`) with phone and computer screenshots in `images/bookmark-brain/`, menu and footer links, and a fifth card in Home's **Our Apps**.

### Changed
- Divyangjan Calculator (its page and Home): now says it is being updated to the 2026 assessment guidelines, and that until then calculations follow March 2024. Removed an incorrect 2018 date for the older notification.

### How to test
1. Open https://vinyasvastha.github.io: the menu shows Bookmark Brain and Home shows five app cards.
2. Open the Bookmark Brain page: four screenshots load.
3. Open the Divyangjan Calculator page: it mentions the 2026 update.

## 1.003 — 2026-11-05

New app page: Mandi Online, a crop marketplace for farmers.

### Added
- **Mandi Online** page (`mandi-online.html`): buy and sell grain and crops directly near you; highlights, features for buyers and sellers, every crop, app screenshots, who benefits, and a "Free for Farmers and Buyers" banner with Join Early Testing.
- App screenshots in `images/mandi-online/`.
- Mandi Online link in every page's menu and footer, and a fourth card in Home's **Our Apps**.

### Changed
- Home: the Science & Technology card now also names Mandi Online, and the Our Apps line reads "Digital tools built by Vinyasvastha Trust for citizens, doctors and farmers." Our Apps now shows its four cards in two rows.
- The same text is ready for the WordPress site (Home changes and a new Mandi Online page).

### How to test
1. Open https://vinyasvastha.github.io and check the menu shows Mandi Online.
2. On Home, check the Our Apps section shows four cards and "Learn more" opens the Mandi Online page.
3. On the Mandi Online page, scroll through the screenshots and press "Join Early Testing": it should open the Contact page.

## 1.002 — 2026-10-29

Home page: all three apps named in the Science & Technology card.

### Changed
- The Science & Technology focus card on Home now names every Trust app: Divyangjan Calculator, OPD Drug Directory (with sister app OPD Memory) and OPD Clinic Record. The same text is on the WordPress site.

### How to test
1. Open https://vinyasvastha.github.io and read the "Science & Technology" card under Our Core Focus Areas.

## 1.001 — 2026-10-29

Contact page, two new app pages, and the same text as the WordPress site.

### Added
- **Contact Us** page (`contact.html`): office, email and social cards; a message form that opens the visitor's email app with the message ready to send; Volunteer and CSR / Partnership sections; links to both Trust websites.
- **OPD Drug Directory** page (`opd-drug-directory.html`), including its sister app **OPD Memory**.
- **OPD Clinic Record** page (`opd-clinic-record.html`): offline daily OPD register, Excel and Google Drive features, free trial then licence.
- **Our Apps** section on the Home page with cards for all three apps.
- Contact, OPD Drug Directory and OPD Clinic Record links in every page's menu and footer.

### Changed
- Home, About and Divyangjan Calculator text now matches vinyasvastha.wordpress.com word for word (charter quote, Divyangjan card, focus-area text, button labels).
- "Volunteer", "Inquire" and "Contact" buttons now go to the Contact page instead of opening email directly.
- `style.css`: styles for the contact form, full-width soft sections and the closing banner.

### How to test
1. Open https://vinyasvastha.github.io and check the menu shows all seven links.
2. On Home, check the Our Apps cards open each app page.
3. On Contact Us, fill the form and press Submit: your email app should open with the message filled in.
4. Check the "WordPress Site ↗" link opens vinyasvastha.wordpress.com.
