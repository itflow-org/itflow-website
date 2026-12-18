# itflow-website

The itflow.org website. Plain PHP, no build step, no database: drop the files on any PHP 8 host.

Nothing is loaded from other sites. The Inter font and Font Awesome 6.5.2 are served from `assets/`, so pages work behind strict content policies and send visitors' addresses to no one.

## Editing content

Everything you'd change lives in **`config.php`**, top to bottom in page order:

| To change | Edit |
|---|---|
| Turn whole sections on or off | `$sections` |
| Site name, title, links to the demo, install guide, docs, forum, GitHub, Docker image | `$site` |
| Menu links | `$nav` |
| Top of the homepage: the "Free and open source" tag, heading, text, buttons, the hosting line, the dashboard screenshot, the four facts on the blue band | `$hero` |
| "Everything an MSP runs on" - the feature cards (icon, title, a sentence or two each) | `$features` |
| "ITFlow in action" - the six steps and their screenshots | `$tour` |
| "Get started" - host it yourself, hosted ITFlow, the demo | `$start` |
| Sponsors, longest-standing first: `'tier'` is how each shows - `'premier'` (Premier Sponsor) a large tile with their logo, `'company'` (Sponsor) a smaller logo tile (logo files go in `assets/img/sponsors/`, with an optional `'logo_hover'` in colour for hovering, for a logo cut out to show in one tone), no tier (a Supporter) their name; `'since' => 'YYYY-MM'` when each started | `$sponsors` |
| Sponsors section text, the three headings, the anonymous sponsors' line (`'anonymous'`) and the "Your logo here" tile (`'join'`) | `$sponsors_section` |
| About timeline | `$timeline` (oldest first) |
| Core team | `$team` (photos go in `assets/img/team/`) |
| Footer text, social buttons, link columns | `$footer` |
| Hosting prices, regions, the itflow.app domain and the fallback time zone | `$hosting` |
| Sponsorship tiers: name, price, icon, perks, the tier each one builds on, how its sponsors show on itflow.org (`'show'` - `'name'`, `'logo'` or `'large'`) and `'whitelabel'` for a white-label key | `$sponsor_tiers` |
| Sign-up recipients and required fields | `$signup` |
| Mail server | `$mail` |

Prices are only ever in `$hosting` and `$sponsor_tiers` - the hosting line under the top buttons, the hosted card and the sign-up form all read them from there. In hosting text, `{price}`, `{included}` and `{seat}` become the base price, the agents included and the price per extra agent. An agent is anyone who signs in to ITFlow, whatever their role - the same count as the seat limit on the instance.

Icons are [Font Awesome 6 free](https://fontawesome.com/search?o=r&m=free) class names, e.g. `fas fa-rocket` or `fab fa-github`. Add, remove or reorder feature cards freely - the grid fills four across on a wide screen.

### The logo

`logoHtml()` in `includes/bootstrap.php` draws the logo the way ITFlow's own sign-in page does: the Font Awesome paper plane and a bold "IT" in ITFlow blue (#0d6efd), then "Flow" in light white. It sits on the dark top bar and footer, so it reads exactly as in the app. It is text and an icon, so it stays sharp at any size and needs no image file. `assets/img/favicon.svg` is the same paper plane.

### Section switches

`$sections` turns each part of the site on or off. Switching a section off hides it everywhere it appears: the homepage section, its menu link, its buttons, and its part of the sign-up form.

| Switch | Controls |
|---|---|
| `features`, `tour`, `about`, `team` | The homepage sections of the same name |
| `start` | "Get started", its menu link (Hosting) and the "Get started" button at the top. With it off, the hosting line at the top goes straight to the sign-up |
| `hosting` | The hosted card in "Get started", the hosting line under the top buttons, and hosting on the sign-up form |
| `sponsors` | The sponsor logo wall and its menu link |
| `sponsorship` | Sponsorship tiers on the homepage and on the sign-up form |
| `signup` | The sign-up page itself. Off (or with both `hosting` and `sponsorship` off), `signup.php` shows "Sign-ups are closed" and nothing links to it |

### Required fields

`$signup['required']` lists which sign-up fields a customer must fill in: any of `address`, `city`, `state`, `postal`, `country`, `title`, `phone` (phone *or* mobile). Company name and the primary contact's name and email are always required. The form marks required fields with a red asterisk, checks them in the browser, and checks them again on the server.

### Time zone

The form doesn't ask for a time zone. The visitor's browser says which one they're in, and their ITFlow is set up in it. When the browser doesn't say, `$hosting['default_timezone']` is used instead. The sign-up email says which it was, and the customer can change it in ITFlow's settings afterwards.

### Links that preselect the sign-up

- `signup.php?want=hosting` ticks hosted ITFlow
- `signup.php?want=hosting&seats=7` also fills in 7 agents (kept between the included number and `max_seats`)
- `signup.php?want=sponsor` ticks sponsorship
- `signup.php?want=sponsor&tier=premier` ticks sponsorship and that tier (any key in `$sponsor_tiers`)

To share, `sponsor.php` is the short link to sponsoring (`sponsor.php?tier=premier` picks a tier too): it goes to the sign-up with sponsorship ticked while it's open, and otherwise to where the "Your logo here" tile points. `hosting.php`, the sign-up's old address, still works - it sends visitors on to `signup.php` with their `?want=` and the rest.

On the form, any sponsor can choose to sponsor anonymously - no name, logo or website on itflow.org, everything else in their tier the same - and give as many forum usernames as they like for the forum hearts.

## Screenshots

Every screenshot is a set of WebP files in `assets/img/shots/`, named for what it shows:

- `NAME-light-1280.webp`, `NAME-light-2160.webp` - what most visitors see
- `NAME-dark-1280.webp`, `NAME-dark-2160.webp` - shown instead to visitors whose device is in dark mode (the whole site follows dark mode too)
- `NAME-1280.webp`, `NAME-2160.webp` - for something with one look only (the client portal)
- `NAME.webp`, or `NAME-light.webp` and `NAME-dark.webp` - one file each, for the phone screenshots

Phones download the 1280 file, sharp screens the 2160 one. Config entries name the set (`'shot' => 'tickets'`); a set whose files are missing is simply left out.

They were taken from ITFlow's own demo data (Maintenance > Starter Content), with the company renamed "Summit Ridge IT", at 1440 x 900 and 150% zoom.

To replace one, take new PNGs named `NAME-light.png` and `NAME-dark.png` into a folder and run:

```
python3 tools/webp.py that-folder
```

It writes both widths into `assets/img/shots/` and trims the scrollbar off the edge. It needs Python 3 and Pillow.

`assets/img/og.png` is the picture shown when a link to the site is shared (1200 x 630). It mentions the $60 price, so make it again if that changes, or if the headline does: `tools/og.html` is its source - open it on the site in a 1200 x 630 browser window and save a screenshot over `og.png`.

## Sign-ups as tickets in ITFlow

The form can put each sign-up into our ITFlow - as a ticket to work through, through ITFlow's API. Without it, every sign-up is emailed (see Mail). In that ITFlow:

1. Make a role with **Modify** on **Clients** and on **Support**, an agent with that role for the website, and an API key for that agent in Admin > Users > API Keys.
2. Import `tools/itflow-ticket-templates.json` in Admin > Templates > Tickets and `tools/itflow-canned-responses.json` in Admin > Templates > Canned Responses (each under the arrow beside its New button). They bring the **Onboard Hosting** and **Onboard Sponsor** ticket categories with them. Set who each template goes to - a file doesn't carry that. To bring in a newer copy of the files, import them again with "Replace it with the file's" - each template keeps its id, who it goes to and its tickets, and each canned response how often it has been used.
3. Put the address, the key and the two templates' ids (the number in each template's address) into `config.local.php`:

```php
$signup['itflow_url']       = 'https://billing.example.com';
$signup['itflow_api_key']   = 'the key';
$signup['ticket_templates'] = ['hosting' => 12, 'sponsor' => 13];
```

Each sign-up then:

- **Makes the company a lead**, with its address and its primary, billing and technical contacts - or, when the primary contact's email is already a contact there, goes on that client.
- **Opens a ticket for each thing asked for** - hosted ITFlow, a sponsorship - raised from its template: its category, its tasks (the steps from confirming it to handing it over, the ones for their answers), who it goes to and its priority, with the template's fill-ins answered from the form (Hostname, Agents, Region, Tier...). The canned responses for its category are offered on it, filled in from those answers.
- **Puts their own note** from the form on each ticket as an internal note, so it isn't sent back out by email.

ITFlow tells people as it does for any new ticket: the contact gets its Ticket Created email (when ticket emails to clients are on) and replies to it to add anything, and the new-ticket address and the template's agent hear about it - unless it is invoiced (below). The thank-you page says what happens next and links to each ticket. A copy still goes to `$signup['notify_to']` with the ticket numbers in its subject - set `$signup['ticket_email'] = false` once ITFlow's own notices are enough.

With no template set (`0`), the ticket is a plain one with the sign-up in it. Whatever can't be opened or invoiced - ITFlow down, a wrong key, template or product - is emailed as before, saying what went wrong, so no sign-up is lost. The same form sent twice opens nothing more: what a sign-up opened is kept for a day in the system's temp folder.

### Invoiced as they sign up

Map the ITFlow products each thing is billed with, and each sign-up is invoiced there too. Give the key's role **Modify** on **Sales** as well, and add to `config.local.php` the products' ids (the number in each product's address in Billing > Products):

```php
$signup['itflow_products'] = ['hosting' => 23, 'seat' => 24, 'supporter' => 25, 'company' => 26, 'premier' => 27];
```

`hosting` is the instance with its included agents, `seat` each agent past those, and one for each tier in `$sponsor_tiers` by its key. Then each sign-up also:

- **Invites** the primary contact - and the billing contact, when that's someone else - to the client portal, where they find their invoices, can save a card for the months ahead, and follow their requests.
- **Makes a monthly recurring invoice** for each thing asked for, from its products - the agents past those included as a second line, a Premier Sponsor's chosen amount as its price - and **its first invoice straight away**, emailed to them.
- **Ties each ticket to its first invoice, On Hold.** Only your team hears about the ticket; the customer has the invoice's email and the portal invite.
- Ends on a thank-you page with a **Pay** button for each invoice.

Once an invoice is paid in full - by card from its email or the portal, or a payment recorded by hand - ITFlow opens its ticket again with a note that it was paid and tells its agent, and the lead becomes a client. The work starts from there.

The prices on this site then come from those products, kept for 10 minutes - change a price in ITFlow and the site follows. With a product left at `0`, that thing is not invoiced: its ticket opens as before, for you to invoice by hand.

### Sign-ups that only come by email

Without the API, or when it couldn't open a ticket, a sign-up only comes by email - nothing is in ITFlow yet. Make the company a lead (Clients > New Client, Lead on) with its address and primary contact from the email, then raise its ticket on it from the same template, with **Came in: Email**. Its first tasks are what the site would have done - the billing and technical contacts, the recurring invoice with Invoice Now, the portal invites - then a welcome saying the invoice is on its way (*Hosting: Welcome, invoice on its way*, *Sponsor: Welcome, invoice on its way*). Once the first invoice is paid, take the ticket off hold yourself - only a ticket the site opened is tied to its invoice - and the rest of its tasks are the same. The site answers **Came in: Website** on the ones it opens.

### After sign-up

The same files hold templates for what comes after onboarding, raised by hand from New Ticket on the customer's client, in the **Hosting** and **Sponsorship** categories they make. Each one's canned responses are offered on its tickets, and its tasks follow the Terms of Use: 14 days overdue, 30 days to removal, a new white-label key each year - change one of those in `terms.php` and change the templates and canned responses that say it too.

| Template | For |
|---|---|
| Hosted ITFlow - change agents | More or fewer agents: the seat limit and the recurring invoice |
| Hosted ITFlow - overdue | A reminder, suspending it at 14 days overdue, and turning it back on once paid |
| Hosted ITFlow - cancellation | Running to the end of the paid month, read-only for 30 days to take a backup, then deleted |
| Hosted ITFlow - move in | Someone who runs their own ITFlow: a new instance with their backup restored over it |
| Hosted ITFlow - new address | Moving to their own domain or onto itflow.app, keeping the old address for a month |
| Hosted ITFlow - restore a backup | Putting it back to a nightly backup when they ask us to |
| Sponsorship - change tier | Up or down a tier: the invoice, the website, their logo, white-label key and meetings |
| Sponsorship - ending | Their perks to the end of the paid month, then off the website and forum |
| Sponsorship - white-label key renewal | A new key each year - a yearly recurring ticket for each sponsor with white label, set up from their onboarding ticket |
| Sponsorship - overdue | A reminder, their name or logo off at 14 days overdue, and back once paid |


## Mail

The sign-up form emails each request to `$signup['notify_to']` through PHPMailer 7.1.1 (`libs/PHPMailer/`) - all of them, or those that didn't go into ITFlow (and a copy of those that went in as tickets, while `ticket_email` is on). It stores nothing else. SMTP is the default; set `'transport' => 'mail'` to use the server's own `mail()`. `$mail['timeout']` caps how long a slow mail server can hold the page.

Bots are kept out by a hidden field and a signed timestamp: a form sent within four seconds of loading, or more than a day later, or with a forged signature, comes back to send again with everything typed kept. It used to look sent and send nothing, and people got that too - autofill filling the hidden field, or a page opened the day before. The sign-up page is sent with `Cache-Control: no-store`, so no browser, proxy or CDN keeps a copy. A box above the button also asks for our project name, shown as `IT****`: a person types it and bots don't. A wrong answer comes back to fix like any other field, and nothing is sent or made in ITFlow. Case, spaces and dashes don't matter. The word is `$signup['check_word']` - set it to `''` to take the box away.

Every form sent is a line in `$signup['log_file']` - by default `signups.log` in the folder above the site's, where the web can't read it: when, what came of it (into ITFlow, emailed, or sent back and why), what was asked for, the company and primary contact, and the IP address and browser it came from. Someone sent back can be followed up from there, and it shows whether people reach the form at all. Set it to `''` for PHP's error log instead.

## Secrets

Keep the real form secret and mail password out of git, in `config.local.php` next to `config.php` - `.gitignore` already excludes it. Copy `config.local.example.php` to start it: the secrets are at the top, and below them, commented out, every setting a server usually changes - the mail server, who gets sign-ups and the fields they need, the section switches, the site's own address (for a staging copy) and the hosting prices used while no ITFlow products are set. config.php reads it last, so anything set there wins, on that server only.

```php
<?php
$signup['form_secret']   = 'a-long-random-string';          // required - openssl rand -hex 32
$mail['password']        = 'smtp-password';
$signup['itflow_url']     = 'https://billing.example.com';  // optional - see "Sign-ups as tickets in ITFlow"
$signup['itflow_api_key'] = 'from Admin > Users > API Keys';
```

The form secret has to be set: config.php's own is public, so with it the bot check keeps nobody out.

## Adding a page

```php
<?php
require_once __DIR__ . '/includes/bootstrap.php';
$page_title = 'Page title - ITFlow';
require __DIR__ . '/includes/header.php';
?>
<section class="wrap page-head">
    <h1>Page title</h1>
</section>
<section class="wrap prose">
    <p>The page's text. Headings, paragraphs and lists inside .prose are styled for reading.</p>
</section>
<?php
require __DIR__ . '/includes/footer.php';
```

`terms.php`, the Terms of Use, is built this way. The details that are a business decision - who "we" are, the contact address, the governing law, the date it last changed and the days it gives (overdue, removal and notice) - are in `$terms` at its top; change `'updated'` whenever the terms change.

## Before you upload

1. **Delete `index.html` on the server** if it is still there - many servers serve `index.html` ahead of `index.php`.
2. **Create `config.local.php`** from `config.local.example.php`, with the real form secret and mail password.
3. **Check the settings at the top of `terms.php`.**
4. The old `assets/img/itflow.gif` and any old logo images are no longer used; the logo is drawn from text and the screenshots replace the animation.

## Files

| Path | What it is |
|---|---|
| `config.php` | All content and settings |
| `index.php` | The homepage - shows the parts in `includes/home/` that are switched on |
| `signup.php` | The hosted ITFlow and sponsorship sign-up, and the Pay step after it |
| `sponsor.php` | The short link to sponsoring - on to the sign-up, or to the "Your logo here" tile's address while sign-ups are closed |
| `hosting.php` | The sign-up's old address - sends visitors on to `signup.php` |
| `terms.php` | The Terms of Use - the website, the demo, hosted ITFlow and sponsorships |
| `includes/bootstrap.php` | Loads the config; small helpers (`e()`, `money()`, `shot()`, `logoHtml()`, `sectionOn()` ...) |
| `includes/header.php`, `includes/footer.php` | The top and bottom of every page |
| `includes/home/*.php` | Each homepage section |
| `includes/mailer.php` | Sending mail with PHPMailer |
| `includes/itflow_tickets.php` | Sign-ups as tickets in ITFlow through its API: the lead and its contacts, a ticket for each from its template, the note |
| `assets/css/site.css` | All the styles, light and dark |
| `assets/js/site.js` | The phone menu and "ITFlow in action" |
| `assets/fonts/` | Inter (SIL Open Font License, `OFL.txt`) |
| `assets/vendor/fontawesome/` | Font Awesome Free 6.5.2 (its licence in `LICENSE.txt`) |
| `libs/PHPMailer/` | PHPMailer 7.1.1 (LGPL 2.1) |
| `tools/webp.py` | Turns new screenshots into the site's files |
| `tools/og.html` | The source of the share picture, `assets/img/og.png` |
| `tools/itflow-ticket-templates.json`, `tools/itflow-canned-responses.json` | The ticket templates and canned responses to import into our ITFlow - see "Sign-ups as tickets in ITFlow" and "After sign-up" |
