# jekcms - Changelog

All notable changes to jekcms. This file is generated from a single
source of truth and mirrors the public changelog at https://jekcms.com/changelog

_Do not edit by hand - edit `marketing-includes/changelog-data.php`, then run_
_`php tools/gen-changelog-md.php` and commit._

---

## [3.40.8] - 2026-12-13  ·  _Patch_
**Headings Keep Their Place While Fonts Load**

### Fixed
- Each of the 70 fonts you can pick in the page and site design now comes with a stand-in sized to match it. Until the font arrives, text is drawn with that stand-in at the same width and line height, so a heading no longer gains or loses a line when the font loads and the sections below it stay in place.

---

## [3.40.7] - 2026-12-13  ·  _Patch_
**Lighter Template Photos on Phones**

### Improved
- Photos that come with page templates and site kits get an 800 px copy the first time a page shows them, and phones download that copy instead of the full-size file. A typical opening picture drops from about 200 KB to under 40 KB on a phone.

---

## [3.40.6] - 2026-12-13  ·  _Patch_
**Readable Text on Every Brand Colour, Faster First Screen**

### Fixed
- The first three pictures of a page's first section load right away. In sliders that show the next slide beside the current one, that picture used to wait, and phones measured a slower page.
- Buttons in dark and photo sections with the vivid accent setting pick black or white text from the button colour's real brightness, so mid-tone brand colours such as blue and purple get readable text.
- In a header with the brand colour as background, secondary texts use the full text colour instead of a faded one, and the current menu item in the slash menu style keeps its accent hue but is darkened on light headers and lightened on dark ones until it is easy to read.
- The fold-away menu that tucks its items beside the current page while you scroll hides them with a short fade instead of leaving them half transparent.
- Footer designs with a brand-coloured panel (card grid, split panel, tiered) show their small heading and text at full strength, and step numbers and required-field marks in the footer lean more toward the text colour.
- Case study tabs fade only the client logos, not the tab names, and the dark product screen and sticky features designs use a lighter grey for notes.
- Status tags in product screen drawings are a shade darker and easy to read on their tinted background.
- The wide hotspot picture fills its frame without being stretched.
- On phones the step markers under a slider are at least 24 px wide, and one-link lines in the footer text are 24 px tall, so they are easy to tap.
- The day buttons of the schedule block are announced as a group of options instead of tabs.

---

## [3.40.5] - 2026-12-13  ·  _Patch_
**First Section Shows at Once, Readable Button Text, Bigger Slider Dots**

### Fixed
- The first section of a page no longer waits for its entrance animation: its heading and text are on screen as soon as the page opens, and its background picture loads first. Phones show the main content sooner, and PageSpeed measures a faster page. Sections further down still animate as you scroll.
- The text on brand-coloured buttons in the header and footer is chosen from the colour's real brightness, so it stays readable on every brand colour (at least 4.5:1). Before, some mid-tone colours such as teal, orange and light purple got white text that was hard to read.
- Slider dots and line indicators have a 24 px touch area while keeping their look, so they are easier to tap on phones.
- The grey labels and the green, orange and red status tags in product screen drawings are darker and easy to read on white.
- Headings inside the Values, Menu list and Columns blocks follow the page outline (under the section heading), so screen readers announce them in the right order.
- The giant site name in the Wordmark footer is drawn as decoration, so screen readers skip it and accessibility checks no longer count it as low-contrast text.
- The sticky features block no longer marks its items as tabs, which screen readers expected inside a tab list.

---

## [3.40.4] - 2026-12-13  ·  _Patch_
**Home Link in Every Language, Post List Fits on Laptop Screens**

### Fixed
- On a multilingual site, a menu item that points to the page chosen as the homepage now opens the homepage of the visitor's language (/ or /en). Before, it opened the page's own address, such as /en/home, and only reached the homepage through a redirect.
- A custom menu item that links to the site's own home address (as ready sites set up their Home item) now opens the English homepage on English pages instead of the Turkish one.
- The post list in the panel fits on 1280 and 1366 px screens without sideways scrolling: the time sits under the date, and table cells are a little narrower on screens up to 1400 px.

---

## [3.40.3] - 2026-12-12  ·  _Patch_
**Customer Quotes on the Ring: Progress Arc, Centred Heading, Pause Button**

### Fixed
- In the customer quotes design where people sit on a ring around the quote, the progress arc around the active person was squeezed and sat off centre, so it looked like a second outline under the picture. The arc is now a full circle around the picture and starts at the top.
- The section heading of this design is centred above the ring unless left or right alignment is chosen, and the ring keeps a clear distance from the heading.
- The pause button sits inside the ring under the quote instead of the lower right corner.

---

## [3.40.2] - 2026-12-11  ·  _Patch_
**Globe Switcher at Every Desktop Width, Most Read Box on Newer Databases**

### Fixed
- The 3.40.1 fix for the header layout with the logo in the middle only applied on screens up to 1240 px wide, so on wider screens the menu still folded into the menu button when a second language was on. The globe icon switcher now applies at every width.
- On servers whose database gives new tables a different text sorting rule than older tables, the most read post figures on the dashboard could stay empty and an error was written to the database log. The query now works with both rules.

---

## [3.40.1] - 2026-12-11  ·  _Patch_
**Language Switcher Fits the Split Header, Licence Messages in the Panel Language**

### Fixed
- In the header layout with the logo in the middle, turning on a second language could push the menu out of the bar on desktop, so the menu button appeared instead of the menu. The language switcher now shows as a globe icon in this layout and the menu stays in place.
- When a menu does not fit this layout on desktop and folds into the menu button, the logo stays on the left and the buttons on the right; before, they gathered on the left half of the bar.
- Four licence refusals from the licence server (domain registered with another licence, invalid key format, key not found, developer licence outside localhost) are shown in the panel language with a next step.

---

## [3.40.0] - 2026-12-11  ·  _Minor_
**Multilingual Sites: Every Language at Its Own Address**

### Added
- A site can now be published in more than one language. The default language stays at the addresses it has today; each added language lives under its own prefix such as /en. Nothing changes on a site that stays in one language.
- New Languages screen: add a language in three steps, keep it visible only to you while you prepare it, publish it when it is ready, hide it again, change the default language or remove a language. Translations of posts, pages, categories, tags and menus are linked to their originals; each language has its own addresses, and the same address can be used in two languages.
- The post editor and the post, page, category and tag lists show which translations exist and which are missing, and open a translation with one click. Content that has no translation is not shown in that language.
- The page builder has a language bar: the translation keeps the layout and design of the original page, and fields that are not translated yet or whose original changed afterwards are marked.
- Adding a language to a business ready site or a one-page site brings its pages, sample posts, legal pages and menu in that language from the site's own texts.
- Translation with AI: posts, pages, categories, tags, menus and interface texts can be translated with the AI provider connected to the site. AI translations always open as drafts for review, and a glossary keeps brand names and chosen terms unchanged.
- Site name, tagline, header and footer texts, form labels and the theme's interface texts can be translated per language on the Languages screen.
- Visitors switch language from the header; on classic themes a slim language bar appears at the top of the page. The switcher opens the translation of the page being viewed.
- For search engines each language gets hreflang links with x-default, its own canonical address, its own sitemap, its own RSS feed and its own llms.txt.
- REST API and MCP: language list, translations of a post, creating a translation and AI translation jobs. Webhook payloads carry the language and the translation group.
- When an email cannot be sent, the panel now shows a notice with the reason.

### Changed
- The free edition publishes in one language; adding languages comes with the paid plans.
- The publish quality check no longer treats a translation as a copy of its original.
- The update rebuilds the posts table once. Posts that share the exact same publish time may change places with each other in lists.

### Fixed
- On some ready sites the "Topics" section on the posts page showed too few posts. The section now uses its intended layout, and existing sites repair themselves once.

---

## [3.39.4] - 2026-12-11  ·  _Patch_
**Sample Posts in Every Business Ready Site, Readable Text on Photo Openings**

### Added
- All 60 business ready sites now come with four sample posts in Turkish and English, so the post section is not empty after install. The posts are practical guides written for each sector and link to the site's own pages.

### Fixed
- On openings with a photo behind the text, the label, headline and description could be hard to read over bright parts of the photo. A soft dark ground now sits behind the text only; the rest of the photo is unchanged. Applies to the photo, cover and poster openings and to 16 slider designs.

---

## [3.39.3] - 2026-12-10  ·  _Patch_
**Readable Labels on Dark Designs, Cleaner Preview, Clean Post Addresses After Reinstall**

### Fixed
- With the brand colour tone selected, the small label above the headline was hard to read on designs that paint their own dark ground: the photo and night openings, dark slider designs and several dark feature sections. The label now stays light on these designs.
- Installing a ready site again after Go back no longer adds -1 to the addresses of its sample posts.
- Previews no longer print the analytics consent script, and the Google plugin loads no analytics or ad code in previews. Previews are marked noindex.

---

## [3.39.2] - 2026-12-10  ·  _Patch_
**One Main Heading on Ready-Site Home Pages**

### Fixed
- Home pages built with the page builder (all ready sites and one-page templates) had two main headings: the site name in the header and the opening headline. The opening headline is now the only main heading, which is what search engines expect. Nothing changes in how the page looks.

---

## [3.39.1] - 2026-12-10  ·  _Patch_
**Fixes from Live Tests: Post Section Page, Draft Preview, Address Prefixes**

### Improved
- Page builder: deleting a section asks for confirmation in the panel's own dialog.
- Ready sites: Go back reports how many sample posts were moved to the trash. If the post section address is already in use, the install window says so before and after setup.

### Fixed
- A post section created from the Post pages screen showed only its title, without the post list. The page now comes with the list, and section pages created earlier are repaired on their own.
- Draft preview from the editor now uses the single-post design you selected and no longer loads analytics, ads or the cookie notice.
- Address structure: the words kategori and etiket can be used as category and tag prefixes. When a prefix is refused, the message names the field and the reason.
- The sample address on the address structure screen includes the folder when the site runs in a subfolder.

---

## [3.39.0] - 2026-12-10  ·  _Minor_
**Post Section for Business Sites, Post Page Designs and Address Structure**

### Added
- Post pages: a business or one-page site can now have a post section such as Articles, News or Announcements. A new screen under Appearance sets the section name and address, the list design and the single post design, with a live preview.
- Eight list designs for the section page: card grid, image list, featured and grid, article index, with sidebar, timeline, topic files and notice board. Category tabs, search, page numbers or a load more button, excerpt length and image shape are adjustable.
- Six single post designs built from four new blocks (post heading, post body, author, comments): plain centred, with sidebar, cover image opening, long article, expert article and notice. Table of contents, reading progress, share buttons, related posts and a closing call to action can be switched on or off.
- Ready sites set up their own post section with a fitting name, and the link is added to the menu or the footer. Seven sites come with real sample posts instead of static article pages.
- Address structure under Settings: post name only, section and post name, category and post name, or year, month and post name. Category and tag prefixes can be renamed. Old addresses redirect to the new ones in one step.

### Improved
- Going back from a ready site only undoes what the setup wrote. Settings, pages, menu links and categories you changed afterwards are left alone, and an interrupted setup can be undone cleanly.
- Previews in the panel no longer show the cookie notice, do not load analytics or ads, and do not count as a read.
- The free edition gains four basic post blocks (32 basic blocks in total) with one list design and one post design. The other designs open with a paid licence.
- New Turkish installs start with the Istanbul time zone, a Turkish date format and Turkish menu names. The licence screen speaks the panel language.
- A no-access screen explains what happened and offers a way back: the dashboard for authors, the site and Sign out for subscribers.
- The font you choose in Site design now also reaches theme headings.

### Fixed
- Sites installed in a subfolder: about 290 links in themes pointed to the domain root. Every link is now built from the site address.
- A one-page template could not be installed on a site that already had a business site, because the install window did not open.
- Add section in the page builder placed the new section below the footer.
- Sign-in was refused as too fast when the browser filled in the form. Protection against repeated attempts is unchanged.
- After an update, the database version could go down and earlier update steps ran again. Two tables missing on updated sites filled the error log.
- When a licence ended, the screens of paid plugins stayed open in the panel.
- Post editor: the first save stayed on the new post screen, and a saved post was still offered as an unsaved draft.
- A page number beyond the last page returns a real not-found page instead of an empty list.

---

## [3.38.1] - 2026-12-09  ·  _Patch_
**Fixes from Live Install Tests: Licence, Ready Sites, Site Design, Sitemap**

### Improved
- Licence: your first site is registered on its own when you enter the key. Additional sites are added under My licences. Before you deactivate a licence, a clear notice explains what happens.
- Switching to another ready site removes the pages of the previous one, keeps clean addresses and rebuilds the menu. If you edited pages, you are asked first, and Go back still restores the earlier state.
- The sample brand name of a ready site is replaced by your site name everywhere, including page texts, footer and contact details.
- A one-page template installed on a site that already has a business site is added as a separate page. Your home page, menu and colours stay as they are.
- Site design: the accent colour and font you choose now reach the home page, the header button, inner pages and forms.
- Basic page templates are built from basic blocks only, so every section can be duplicated in the free edition. The site wizard lists only the designs of the type you picked.
- Locked items link to the pricing page and offer an I have a key shortcut. After a paid licence, missing plugins are installed but left switched off.

### Fixed
- Sitemap: posts were missing right after setup with sample content, and the news sitemap was empty.
- The page set as home page no longer opens at its own address as a copy; it redirects to the site root.
- News sites mark posts as news articles by default, and the readiness screen reports the real state.
- Draft preview from the editor opened a not-found page. Visitor comments now show a confirmation.
- With two forms on one page, only the form that was sent shows the success message. The message is scrolled into view.
- Roles: the licence screen is for administrators only, and authors can use the SEO score panel.
- Setup: a false warning about page addresses at the end, the package file left in the site folder, and missing tables that filled the error log.
- Author addresses keep Turkish letters as their Latin equivalents. Dark mode fixes on the contact page card, the single logo and comment fields.
- Contact forms: the panel warns when notification e-mails cannot be sent.

### Security
- Paid features now follow the licence, not the installed files: without a valid paid licence the free edition limits apply again.

---

## [3.38.0] - 2026-12-08  ·  _Minor_
**Free Edition Choices, One-Click Full Version, Light and Dark Review**

### Added
- Free edition: you choose one business site and one one-page template from the whole catalogue. The others stay visible and can be previewed. The header and footer design of the site you choose is applied too.
- Page builder in the free edition: 28 basic blocks (text, image, gallery, video, cards, features, FAQ, team, testimonials, numbers, logos, call to action, contact form, map, newsletter and more). Other blocks show a badge. Sections that come with your chosen site can still be edited, moved and removed.
- After you activate a paid licence on a free install, every lock opens at once. A card on the Licence screen and the dashboard installs the full version files in one click, and Install all adds every theme and plugin your licence includes.

### Improved
- Every page of the 60 business sites and the 35 one-page templates was reviewed in light and dark mode, on desktop and phone. Texts that contradicted each other (opening hours, counts), numbers split from their units and repeated sections were corrected.
- Dark mode: brand-coloured lines, dots, icons and numbers stay readable on dark backgrounds, shadows no longer leave a light halo, and designs that are meant to stay dark stay dark.
- Opening hours and short hyphenated words such as e-mail are no longer split at the end of a line.

### Fixed
- Phone layouts: tabs, comparison tables, hotspot markers, schedules and price cards that overflowed or stacked badly.
- Project lists squeezed into a narrow column on some sites, and the search button that shrank to a small circle.

---

## [3.37.0] - 2026-12-07  ·  _Minor_
**Library Refresh: Headers, Footers, Sliders and Newer Sections**

### Added
- Header and menu: announcements that rotate in the top bar (with previous, pause and next), a floating round menu button, a side rail header, a newspaper-style masthead, a low header that sits at the bottom of the first screen, a search palette that opens with the keyboard, and menu panels with pictures.
- Footer: columns that fold into accordions on phones, a footer that is revealed as the page scrolls away, an arched top edge, a quick quote form, a photo grid, a scrolling brand band, a shop trust row and a moving brand wordmark.
- Opening slider: four new designs (arch, showcase, seam, panorama), two new transitions (stack and sink), and scheduled slides with a start date, an end date and an optional countdown. Expired slides hide themselves from visitors.
- New section: Services, a list of services with starting prices in three designs (index, open rows, layers).
- New designs for existing sections: checklist (brief with a side card, tracker with a counter), page header (strip, index), FAQ (topic cards, desk), steps (scroll), opening hours (card), call to action (actions, ribbon, product screen), notice (memo), features (ledger), values (ruled), team (single profile), testimonials (quilt, voice), badges (laurel, awards), timeline (work schedule chart), tabs (deck), carousel (rolodex), image carousel (tint), gallery (drift, and a lightbox that grows from the photo), before/after (steps) and timeline slider (scrub).
- Price calculator: packages with add-ons. Comparison table: a switch that shows only the rows that differ.

### Improved
- The 60 ready business sites and 19 of the one-page templates were refreshed: more than a thousand dated sections (page headers, FAQs, calls to action, steps, checklists, forms, price lists) moved to the newer designs. Opening sections are unchanged.
- Contact pages no longer repeat the same address and hours three times, and closing calls to action no longer repeat the footer's sentence.
- Topic-card FAQs keep the last row balanced with five, seven or eight topics; a two-column price list keeps two columns on wide screens.
- Dark mode: section labels on brand-coloured sites, tip notices and inverted call-to-action boxes stay readable.
- Ready templates no longer use the glow background pattern by default.

### Fixed
- The analytics template printed the footer twice.
- The dismiss button of the top bar did not hide the bar on some headers.
- Buttons of the ledger and tone call-to-action designs were centred under left-aligned text.

---

## [3.36.0] - 2026-12-06  ·  _Minor_
**Ten New Business Sites**

### Added
- Ten new ready business sites, each with its own pages, photos, logo, header and footer: a thermal spa hotel, village guesthouses, a veterinary clinic, a car service workshop, a furniture workshop, an insurance agency, a jeweller, a print shop, a wedding planner and a coffee roaster.
- Footer: a new dark background colour setting, so a dark footer can follow the site's own colours instead of the fixed near-black.
- Business header: the label of the opening hours box can be changed.
- Section design: a new image focus setting (centre, top, bottom, left, right) keeps faces and products in view when a photo is cropped.

### Improved
- Call-to-action bands take their dark background from the site's text colour, and the main button on dark sections and photos uses the site's accent colour.
- Footers print the light logo in dark mode, and the store card button follows the accent colour.
- Tall cards become a sideways strip on phones, columns take up to eight items, number rows show four items, and the featured card layout stays balanced with four items.
- Serif card, step and FAQ designs use the site's heading font; light custom backgrounds turn dark in dark mode.
- Caption slider on phones: the text and main button come first, the arrows sit in the caption box; a team strip with an odd number of people scrolls sideways on narrow screens; weekly opening hours keep each time range on one line; a four-person team roster shows its photos in a staggered two-by-two grid as tall as the name list.
- Ready-made sections line up and space evenly; text over photos stays readable on any image, and forms and filters with many options look tidy on phones.

### Fixed
- The newspaper footer printed the copyright line twice and kept it Turkish on English pages.
- A one-item schedule read "1 sessions" in English.
- Avatar initials skip titles such as "Dr." in names.
- The flip card no longer leaves an empty panel, and slide captions no longer cover the slider navigation.
- Points on a full-width photo with labels stay on the same object at every screen width; on phones the heading sits above the uncropped photo.

---

## [3.35.0] - 2026-11-30  ·  _Minor_
**The Contact Form Comes With Every Plan**

### Added
- The contact form and its inbox are part of every installation, the free plan included. The contact, quote and booking forms of the ready sites and the contact pages of the themes work on the free plan too.
- When a ready site uses a section that needs a plugin that is turned off (the newsletter sign-up), the setup screen says so and offers a button to turn it on.

### Improved
- The contact form can no longer be turned off by mistake on the Plugins screen; it is marked as a core plugin.

---

## [3.34.0] - 2026-11-29  ·  _Minor_
**Ten New Ready Sites: Six One-Page Sites and Four Business Sites**

### Added
- Six new one-page sites: a wedding site with an RSVP form, a rooftop solar quote page with a savings estimate, a novel launch page, a freelance designer portfolio, a fundraising campaign with a spending table, and an AI product photo service.
- Four new business sites with all their pages: a ski mountain hotel, an international construction contractor, a software company and a barber shop.
- A new footer layout for companies with offices in several regions: a large line at the top and the offices listed row by row.
- Opening photo focus: choose which side of a full-width opening photo stays in view on phones.
- Eighteen new sample client logos.

### Improved
- On business and one-page sites every footer now lines up with the page sections instead of running to the screen edges.
- Prices in the ready sites are written with the lira sign after the amount (1.290 ₺).
- Contact form: the heading of the hours line can be changed (for example "Please reply by").
- Team photos are cropped from the face, not from the middle of the picture.

### Fixed
- The dark header bar stays dark in dark mode, so the light logo can be read.
- Countdown rings: a three-digit day count stays inside its ring, and centred alignment centres the whole block.
- Project lists, date cards with a written date, month timelines with labels and before/after thumbnails on phones are laid out correctly.
- Client logos added after the logo list was made no longer show as empty boxes.
- A footer link without an address is shown as plain text, not as a dead link.

---

## [3.33.2] - 2026-11-28  ·  _Patch_
**Template Previews Show the Template's Own Brand**

### Fixed
- In the page builder, a template preview shows the template's own name and logo instead of your site's.
- The header of a one-page site sits at the very top again, without an empty strip above it or extra space inside it.
- Gallery pictures of all ready sites and templates show their new texts.

---

## [3.33.1] - 2026-11-27  ·  _Patch_
**Plain Language in Every Ready Site and Template**

### Improved
- The sample texts of all business sites and page templates were rewritten in plain language: no slogan pairs, fewer small labels, no promises of results in health and law.
- Prices, delivery times and counts that disagreed between sections of a template now match.

### Fixed
- A full-screen slider as the first section no longer shows an empty dark strip above the photo.

---

## [3.33.0] - 2026-11-27  ·  _Minor_
**Site Design: Change Buttons, Corners and Cards on Every Page at Once**

### Added
- Site design: on business and one-page sites, Customize opens with Site design. Button shape, corners, cards, section spacing, headings and motion set there apply to every page, with a live preview.
- A page can still differ: in the page builder a choice made for one page is marked as specific to that page and can be reset to the site design with one click.
- Make this page's design the site design, from the page builder.
- Link pages to the site design: one click on existing sites moves the shared choices of the pages into the site design without changing how any page looks.

### Improved
- Installing a ready business site or landing page writes its design to the site design instead of copying it into every page; undo restores the previous site design.
- On business and one-page sites, Customize shows shortcuts to the header, footer, menus and pages, and the blog home page sections move to the end as unused.

---

## [3.32.4] - 2026-11-27  ·  _Patch_
**Calmer Labels, Steadier Sections and Cleaner Copy on Business Sites**

### Improved
- Small labels above headings are calmer by default: no mark, no capitals. A line or square mark and capitals are optional in the page design.
- The texts of the ten newest business sites were rewritten in plain language.

### Fixed
- The first section of a page no longer sticks to the header, and the corner photo of the opening section fits the screen.
- Sticky photos and lists stay below a tall sticky header instead of sliding under it.
- Icon boxes in feature lists are square again, and comparison tables use one alignment.
- Choosing an item in project lists, before and after toggles and similar sections no longer scrolls the page.
- The letter animation on headings no longer flickers while scrolling.
- Labels on image hotspots no longer overlap; on narrow screens they become a numbered list under the image.

---

## [3.32.3] - 2026-11-27  ·  _Patch_
**Before and After Gallery Styled Again**

### Fixed
- The gallery design of the before and after section lost its styling in 3.32.0 and showed plain images one under another; it is back to one large slider with thumbnails.

---

## [3.32.2] - 2026-11-27  ·  _Patch_
**Mode Switch Stays Clear of the Cookie Notice**

### Fixed
- The floating light and dark switch moves above the cookie notice while it is open, so it can be used on the first visit too.

---

## [3.32.1] - 2026-11-27  ·  _Patch_
**Light and Dark Switch on Every Business Site**

### Fixed
- Business sites whose header has no dark mode button now show the floating light and dark switch, so visitors can always change the mode.

---

## [3.32.0] - 2026-11-27  ·  _Minor_
**Ten New Business Sites, Including Three for Lawyers**

### Added
- Ten new business sites, each installed with all its pages: building restoration, infrastructure and roads, facade and roof insulation, office interior design, a housing project, a criminal and employment lawyer, a family law lawyer, a two-partner law firm, an estate agency and a company formation adviser.
- The three law sites follow the Turkish Bar Association advertising rules: no client reviews, client names or logos, no claims of being the best, no promised results and no fees; each carries the standard notice that the site is general information and not legal advice.
- Thirty more sample client logos for the client and partner sections.
- New settings: which result is the large total on a receipt calculator, the width of a price list, the colour of the bars on the topic chooser, a light version of uploaded logos in dark mode, and an anchor for each feature row.

### Improved
- Every card and tile grid balances itself, not only a fixed list of designs, so no section ends with a single card on its own row.
- Sample client logos take the text colour in every design and stay readable in dark mode and when the visitor switches modes.
- Footer column text keeps its line breaks in every footer, and footers with a logo column show your description under the logo.
- The first section of a page sits directly under the header, without an extra gap.

### Fixed
- On some themes the header or footer logo turned dark when the visitor switched to dark mode.
- A heading that wrapped a product card showed the whole card as one line in the table of contents.
- Business site menus could fold into the menu button on wide screens after scrolling.
- The call-to-action with trust line showed five stars even when no rating was given.
- Overlapping labels, cut captions and words broken in the middle in several sections (image hotspots, team cards, comparison tables, galleries, project lists, card decks).

---

## [3.31.0] - 2026-11-27  ·  _Minor_
**Light and Dark Mode on Every Site, Richer Footers, Reviews and Client Logos**

### Added
- Every site comes with light and dark mode: blog and news themes, business sites and landing pages. Choose the default (follow the device, light or dark) and whether visitors can switch in Settings, General, Brand, Colour mode.
- Eight new review designs: a tilted 3D wall, photo and video cards, case cards, before and after rows, topic tabs, a swipeable card stack, a logo picker and a large portrait. None of them shows star ratings unless you add them.
- Six new client logo designs (two-way strip, flip tiles, featured client, client index, logo with a quote, orbit) and a set of 44 sample client logos that take your text colour.
- Eight new footers (slogan band, tiered, card grid, location card, proof strip, mega columns, split panel, getting started steps) and optional footer bands for highlights, steps, figures, badges and quick contact.
- Business sites gain client and partner sections where they fit, and each has a fuller, sector-specific footer.

### Improved
- Card grids balance themselves: five cards sit in one row and seven in 2, 3 and 2 instead of leaving one or two cards alone on the last row. You can switch this off in the page design.
- Centred sliders loop without a gap and start moving on their own; every auto-playing slider has a pause button and starts paused when the visitor prefers reduced motion.
- The cookie bar, live search, reading mode and ad areas follow the site's colour mode instead of the device setting.
- In the page builder, list items only show the fields the chosen design uses.

### Fixed
- Text in dark call-to-action boxes could not be read in dark mode.
- Category badges in the travel theme had too little contrast in dark mode.

---

## [3.30.2] - 2026-11-27  ·  _Patch_
**Light Logo on Dark Headers**

### Fixed
- A header with a dark or brand-coloured background now shows the light version of the logo in light mode too, so the logo stays readable.
- On four business sites the menu switched to the menu button on a standard laptop screen; their header spacing is tighter now and the full menu shows at 1280 and 1366 pixels.

---

## [3.30.1] - 2026-11-27  ·  _Patch_
**Distinct Headers and Site Icons for Business Sites**

### Improved
- Each of the new business sites now has its own header: different layouts (split, inset, centred, stacked, grid, drawer and more), backgrounds, menu styles and top strips, so no two sites look alike.
- Every business site comes with its own site icon drawn from its logo mark.
- The vertical guide lines around the content stay on one site only; card grids no longer leave a single card alone on the last row.

---

## [3.30.0] - 2026-11-27  ·  _Minor_
**New Business Sites for Schools, Clinics, Shops and Associations**

### Added
- Fifteen new ready business sites, each with all its pages, menu, header, footer and photos: kindergarten chain, pet grooming and shop, bakery, independent audit firm, modular homes, dietitian, florist, holding company, engineering office, adult training academy, coaching, medical supplies, steel buildings, association and foundation, and urban renewal.
- Sector pages come ready: branches, weekly meal menu and bus routes for a kindergarten, cake orders for a bakery, a body mass index and energy calculator for a dietitian, a majority calculator for urban renewal, membership, dues and scholarship pages for an association.
- Associations and foundations are a new site category.
- Eight new footers for business sites: branch cards, an appointment strip with the week's hours, large phone and email rows, a company details table, newsletter with a social list, a photo band, quick link tiles, and donate and join buttons.
- New page builder designs: question groups, tall cards with photo or silent video, an inset hero, site search hero, team cards that open on hover, arched pricing, glowing figures, shaped and offset cards, a lead hero, logo lanes, an expanding newsletter form and a night-price stay calendar.
- Page-wide extras you can switch on: drag to scroll in sliders, four textures, a meteor pattern, four new section edges, two heading animations and a pulse or ripple on buttons. All are off until you choose them and stop when the visitor prefers reduced motion.
- A text colour setting in the page design, and new form options: required phone, optional message, a separate thank-you text, choice tiles and number fields. Booking forms can ask extra questions.

### Improved
- A menu that does not fit on a narrower desktop switches to the menu button instead of running over the logo or the buttons.
- Dark call-to-action bands take a deep shade of your site colour instead of a fixed black; with a light accent such as yellow they stay neutral dark.
- Heading fonts that come in one weight (Anton, Bebas Neue) are no longer drawn with a fake bold.
- An automatically filled image never repeats a photo that is already on the same page; when no new photo is left, the space stays empty.
- Tabs take up to ten panels, documents without a file can show a 'Request it' button, tables show a scroll hint on phones, and many sections get new options such as photo focus, portrait size, card overlay strength and list order.

### Fixed
- A business site footer showed only the first four of its branches.
- The capsule header could make the page scroll sideways when the menu had many links.
- The thin-line footer left a tall empty area on phones.
- The rail header drew the dark logo on its coloured brand block.

---

## [3.29.1] - 2026-11-26  ·  _Patch_
**A Read-Only Demo Account**

### Added
- A demo site can now run with a read-only account: every screen, setting and design opens, and when the visitor tries to save, delete, upload or install something nothing changes and a window explains that this is a demo, with links to install jekcms for free or see the plans. The operator account keeps full access.

### Fixed
- Demo mode settings were not read on sites whose settings file is the production one.

---

## [3.29.0] - 2026-11-26  ·  _Minor_
**21 Ready Business Sites, Photos on Every Landing Page and Your Own Videos**

### Added
- Twenty-one ready business sites, each with all its pages, menu, header, footer and photos: industrial manufacturer, construction and real estate, dental clinic, boutique hotel, beauty and spa, private school, counselling, logistics, interior design, accountancy, restaurant, sports centre, architecture office, car hire, landscaping, cleaning, travel agency, creative agency, aesthetic surgery, photography studio and product launch. The industrial manufacturer site is included in the free edition. Every site has its own footer design.
- The Sites screen shows each site full screen before you install it. Install one, change anything, and if you install another site later, undo takes you back to the first one with your edits.
- Every landing page template now comes with photos that fit its subject; they download only when you apply the template.
- Upload your own video file (mp4, webm, mov) in the page builder's video, hero, hero slider and carousel sections, and in the post editor's video tab. Videos already in a post stay when you open it again.
- The travel and trends themes get magazine covers for their sample content.
- The page builder library grows to 105 sections and more than 800 designs, among them a history archive, location finder, project selection, downloads, glossary, menu list, booking and event lists.

### Improved
- Legal pages, posts and search results take on the look of the business site you installed.
- The Menus screen tells you when the menu has more links than the header shows, and where to raise that number.
- A page's own font choice now wins over the theme's font.
- On phones, the landing page menu closes when you tap a link to a section, tap outside or press Esc.
- Image fields appear only in the designs that show an image, so an uploaded image never goes unseen.
- Screen reader labels, upload messages and a few buttons that were left in one language now follow the site and panel language.

### Fixed
- GIF and some PNG images could not be uploaded.
- An image file with hidden code inside was accepted; it is now refused.
- When an inline upload in the post editor was refused, the editor inserted a broken image instead of showing the reason.
- Adding an image while another one was selected in the post editor replaced the first one.
- Alt text written in the media library did not reach the featured image in most themes, and an alt edit took a while to show.
- After replacing the sample content, menus could keep links to removed categories.
- "Undo" on the Sites screen and "Remove sample content" did nothing after you confirmed.
- Saving the footer editor cleared the site's footer description.
- An uploaded video did not play on a site installed in a subfolder.
- After activating a news theme you landed on a tab where that theme was not shown.
- A few template buttons and links pointed nowhere; they now go to the right section of the page.
- The about, contact and FAQ addresses showed a page built in the page builder without its sections.
- In dark mode the logo stayed in its dark version on the ready business sites and could not be read; the header and footer now switch to the light version.
- A WordPress import skipped a page when a page with the same name was sitting in the bin.

---

## [3.28.0] - 2026-11-20  ·  _Minor_
**Page Builder: Hero Slider, a New Gallery and 37 Elements You Can See Before You Add**

### Added
- Hero slider: an opening section that changes slide by slide, with an image, heading, text and buttons on each. Three looks (image behind at full width, text beside the image, cards with the next one peeking), arrows, dots, auto-advance every 4, 6 or 9 seconds, four heights and three shade levels. It also works by swipe and by keyboard.
- The gallery has two new looks: a wall where every image keeps its own shape, and a sliding strip with arrows. Captions can sit below the image, appear over it on hover, or be hidden.
- Fourteen more designs across five sections. Testimonials: rated list, lined without boxes, photo on top, first quote highlighted (and stars per quote). Pricing: button first with features below, lined columns, featured plan inverted. Call to action: centred with a large heading, dotted box with the buttons on the right, dark box. Numbers: ruled on top, giant centred. Team: wide photos, row by row list.
- Four design languages you will find under the same name in eleven sections (services, testimonials, pricing, team, numbers, image cards, contact, steps, columns, icon grid, FAQ): brutalist with a thick border and a hard shadow, technical in monospace, editorial with serif headings, and dark cards.
- Image details in every section that shows an image, under Design: shape (square, soft, rounded, circle, arch, leaf), effect (black and white, sepia, blurred, dimmed, vivid), opacity, frame (thin line, thick frame, shadow) and what happens on hover (zoom in, lift, brighten, remove the effect, fade). The same choices can be set once for the whole page.
- Gallery and hero slider, seven new designs. Gallery: a large image with thumbnails below, a depth strip where the centre image comes forward, a two-row sliding strip, a film strip, a magazine spread with the caption beside the image. Hero slider: slide titles below with a progress line, or the image behind with the text in a box.
- Thirteen more designs across nine sections. Gallery: panels that widen when you point at them, a fan of cards on an arc, two rows that scroll on their own and pause under the pointer. Hero: text beside a collage of three overlapping images, and a centred opener with your screenshot in a browser window and a phone in front. Hero slider: a numbered slide with a tall image that slowly zooms in and the slide titles below. Testimonials: a list of people where the quote you click opens in full. Team: name and role over a tall photo, and a ruled row with black and white photos that turn to colour under the pointer. Footer: columns with your brand name in giant letters below. Timeline: large title rows with the date on the right, the one you click opens in place. Image cards: narrow panels that widen under the pointer and show the title, text and link over the image. Services / features: an image in the centre with the features on both sides.
- The hero gets its own set of details. Highlight one word of the heading (brand colour, underline, marker, italic serif or outline), add a row of short points with check marks, a trust line with stars, put the image on the left, choose how dark the shade over a background image is, and play a background video behind the text.
- Three more hero designs: the image running to the edge of the page at full height, a centred opener whose image fades out into the page, and a centred opener over a strip of images that scrolls on its own.
- Gallery details: give images a tag and filter buttons appear above the gallery; choose the space between images (none, narrow, wide); show the first 6, 8 or 12 images with a button for the rest; let the sliding designs advance on their own.
- Buttons in detail. Three more looks per button (soft fill, dark, text only), four sizes, four hover effects (the icon slides, the fill sweeps in, a glow, a press), a small second line under the label, the icon before or after the text, and open in a new tab. Two new designs: large tiles with a second line, and equal-width buttons across the row. Up to six buttons.
- Video in detail. Choose the shape (wide, cinema, classic, square, vertical), the play button (solid, ringed and pulsing, outline, a pill with your own label), add a duration badge, and let a video file play muted on a loop by itself. Two new designs: the heading over the cover, and the video inside a window frame.
- Social media in detail. Show each network in its own colour (always or on hover), three sizes, round or square icons, hide the account name. Three new designs: pills with icon and name, square tiles, and a large type list.
- Gallery: a new design with the captions as a numbered list on the left and the image of the row you point at on the right; captions that always sit over the image; and a link per image, so a click can go to a project page instead of opening the image large.
- Pricing in detail: an old price struck through, a saving badge, a list of what is not included, a note under each button, a choice of icon for the feature list, and a note below all plans.
- Call to action in detail: highlight a word of the heading, put an icon on the first button, add a small note under the buttons and a trust line with stars.
- Testimonials in detail: a description and an overall score line under the heading, a highlighted part in each quote, a company logo, and a source link on the name. New design: a row of quotes that scrolls on its own and pauses under the pointer.
- Image cards in detail: a label over the image, a small line above the title for a category, date or price, open in a new tab, and a button below the cards. New design: a sliding strip with arrows where the next card peeks in.
- Hero slider in detail: arrows at the bottom, on the sides or in the corner, a slide counter in every design, a slow zoom on the image, and a highlighted word in each slide heading.
- Every element you add now has its own detailed settings. Headings: six sizes, a highlighted word in seven styles, gradients, weight, serif, monospace or italic type, capitals, letter spacing, a short bar, line or dot, a line underneath, a link and the level search engines read, plus moving text: word by word, letter by letter, typed out, a rotating word, a highlight that draws in, or a light sweeping across. Buttons: soft, dark or text-only looks, four sizes, corner shape, an icon before or after, a second line, full width, a hover effect and a new tab. Images: shape, corners, shadow or frame, black and white or sepia, zoom on hover and a link. Text: two or three columns, line spacing and a large first letter. Badges, links, icon boxes, lists, numbers, quotes, progress bars, videos, image banners and dividers get their own looks too, and so do people (photo shape and size, photo on top, a link on the name), testimonials, call-to-action boxes, file links, questions (first one open), star ratings (gold or brand stars), info rows, timelines, pros and cons, note boxes (green, orange, blue or dark) and audio. And every element, whatever its kind, can be aligned, narrowed, spaced, coloured, put in a box, hidden on phones or computers, and given an entrance as it scrolls into view.
- The editor panel is calmer: optional fields (highlight, badge, note and the like) sit together in one "More details" box, and fields that only apply to certain designs appear only when that design is chosen.
- Ten more sections get their details. Services / features: an eyebrow, five icon styles, a link and a small label per card. Team: LinkedIn, Instagram and email per person, and a closing line with a link. Numbers: an eyebrow, a description, an icon and a short line per number, and a note below. FAQ: open the first question, and keep only one open at a time. Steps: a small label per step (a day, a duration), a button below, and up to eight steps. Logos: black and white (with colour on hover if you like) and three sizes. Newsletter: a trust line and a note under the form. Contact details: a WhatsApp row, a note and your social icons. Header: a phone link, an announcement strip on top, and up to eight menu items. Footer: phone, email and address lines, and a back-to-top link. Image and text: a second button, a number badge over the image and a caption under it. Posts: hide the category name, and a button below the list. Page title: a breadcrumb, a button and a small note.
- Smaller sections, finished off. Image: a photo credit and open the link in a new tab. Banner and announcement strip: open the link in a new tab. Pull quote: a company logo and a source link. Price list: an old price per item and a button at the bottom. Image rows: a check list per row. Map: phone and opening hours lines. Call to action with image and countdown: a note under the buttons. Text, opening hours and rating: a button at the bottom. Metrics and monthly / yearly pricing: a note below. Large call to action: a note under the buttons. Table: a highlighted column and a button at the bottom. Careers: a salary range per role. Contact form: a reply time note. Columns: an eyebrow and a button at the bottom. Icon grid: an eyebrow. Badges: a link to each certificate. Testimonial wall: a button at the bottom. Trust strip: a link per promise.
- Twenty more designs in eighteen sections. Tabs: folder tabs, solid pills. Countdown: slim strip. Buttons: joined group. Social: single list. Timeline: heading left with a dotted rail, sections headed by the date. Rating: score left with staggered review cards. Table: header bar with the last column emphasised, large column headings. Price list: separate framed rows with a large price. Opening hours: week strip with the days side by side. Badges: tiles with a dark icon panel. Careers: table with column headings. Steps: large sentence, vertical flow with icons. Features: window-frame cards. Testimonials: rows with the person on the left. FAQ: chat bubbles. Posts: timeline without images.
- Thirty-six more designs adapted from open-source layouts, across twenty-five sections. Pricing: plans joined in one panel with the highlighted one raised, a list of rows, a wide card with the price on the left. Hero: heading left with a wide image below, centred with a framed image, text over an image box. Header: menu next to the logo. Footer: one-row menu between two rules. Logos: scrolling strip. Comparison: framed table with buttons at the bottom, wide cards one per row. Contact: large type without boxes; contact form centred in a card, or heading on top with details and form below. Integrations: text left with the tools in a panel, a joined icon strip. Call to action with image: image breaking out of the box, framed image below the text. Newsletter: centred and lit from below. Page title: image at the side. Hero slider: framed image below the text. Image cards: mosaic of wide and narrow cards. Posts: horizontal cards. Tabs: large cards on the left. Bento: narrow and wide tiles alternating. Scrolling strip: heading on the left. Showcase: phone frame. Testimonial wall: scrolling columns. Metrics: ring gauges. Announcement bar: scrolling message. Also one each for the article section, image and text, and image rows.
- Twenty designs adapted from open-source layouts. Services / features: heading fixed on the left with the list on the right, cards with a run-in heading, first feature at full width, rows with a large icon tile, and two columns with a stage panel on top. Testimonials: speech bubble, compact cards with the name first, a bento layout with the first quote large, and one large quote at a time with arrows. Call to action: giant heading with the button beside it, outlined box with an eyebrow, and an offer box with a list of points and a price panel. Numbers: the number inside a sentence, one divided panel, an arrow list, and a large statement with the numbers below. FAQ: the open question highlighted, and the whole list in one card with dotted dividers. Team: a directory with small avatars, and small square photos.
- Eight more designs across three sections. Call to action with image: dark box, no box with a rounded image, image on top. Single image: deep shadow, white frame, arched. Video: glowing frame, inside a tinted panel.
- Twenty-nine more designs across eleven sections. Hero: left-aligned with a rule, inside a dotted panel, dark with a glow. Gallery: framed photos, tight mosaic, round images. Logos: pill tags, tinted tiles, heading on the left. Trust strip: in pills, icon on top, dark band. Icon grid: no boxes, centred. Newsletter: dark box, dotted box. Columns: ruled, numbered, tinted boxes. Image rows: each row in a box, image always left, wide image. Opening hours: inside a box, tinted rows. Table: minimal, dark header row. Countdown: centred, numbers in tiles, dark box.
- Twenty-three more designs across nine sections. Image cards: framed card, first card large, tinted card. Header: menu in a pill, dark bar, logo above with the menu below. Footer: inside a rounded panel, brand above with the columns below. Page title: centred with a glow, tinted panel, thick underline. Highlighted quote: large quotation mark, dark box, ruled above and below. Announcement strip: dark strip, centred pill. Text: two columns, centred and narrow, tinted box. Timeline: cards, side by side. Price list: inside one box, lined without dots.
- Thirteen more designs across four sections. Services / features: icon on the left, lined grid, centred with a round icon, tinted tiles. Contact details: lined list, icon on top, single row band. Image and text: inside a box, framed image, image on top, wide image. Process steps: vertical line, ruled columns.
- Six new section designs. FAQ: heading on the left with a hairline list, separate boxes, a numbered list with every answer open, and two columns with every answer open; plus an eyebrow and a closing line with a link. Hero: an announcement pill over a giant heading, and a centred opener with three fanned images.
- Click a gallery image and it opens large on a dark background, with arrows, a counter and the caption. Arrow keys move, Esc closes, and a swipe works on phones. You can switch this off per gallery.
- The element library grows from 12 to 37: lead paragraph, numbered list, tags, note box, price, star rating, progress bar, collapsible question, question list, info rows, person, testimonial, contact rows, stat row, counting number, pros and cons, timeline, image with text, image banner, video, audio, large icon, call-to-action box, address with directions and file link.
- Each new element arrives with sample content that fits its type, so it shows on the page the moment you add it.
- Hero slider in detail. Five new designs: a caption beside the image, a framed photo with corner marks and a slide counter, a film strip where the chosen slide opens wide, slide titles listed on the right, and stacked cards. Choose how slides change (slide, fade, slow zoom), dots, lines, numbers or thumbnails, arrow style, a progress line, text width and heading size. Each slide can have its own phone image, a background video, a badge, a caption, its own text alignment and colour, and slides can be swiped with a finger or the mouse.
- Five new sections. Before and after: two images in one frame with a line you drag to compare. Image with hotspots: numbered points on a photo that open a short description. Weekly timetable: rows grouped by day in tabs, columns or a list, with today opened automatically. Which one suits you: visitors pick their situation and the matching service opens below. Search box: dropdowns, dates and text fields that send the visitor to your listings, car or booking page with their choices.
- Four new page templates: gym and fitness studio, car hire, nursery and preschool, and dental clinic. The estate agency template gets a listing search, the physiotherapy template a treatment picker, and the hair salon template before and after photos.
- The page builder has its own start screen, in the side menu and on the pages list. Name a new page, start it blank or from one of the ready templates (searchable, each showing its sections), and the editor opens straight away. Pages already built with the builder are listed below it. When you publish a page that is still a draft, the builder offers to make the page itself live too.
- Opening hours can show an "Open now" badge: it reads your days and hours ("Monday - Friday", "Weekdays", "9 am - 6 pm", times past midnight) and tells visitors whether you are open right now, when you close, or when you next open, using your site's time zone. Today's row is marked too.
- Two new sections. Upcoming dates lists deadlines, filing days or groups about to start with big day numbers, cards, a strip or a month-by-month timeline; it counts the days left, moves monthly and yearly dates on by themselves and hides or fades past dates with a "Today" line. Common myths shows a claim struck through with the truth and a source below, as taped notes, two columns or click-to-reveal.
- The hero has two new designs, one with a "who is it for" list of links and one with the text between two images. The image can be an arch, a circle, a soft shape or a tilted photo, with a note under it and an info card on top (for example "Today with us"). Any hero can show an "Open now" line above the heading from the hours you type. The hero slider can be navigated with a labelled timeline.
- New accountant and bookkeeping template with a tax calendar whose monthly and yearly deadlines move on by themselves. The psychologist template now opens with a "who is it for" list and open-now hours, and the car service slider uses the timeline.
- The page builder now has ready templates in 15 categories, including 20 new ones: architecture studio, interior design, construction, building renewal, garden design, bakery, florist, pet shop, spa, cosmetic surgeon, dietitian, life coach, child therapist, independent school, photographer, cleaning company, freight, industrial manufacturer, tour operator and modular homes. Templates come with sample photos that fill their images, so a new page looks finished straight away; you replace them with your own.
- Rest on a template card, or press its eye button, and the whole template opens live in a side panel with your site's own theme, in desktop or phone view, with a button to use it. Template cards show a cover, can be filtered by category and searched, and the template window opens quickly.
- The "Add a section" window is organised by what a section is for: openers, services and features, product and app, reviews and trust, numbers and process, pricing, calls to action, images and video, listings and bookings, team, text and questions, contact and footer. Every design (537 in all) shows as a small real drawing under its section type; rest on one and it opens large beside the list. A design used in a ready template arrives with that template's text and photos, so it looks finished straight away.
- The "Add a section" window now has one plain category per kind of section, the way design libraries list them: announcements, header, hero, scroll effects, features, cards, product screens, calls to action, pricing, testimonials, clients and logos, comparison, numbers, process and timeline, FAQ, text, images, video, map and hours, contact and forms, team and careers, blog posts, listings and bookings, footer.
- New Site wizard: three questions set up the frame of your site. Pick the kind of site (business, blog or landing page), say whether you want sample content, then choose a sector design, a landing page or a blog theme. A business site gets its homepage and, with sample content, About, Services and Contact pages and a header menu. It opens by itself after a fresh install and stays under Appearance → Site wizard. Existing pages are never deleted and a header menu that already has links is left alone.
- On the free edition the Header and menu, Sidebar and Footer design screens are locked: the site runs with the theme's own header, sidebar and footer, and each screen explains what the paid plans open.
- Three more page builder designs: listing cards as tall posters with the text over the photo, listing cards as a plain list with the price on the right, and a comparison where the highlighted option is dark and larger.
- New "Header and menu" screen under Appearance, separate from the page builder: design the header of your whole site with a live preview. Thirteen layouts (logo left, menu centred, logo on top, logo in the middle with the menu split, two rows with a search box, a floating rounded bar, a "Menu" button, a newspaper masthead, three floating capsules, a menu in an inset capsule, a coloured brand block, ruled cells, and a menu button on the left with the logo in the middle), an announcement bar, six menu link styles, four dropdown styles, up to two buttons, a phone number, search and a dark mode switch, three scroll behaviours, five backgrounds including frosted glass, and three phone menu styles. It works with every theme and takes on the theme's own colours and fonts. Nothing changes until you save, and one button goes back to the theme's own header.
- Eight new footer designs: a giant site name across the bottom, a framed panel, a split layout with lined columns, a single line of links, bento cards, oversized links, a centred layout, and a dark sheet with a rounded top. They work in every theme, and picking a design now shows in the preview before your first save.
- New "Sidebar" screen under Appearance, separate from the page builder: design the sidebar with a live preview that zooms in on it. Eleven ready-made looks (five new: elevated cards, soft tinted panels, frosted glass, outlined with ruled titles, numbered titles), fine-tuning for boxes and titles (corners, shadow, padding, title size, eight title styles), its own accent colour, five widths, a divider line or tinted panel, and a choice of where it sits on phones. Add, remove, reorder and set up widgets on the same screen; each widget can be limited to certain pages, or to computers or phones only.
- Two new sidebar widgets: Menu (any menu you built, as a list, a list with arrows, or chips) and Contact card (phone, email, address, opening hours and a button).
- Menus screen rebuilt: add pages, categories, posts, tags or your own links without the page reloading, several at a time; drag to reorder, or drop a link onto another to make a submenu; give a link an icon, a badge such as "New", a short description, or show it as a button. A draft preview shows the menu as you build it.
- Footer fine-tuning: column heading style, link style, social icon shape, text size, top edge and corners. The footer editor preview shows every design as it appears on the site.
- The "Dark panel" sidebar look now reads correctly in every theme; the sidebar call-to-action box no longer shows white text on a light background in seven themes; tag chips in the Personal theme sidebar are readable.
- Drafts can be previewed: the page and post lists show "Preview" for anything not yet live, and the page builder has a Preview button that opens the draft as visitors would see it. The link can be shared with someone who is not signed in.
- "Pages" in the side menu now opens your page list; legal pages have their own entry, and "Header and menu" and "Footer" each have their own line under Appearance.
- New Scroll effects section, with six designs that change as visitors scroll: a sentence that lights up word by word, two rows of giant text that move faster the faster you scroll, a photo that grows from a card to the full width, a product screen that starts tilted and lies flat, cards that move sideways while the page scrolls down, and a dark circle that grows from the middle to fill the screen and shows your statement in reverse colours. The agency, architect, interior design, builder and law firm templates now open with one of them.
- Seven more scroll effects: cards that pin and stack as you scroll, a giant word with your photo inside that you travel through into the full picture, a photo that opens like a curtain, numbers that count up with a filling line, gallery columns moving at different speeds, steps with a filling progress line and an image that changes with each step, and full-screen scenes that change as you scroll. The "Add a section" side list now has an icon for every category, more room and short headings, and the section settings have their own "Icons" group.
- Any section can now move as visitors scroll (Advanced, "On scroll"): parallax (with a background image the picture slides behind the content), grow in, tilt flat, fade in or blur to sharp. Visitors who prefer less motion, and browsers without JavaScript, see the section still.
- 116 3D icons (the open 3dicons set, public domain) in five looks: colourful, plain white, in your brand colour (keeping the 3D shading), gradient, and black and gold. Choose a look for any section (Advanced, "Icons") and its shield, clock, heart, chart, phone, location and similar icons switch to their 3D versions; in feature cards and icon grids you can also pick any of the 116 for each card.
- Video gets four new designs: an upright video in a phone frame, a player with a chapter list (with your own video file a chapter jumps the player to that moment; with YouTube it opens the video from that moment), a cover that opens your video in a window on the page with a blurred background, and a dark band with highlights under the video.
- Map gets four new designs, still without loading any map service when the page opens: several locations with numbered pins and a list of each location's address, phone and hours; a wide strip map with the details in columns below; a night map with the card on the right; and a round map with the address beside it. You can also put your own map picture in place of the drawing.
- New designs for calls to action (text over a photo, and a giant heading that scrolls across the page), FAQ (by topic: topics on the left, the chosen topic's questions on the right) and single images (two photos, one over the other, and a caption card over the photo).
- Nine more designs for the thinner categories. Header: logo in the middle with the menu split on both sides, a large menu panel behind a "Menu" button (on computers too), and a bar divided into cells. Footer: a newsletter form with a dotted divider, and a large call to action above the columns; any footer can show a status badge such as "All systems normal". Blog posts: titles over the photos, and a numbered list without images. Announcements: a bar visitors can close, and a colour gradient with a passing shine.
- The page builder opens in about a second instead of more than ten. Every piece of interface text looked up the panel language in the database again; the editor has close to a hundred thousand of them, so a new page took ten to twelve seconds to open. The setting is now read once per page load, which also makes the rest of the panel quicker.
- Three premium sections that need no screenshots. Product showcase puts a large product screen under your headline: a dashboard, analytics, kanban board, chat assistant, booking calendar, document editor, code, terminal or phone app, drawn live with your product name and numbers, in four designs (dark glow with a tilted screen, side by side with floating badges, desktop and phone together, browser frame with logos). Scrolling feature story switches a sticky screen as visitors read each feature. Feature cards with mini UI illustrate each card with a small live drawing such as a chart, toggles, notifications, a calendar, code or a progress ring.
- Seven new premium templates, each built differently: analytics SaaS, AI assistant, mobile app, developer API, booking software, company cards fintech and a pre-launch waitlist. The SaaS, course, agency and IT services templates now use the new sections.
- Four new sections that sell. Pricing calculator: visitors drag a slider to their team size, number of locations or usage and every plan price updates live; the best value plan is highlighted, with a yearly discount switch, in a comparison table, plan cards or a single big price. Customer results: customer names sit in a row of tabs and each opens with the number they moved, their quote and a story link, advancing on its own until the visitor picks one. Changelog: releases with dates, versions and New / Improved / Fixed tags that visitors can filter. Calculator: you write a formula and visitors move sliders to see a loan payment, monthly savings, hours saved or a rough project cost straight away.
- 23 new templates focused on what people buy most. Software: CRM, QR menu and table ordering, e-invoicing, project tracking, customer support, HR and leave, cybersecurity, email marketing and an online course platform. Launch and sales pages: webinar registration, free guide download, a free strategy call page and a changelog page. Niche businesses: yoga studio, online therapy for people abroad, couples therapy, Montessori school, turnkey shop fit-out, steel buildings, company formation, a residential development, outsourced payroll and an employee assistance programme.
- Templates are now grouped by what people buy most: SaaS and software and launch pages come first, basic pages last. The phone screen drawing can become any app: you set the greeting, the top card, the buttons and the list title with your own lines.
- Template photos are no longer inside the installation package, which is now about 14 MB smaller. As with Elementor and similar builders, only the template covers ship with jekcms; when you apply or preview a template, just that template's photos are downloaded once from jekcms.com and saved in your site's uploads folder. Your visitors' browsers never contact an outside server. If the download fails, the template still opens with placeholders and the download is tried again an hour later.
- Three new sections for mobile apps. App screens puts several phone screens on stage: fanned phones, a swipeable rail, a diagonal wall of moving screens, numbered steps or one big screen that changes as visitors tap a caption. Features around a phone arranges features on both sides of a phone with lines, on a slowly turning orbit or with hand-drawn arrows. App download adds store buttons, an optional QR code, the store rating and benefits in four layouts.
- A new Mobile apps category with six new templates: meditation and sleep, workouts and running, language learning, food delivery, habit tracking and trip planning. Each has its own colours, fonts and section layout, and the phone screens show that app's own content.
- Every template now has its own design. Within a category, no section design apart from the opening is repeated in two templates. More designs were added so this could happen: four for the scrolling feature tour (tabs, stacking cards, screen in the middle, giant numbers), six for the illustrated feature cards (mosaic, wireframe, soft tints, bold borders, tall columns, rows) and three for the pricing calculator (dark stage, rows, slider with a slim list). 82 templates in total.
- New Feature panels section with four premium layouts taken from Tailark's open-source feature blocks: a framed ledger with a dotted map, a support chat, a giant number and a live step chart; dashboard cards with a "100%" ring, fingerprint, speed line and people; an accordion that changes a screen inside a frame with a travelling light; six cells split by hairlines; chained cards with icons on a fading grid; and a bento of cards with a status badge and tags. The savings app, analytics, AI assistant and developer API templates now use them in place of the scrolling tour, and 28 industry templates (dental clinic, bakery, law firm, builder, hotel and more) gain a section of their own written for that business.
- New Listing cards section for rooms, tours, homes, cars, classes or products: each card has a photo with a favourite heart and a badge, the place and dates, a star rating with the number of reviews and a price with its unit ("/ night", "a day"). Four layouts: a scrolling strip with round arrows in the heading, a grid, horizontal rows with a large price and a mosaic with a large first card. The travel agency, florist, car hire and modular homes templates now show their tours, bouquets, car classes and models this way, each with its own photo.
- The hero can carry a spinning stamp on the corner of its image: your words run round a circle with an icon in the middle (for example "STONE OVEN • SOURDOUGH • SINCE 1987"), turning either way or standing still. The bakery, pet shop, hair salon, yoga studio and interior design templates now have one written for their business.
- Leaving the page builder by mistake no longer costs you work. If a change is still being saved, a save failed, or you made changes that are not published yet, clicking a link asks first: publish and leave, leave without publishing, or keep editing. Closing or reloading the tab shows the browser's own warning.
- Image cards can have a tag filter above them. Each card can carry one or more tags (or its small line above the title is used), the buttons show how many cards each tag has, and it works without any script.
- Three new page templates: psychologist and therapy practice, car service and repair garage, and boutique hotel. The estate agency template filters its listings by for sale, to let and land, and the salon, clinic, restaurant and contact templates show the open now badge. In the editor preview, timetable tabs, the which-one-suits-you picker and the card filter now respond to clicks.

### Improved
- The ready designs of a section now sit right in the left panel as small pictures of your own content. Click one and the page changes at once; click another to try the next. A design is a starting point you can swap at any time.
- The toolbar of the selected section has a "Change design" button, and "Large preview" in the panel opens every design side by side, drawn with your own content. Small pictures on the left let you scan them, the chosen one shows large on the right so you can read it, and one button applies it. It opens on its own when you add a new section.
- The settings panel on the left is easier to read: every setting sits in its own box, the background, the boxes and the input fields use three separate tones, and the chosen option is filled in.
- A section that is still empty (contact details without an address, for example) is shown with sample content in the design chooser, so you can judge the design before you type anything. The sample is never saved to your page.
- "Add element" now opens a window instead of a small list. Every element is shown as it will really look, with a one-line description, sorted into seven groups (text, buttons and links, images and media, lists, numbers and data, boxes and people, layout) and with a search box.

### Fixed
- The element chooser no longer shows up twice. Before, the list for above the section and the one for below it both stayed open.

---

## [3.27.0] - 2026-11-20  ·  _Minor_
**Page Builder: Phone-Only Settings and 8 New Page Templates**

### Added
- Each section can now look different on phones: heading size, text size, card gap and the number of columns have their own phone value. Leave one empty and the desktop choice stays.
- A new switch makes the buttons of a section full width on phones, so they are easy to tap with a thumb.
- Eight new ready page templates: design studio, personal portfolio, law firm, real estate office, hair and beauty salon, online course, product launch, and event or conference. The library now holds 18 templates.

### Improved
- Switch the preview to the phone view while a section is selected and the phone settings open on their own in the Design tab.
- The toolbar of the selected section now stays above every part of the page, so it is never hidden behind a sticky header or an overlay.

---

## [3.26.1] - 2026-11-19  ·  _Patch_
**Page Builder: Add Elements Straight from the Page**

### Improved
- Select a section with cards and each card shows an "Add element" button. Press it, pick the type, and the button, text or list lands in that card.
- The toolbar of the selected section has a new button that adds an element below the section.
- In the side panel each card row has a plus button and shows how many elements were added to it.
- Questions in the FAQ section now open and close in the editor preview, so you can reach what is inside the answers.

---

## [3.26.0] - 2026-11-19  ·  _Minor_
**Page Builder: Add Buttons, Text and More to Any Section and Any Card**

### Added
- Free elements in every section. Add as many headings, texts, buttons, links, badges, images, bullet lists, icon rows, big numbers, quotes, divider lines and spaces as you like above or below the content of any section, and choose whether they sit left, centre or right.
- Elements inside cards. In 20 sections with cards or rows (features, cards, bento, pricing, team, steps, FAQ, testimonials, timeline, tabs and others) each card takes its own elements: put a button in one service card, a list in another.
- The "Add element" button shows the element types as drawings. The element you pick arrives with example content, so you see it on the page straight away.
- The free section gains two element types: link and badge.

---

## [3.25.0] - 2026-11-19  ·  _Minor_
**Page Builder: Drag and Drop on the Page, Version History and a Free Section**

### Added
- Work directly on the page. Drag a section by its handle to reorder it, right-click a section for its menu, press the plus button under a section to add one there. Keyboard shortcuts cover the rest: duplicate, delete, move, undo and redo. A shortcuts list is one click away.
- Copy a section and paste it on another page of your site.
- Version history. Every publish is kept as a version (the last 12). Restore any of them into the draft with one click, then publish when you are ready.
- Free section: build your own layout by placing headings, text, images, buttons, lists, icon rows, big numbers and quotes into one to four columns. Each element shows only the settings that belong to it.
- Eight new sections, 58 in total: integrations with connecting lines, announcement bar, a header and a footer for landing pages (the footer links your privacy, terms and cookie pages by itself), empty state for 404 and coming soon pages, careers, article section and the free section.
- New designs on existing sections: a light that follows the pointer on feature cards and bento tiles, a moving border light on the featured price plan, numbers that count up as they scroll into view, a comparison table with highlighted column, and more layouts for posts, newsletter, team, logos and stats.
- Two more ready templates: an app landing page with its own header and footer, and a coming soon page.

### Improved
- A button in the top bar hides the side panel so the page fills the screen.
- The layouts of some new sections follow open-source designs under the MIT licence. Sources and licences are listed in THIRD-PARTY-NOTICES.md.

---

## [3.24.1] - 2026-11-18  ·  _Patch_
**Page Builder: A Professional Control Set and a Proper Image Library**

### Improved
- Design choices are now tiles with a small drawing that shows what each one does: spacing, alignment, width, card style, button shape and style, image ratio, pattern, animation, heading size and weight.
- On and off settings are switches. Number settings show the value with its unit above a filled slider, with one click back to automatic. Colours have a chip, a code field and a row of ready colours.
- Tabs, groups and field labels carry icons. The image field is a large preview you click, with Change and Remove on it.

### Fixed
- The image picker showed empty grey boxes for library records whose file was no longer on the server. It is now a proper library: thumbnails with names, search, upload by button or by dragging a file in, and missing files are left out.

---

## [3.24.0] - 2026-11-18  ·  _Minor_
**Page Builder: A Simpler Editor, Saved Sections and Landing Pages without the Theme Header**

### Added
- A simpler editor. Each section now has three tabs: Content, Design and Advanced. Design shows the choices you reach for most as pictures and even buttons: background swatches, pattern, spacing from S to XL, alignment, width, cards, corners and button shape. Everything detailed lives in Advanced, in groups that stay closed until you open them.
- The Add section window has a search box, categories and a small drawing of every section, so you can pick by looking. Ready templates show a live miniature of the real page before you choose.
- Saved sections. Save any section with a name and reuse it on other pages from My saved sections.
- Landing pages without the theme frame: hide the theme header, the footer or both for a single page, under Page design.
- Make this the site default: one click turns the current page design into the starting design of every new builder page.

### Improved
- Section actions (move, duplicate, save, copy the look, delete) are gathered in one menu.
- Undo keeps working after you reload the editor.

---

## [3.23.0] - 2026-11-18  ·  _Minor_
**Page Builder: Ready Page Templates, Modern Sections and Undo**

### Added
- Ready page templates. Start a company home page, a landing page, an about page, a services page, a pricing page, a contact page, a restaurant page or a clinic page in one click, then change any section.
- 12 new sections in a modern style, 50 in total: bento grid, moving logo strip, tabs, product showcase with a browser frame, testimonial wall, pricing with a monthly and yearly switch, connected steps, spotlight features, boxed call to action, number bento, questions with a side panel and an icon grid.
- Undo and redo, with Ctrl+Z and Ctrl+Shift+Z. A toolbar on the selected section moves, duplicates or deletes it and adds a new section above or below it.
- More control over the look: gradient backgrounds with two colours and an angle, background patterns (grid, dots, lines, glows), card style (outlined, filled, elevated, plain), image ratio, heading weight and letter case, heading and text font, separate spacing and alignment for phones, and an entrance animation as sections scroll into view.
- Design presets set a whole page to a coherent style in one click: Balanced, Modern, Sharp, Soft, Editorial and Bold. Copy the look of one section onto another, or onto every section.

### Improved
- The space you type above or below a section is applied exactly on desktop.
- All cards on a page follow the card style you choose, so a page stays consistent from the first section to the last.

---

## [3.22.0] - 2026-11-18  ·  _Minor_
**Page Builder: 38 Sections and Full Control over the Design**

### Added
- 26 new sections, 38 in total: page header, customer logos, free columns, timeline, single image, alternating image and text rows, image cards, pull quote, spacer and divider, announcement banner, button row, trust bar, certificates, latest posts, video, map panel, table, comparison, price list, opening hours, review score, call to action with image, newsletter signup, contact form, countdown and social profiles.
- You decide how each section looks. Set the space above and below in pixels, pick your own background, text and accent colours, put a photo behind a section and choose how dark it gets, set the corner radius, the button shape (pill, rounded, square), style (filled, outline, soft) and size, the heading and text size, the content width, the alignment and a minimum height.
- Page design: one panel sets the accent colour, corners, buttons, type sizes, spacing and content width for the whole page. Any section can still choose differently.
- The contact form and newsletter sections use the forms your site already has, with the same spam protection and privacy notice. The latest posts section follows your categories.

### Improved
- A page loads only the styles of the sections it uses, so adding more section types does not slow pages down.
- Sections you built earlier keep their look. Nothing changes until you change it.

---

## [3.21.0] - 2026-11-18  ·  _Minor_
**Page Builder: Build Pages from Ready Sections**

### Added
- A visual page builder. Open any page, choose Open the builder, and put the page together from ready sections while you watch it in your own theme: intro, services, image and text, figures, customer reviews, pricing, team, gallery, questions and answers, call to action, contact details and plain text.
- Each section has several designs and its own look settings: background, spacing, width, alignment, a link name for menu jumps, and hide on phones or on desktop. Sections can be dragged into a new order, duplicated or removed.
- Changes are kept as a draft until you press Publish, so visitors never see a half-finished page. Desktop, tablet and phone previews are one click apart.
- A page built this way can be set as the home page under Settings, Reading. That is how a company site or a landing page is made with any of the themes.

### Improved
- Pages that do not use the builder are unchanged. Turning the builder off returns a page to the theme layout and keeps its sections for later.

---

## [3.20.9] - 2026-11-17  ·  _Patch_
**Newsletter: Images and a Lead Story in the Digest**

### Improved
- The first article of the digest is shown as a lead story with a large image, a longer summary and a read link; the rest are listed with a small image. Product photos are fitted on white instead of cropped.

### Fixed
- Article images did not appear in the weekly or monthly digest. The digest now uses an email-ready JPG copy of each featured image, made once and kept on the site, because mail apps such as Outlook and Gmail do not show the AVIF and WebP files the site uses.

---

## [3.20.8] - 2026-11-17  ·  _Patch_
**Newsletter: Your Logo in Every Email and a Richer Weekly or Monthly Digest**

### Added
- Newsletter → Settings has a new Email look section where you can upload an email logo (PNG or JPG). A square icon is shown with the site name next to it; a wide logo stands on its own.

### Improved
- Without an email logo, emails use the site logo. When the site logo is an SVG, which mail apps do not show, a PNG copy is made automatically.
- The automatic weekly or monthly digest now has sections: featured articles, the most read articles of the period (from the site's own visit counts), new articles, and newly reviewed products when Product Reviews is active. An article appears in only one section, and nothing is sent when there is nothing new.
- The Automatic digest item on the newsletter dashboard now opens the digest settings directly.

---

## [3.20.7] - 2026-11-17  ·  _Patch_
**Newsletter: A Cleaner Email Design and a Working Confirmation Link**

### Improved
- Subscription, welcome, unsubscribe and new-article emails have a new, plainer design: your site's logo at the top (or its name when the logo is an SVG, which mail apps do not show), a simple heading, a square button in your brand color and a short footer. The confirmation email also shows the link as text in case the button does not work.
- Email footers now follow the site language; Turkish emails no longer end with an English footer. A reader without a name on file is greeted with a simple "Hi,".
- Templates you have not edited update to the new design on their own; templates you edited stay as they are.

### Fixed
- Clicking the confirmation link in the subscription email showed a server error. The subscription was activated, but the welcome email was not sent and the reader saw an error page. The link now confirms, sends the welcome email and shows the thank-you page.

---

## [3.20.6] - 2026-11-16  ·  _Patch_
**Social: Mastodon Posts Carry Images and Videos**

### Improved
- Mastodon posts now carry the post's image with alt text. They used to go out as plain text, and a link to a store such as Amazon showed no preview card either.
- Short videos can now be sent to Mastodon from Social & Video → Video, by hand or automatically. The post waits while the server processes the video and goes out once it is ready.
- A network now runs one upload at a time, so several videos that finish processing together no longer appear back to back.

---

## [3.20.5] - 2026-11-16  ·  _Patch_
**Social: Every Post Goes Out Once, Evenly Spaced, and Delays Show**

### Improved
- Spacing between two posts on the same network, each network's daily limit and the daily total limit now apply at the moment of sending. When a delayed queue opens, posts no longer go out to the same network seconds apart.
- A new item gets the earliest suitable time instead of being placed after the last item in that network's queue. Before, a busy queue could plan a post for Instagram two weeks ahead without saying so.
- The Queue screen has a new Queue health section: for each network, how many items are queued and late, how many can go out per day and how many come in per day. When more comes in than can go out, it says the queue grows every day and links to the limit setting.

### Fixed
- A post could be shared twice. When two background runs picked up the same queue item, one could put an already published item back in the queue; the same YouTube video could be uploaded twice. An item now changes state only from the state it was expected to be in, and a run reads the item afresh before it starts.
- Videos for Instagram Reels, Threads and Pinterest no longer fail with "timed out" after waiting their turn. The time limit for a network to finish processing a video now starts when the upload starts, not when the item was first planned.
- A video file kept on the site is no longer removed while its upload is still in progress.
- An AI request now stays within its time limit when Gemini is slow. Each fallback model used to get the full time again, so writing one image's alt text in the SEO optimizer could take over 90 seconds; it now falls back to the file-name text in time.

---

## [3.20.4] - 2026-11-13  ·  _Patch_
**Security: Pre-Update Backup Names Cannot Be Guessed**

### Improved
- The backup taken before each update used a file name made of the date and time only. The name now also carries a random part, so it cannot be guessed. Backups you create from the Backups page already worked this way.

---

## [3.20.3] - 2026-11-13  ·  _Patch_
**Security: Private Folders Keep Their Own Lock**

### Improved
- The folders that hold logs, backups, cache files and database files now each carry their own access block. Until now they were protected by the site's main rules file alone; if that file was replaced or stopped being read, the files inside could be opened from outside.
- Missing blocks are added by themselves the next time you open the panel. A rules file you placed in one of these folders yourself is left as it is.

---

## [3.20.2] - 2026-11-13  ·  _Patch_
**Trend Content: English Title Case, Shorter Angles, Steadier Competitor Search**

### Improved
- Titles and subheadings on English sites follow English title case: "Over-Ear and On-Ear Headphones vs. In-Ear".
- The angle the AI writes for each topic is a short, concrete statement of what your post should bring, instead of a sentence beginning "This article will".
- "Topics competitors cover that your plan lacks" no longer lists page furniture such as "Conclusion" or "Related posts".

### Fixed
- The competitor search sometimes came back empty and the report said no competitors were found; it now tries once more.

---

## [3.20.1] - 2026-11-13  ·  _Patch_
**Trend Content: Accurate on English Sites, Faster When an AI Model Is Busy**

### Improved
- On English sites, question words are now added after the topic ("headphones how to", "headphones vs", "headphones for") and the title is put in reading order: "over ear headphones how to clean" becomes "How to Clean Over Ear Headphones".
- Words that name a kind of post (review, guide, comparison, best) are removed from research topics, so a focus keyword such as "owala freesip review" is researched as "owala freesip".
- One-word category names ("Home", "Audio") are no longer researched once your posts have given enough topics of their own.
- If the AI does not answer for part of a research, the strongest topics of that part still reach the list, picked by rule.
- A Gemini model that was busy or silent is skipped for 15 minutes, so the following requests go straight to the next model.
- The notice shown without an AI key is one short line: "Connect an AI key for the best results".

### Fixed
- On English sites, searches unrelated to the site were listed as topics: a word such as "career" was read as "care", and a single ordinary word shared with some post title ("watch", "air") was enough for a trending search to count as a fit.
- Google sometimes completed a topic into a different word ("cat care" into "cat career"); such completions are now dropped.
- When a Gemini model accepted a request and never answered, the AI request failed after the full waiting time instead of moving to the next model. Research with an AI key could take minutes and return only a few topics.
- In the subheading plan without AI, two nearly identical questions could both be listed.

---

## [3.20.0] - 2026-11-13  ·  _Minor_
**Trend Content: Long-Tail Topics From Your Own Niche, With or Without an AI Key**

### Added
- Trend Content research now works without an AI key. Topics are picked, scored and titled by rule; the weekly automatic research runs without a key as well. With a key the AI still writes the title and an angle for your site.
- Opportunity score (0 to 100) on every topic, built only from evidence: niche fit, how long the search is, whether it asks or compares, how early Google completes it, how many separate searches led to the same topic, and whether it shows in Search Console.
- Subheading plan without an AI key: what people search on the topic, with repeats and noise removed, put in reading order (what it is, how, why, which one). Headings that ranking pages use fill the gaps.
- Filter the topic list by intent: how-to, definition, comparison, list, buying, informational.
- A box on the page shows which topics the research asks Google about, so you can see what your niche looks like to the system.

### Improved
- Research seeds come from what your site actually writes about: your focus keywords, tags used by several posts, word pairs that recur in post titles, and categories that have posts. Before, category names alone were asked to Google, which brought back unrelated searches.
- Each seed is asked with more question words (how, what, why, best, which), so more long-tail searches come back.
- Searches that are not post topics are dropped: local and for-sale searches, school homework and exam questions, downloads, spelling and lyrics. Searches outside your niche and broad two-word searches no longer reach the list.
- One strong topic can no longer fill the whole list; topics from different seeds are mixed.
- Trend Content has a new layout: a large box with the number of topics and their split by intent, four number boxes beside it, then topic cards with the score, the search phrase and where it comes from.
- Your own subheading is typed into a field in the page instead of a browser prompt.

### Fixed
- Topics found through Google's completions showed a number such as "120+" that was not a search volume. Numbers are now shown only where they are measured: Search Console impressions and the daily trend list.
- If Google's suggestion service cannot be reached, the research says so and can be repeated, instead of being recorded as finished with almost no topics.
- Categories without posts were used as research topics.

---

## [3.19.0] - 2026-11-13  ·  _Minor_
**ZeroTrack: Bot Traffic Found, Left Out of the Numbers and Blocked in One Click**

### Added
- ZeroTrack finds bot sources on its own. When every visit from a referring site is a single page, each from a different IP address, from one kind of device and without a single click, that site is treated as a bot source.
- Bot visits are left out of every number on the overview and out of "Where visitors come from". They are listed in a new "Bot traffic" section with how many visits, how many IP addresses and over which days.
- "Block on the site": requests arriving with those referrers are refused before a page is produced. It needs no extra service, does not affect visits without a referrer and can be removed at any time.
- With Cloudflare connected, "Block at Cloudflare" sets a security rule in one click: visitors arriving with those referrers go through Cloudflare's challenge, so bots never reach your server. Your own rules are left alone.
- Without Cloudflare, the section tells you what to do next: set Cloudflare up, or connect the account if your site already uses it.
- "Not a bot" puts a source back into the numbers if it was marked by mistake.
- Overview: a bar shows how sessions entered the site (search engines, social networks, direct, AI assistants, other sites), each session counted once.

### Improved
- ZeroTrack overview has a new layout: a large box with page views and the chart, three boxes beside it for unique visitors, sessions and bounce rate, then sources, most read posts, trends, devices, countries and social networks as cards.
- Earning pages follows the same layout: total conversions with their split by kind in the main box, four number boxes beside it, and what is being measured in one row.
- Percentages follow the panel language (%8,6 in Turkish, 8.6% in English).

### Fixed
- On Earning pages the AdSense source card broke when it carried a button: the text and the button wrapped into each other.

---

## [3.18.0] - 2026-11-13  ·  _Minor_
**ZeroTrack Analytics: Clearer Charts and Correct Social Numbers**

### Added
- ZeroTrack overview: a new chart with page views as a line and unique visitors as a dashed line. Hover it on a computer or touch it on a phone to read a day's numbers.
- ZeroTrack settings: download the daily numbers (page views, unique visitors, sessions) as a CSV file.

### Improved
- Top pages show the post title instead of the raw address, and long lists show the first eight rows with the rest one click away.
- Earning pages: each page's conversions are drawn as one segmented bar by kind, with the breakdown on hover, instead of a line of text.
- Countries are written by name, and numbers follow the panel language (1.604 in Turkish, 1,604 in English).
- The privacy note and the source cards became single lines with the details behind a question mark.

### Fixed
- Visits from Pinterest and Reddit were counted as X in "From social media", because their addresses contain the letters of X's short link domain. Sources are now matched by the whole domain name.
- On a phone the "How posts are trending" rows ran past the edge of the card; they now stay inside it.
- Links in the top pages list opened the wrong address on sites installed in a subfolder.

---

## [3.17.0] - 2026-11-12  ·  _Minor_
**Content Studio, Reworked from Start to Finish**

### Added
- AI Draft: choose the tone, length and language for each draft on the form. Until now only the defaults under Settings were used.
- AI Draft: while the draft is being written the panel shows a waiting state with the elapsed time; when it is ready you see the word count and a "Write again" button.
- Content Queue > Import: connect a Google sheet right on the card. Paste the sheet's address, enter the API key and the tab name. There was no screen for these settings before.
- Confirmations across the admin panel (delete, clear, activate and similar) now open in a small window on the page instead of the browser's own alert.

### Improved
- Content Studio home: four ways to create at the top (new post, AI draft, Content Wizard, Trend Content), then the next step, four numbers and the calendar. Three overlapping readiness lists became one list that shows only what is missing.
- The studio menu is a row of tabs above the page instead of a side rail, so every studio screen has more room. Tab names now match the page titles.
- Content Wizard: the notes under each field moved behind a question mark next to the field name.
- Trend Content: the dense information line became four number tiles with the details one click away.
- Bulk Plan: the n8n connection details fold away until you need them.

### Fixed
- With the Recipe Card plugin switched on, the wizard treated every site as a recipe site and could write recipe-style posts on a tech or personal blog. The content type now follows the theme; the plugin decides only on a general-purpose theme that already has recipes.
- The reschedule window in Bulk Plan was English only; it now follows the panel language.

---

## [3.16.0] - 2026-11-12  ·  _Minor_
**A Quieter Admin Panel: Less Text, the Same Tools**

### Added
- A new admin home screen: four number tiles, this week's tasks in three columns (to do, up next, done), a visit chart with a period switch and one activity card with tabs for recent posts, drafts, most read and comments.
- Tasks move to "Done" with the tick or by dragging the card. The reason for a task, how long it takes, the AI suggestion and "Not for me" open from the question mark on the card.
- Upkeep items (backup, broken links, missing search descriptions, drafts) sit in the "Up next" column as one-line cards that open the right screen.
- Themes: "Preview" opens the theme inside the panel with your own content, with desktop, tablet and phone sizes. Your site does not change while you look; visitors and your other tabs keep seeing the active theme.
- Themes: a "Demo" button on each card opens that theme's live demo site in a new tab.

### Improved
- Less text on every admin screen: the sentence under a page or section heading and the description beside a setting now open from a small question mark next to the name. Hover on a computer, tap on a phone.
- Dashboard notices (update available, email not sending, last year in titles) are one line each: a short title, a question mark for the details and one button.
- Traffic and Distribution: each automatic channel is a box with its name, last result and on/off switch; the check-up and the feed addresses sit side by side.
- Indexing is now a step-by-step wizard: only the next unfinished step is open, the others are single lines with their state.
- Backlink tasks of the week fold the same way: the first task is open, the rest are one line each.
- Plugins: cards show the name, version and state; the description opens from the question mark.
- AI Visibility: explanations moved behind question marks and empty cards say one short thing.
- Activating a theme or going back to the previous one asks in a small window on the page instead of the browser's own alert.
- Cloudflare setup folds into steps the same way, and buttons across the panel keep their label when you hover over them.

---

## [3.15.0] - 2026-11-12  ·  _Minor_
**Growth Assistant: Five Tasks a Week, Worked Out from Your Own Site**

### Added
- The admin dashboard opens with "This week's tasks": up to five tasks picked every Monday from your own site's records. Each one shows the numbers behind it, how long it takes and one button that opens the right screen.
- With Search Console connected, the assistant finds searches where you rank just below page one and the post that shows for them, posts on page one that nobody clicks, posts whose search clicks are falling, and two posts competing for the same search.
- It also watches the site itself: posts that link to no other post, categories with no new post for two months, how long since the last post, posts that got no search visit in 90 days, the week's backlink task and posts without a search description.
- Mark a task done, say it is not for you, or undo. A task disappears by itself when its cause is gone. A finished task is not suggested again for eight weeks.
- Suggestions next to a task, written with your own AI key: three titles and a search description for a post that is not getting clicks, what to check in a post that is losing visits, five topics for a quiet category.
- "Coming up" shows the tasks waiting behind this week's list.
- An optional email every Monday with the week's list. It is off until you switch it on under the card.

### Improved
- The five setup steps (site name and description, logo, first category, first post, password) are now assistant tasks; the separate setup card is gone.
- The week's backlink task is part of the same list instead of a card of its own.
- Free edition: the first task of the week is shown in full; the others show only their kind until you move to a paid plan.

---

## [3.14.0] - 2026-11-12  ·  _Minor_
**Your Own Admin Sign-in Address, Pinterest Video Pins, Store Links on Five Networks, an Ad Label**

### Added
- Settings, Security: an admin sign-in address of your choice. While it is set, /admin/login.php and the forgot-password page answer "not found" unless the browser came through your address first; password reset links from email keep working. If you forget the address, an empty file named .open-admin-login in the config folder opens the usual sign-in again.
- Social & Video: short videos can be sent to a connected Pinterest account as video pins, with the video's own cover.
- Social & Video, Settings: an ad label (for example "Reklam | Amazon") written at the start of every post text and title. In Türkiye this is what the advertising regulation asks of anyone promoting products for a commission.
- The "where a link click goes" choice (post or store) now also covers Facebook, Threads, Bluesky and Mastodon, not only Pinterest.

### Improved
- With store links on, a comparison or guide post that has no product of its own links to the first reviewed product mentioned in its text, and the share carries one link instead of two.
- Connection steps for YouTube, Facebook, Instagram, Threads and Mastodon rewritten against the current Google and Meta screens.
- YouTube connect always shows Google's account chooser, so the account open in the browser is not picked silently.
- Instagram connect no longer asks for the app ID and secret again when both are saved.

### Fixed
- Facebook: a Page owned by a business portfolio could not be connected ("no managed Page found").
- A space or slash pasted at the end of an app ID made Google and Meta reject the connection; IDs are now trimmed on save.
- Video links sent to Instagram and Threads expired after three days, so a queue spread over a longer time failed.

---

## [3.13.0] - 2026-11-11  ·  _Minor_
**AdSense Readiness Measures Search Demand, a Weekly Backlink Assistant, a Clearer Affiliate Theme**

### Added
- AdSense Readiness has a new first step, "How search engines see the site". From your own visit log it measures visits from Google per day, the share of posts that get at least one search visit, and whether Google shows the site less than other search engines. While Google sends less than one visit a day the verdict is never "ready", however complete the rest of the checklist is.
- "Narrow the showcase" screen in AdSense Readiness: lists posts with no search visits and archives or restores them in bulk. An archived post keeps its address and internal links keep working; it leaves the home page, categories, search, related posts, the feed and the sitemap, and its page is marked noindex. Content and dates are not changed.
- Posts have a new visibility, "Archived", in the editor.
- Traffic plugin, Backlinks tab: a weekly assistant. It picks a few step-by-step tasks for your site's language and topic (Turkish communities and news platforms for Turkish sites; subreddits, journalist requests and directories for English sites), shows how long each takes, and tracks done and skipped tasks. Repeating tasks come back when due.
- Backlink assistant drafts: with AI set up, each task can draft a profile text, a community answer or a pitch email from your site's own details. The assistant never posts anywhere for you.
- Dashboard: a "This week's backlink tasks" card when the Traffic plugin is on.

### Improved
- Affiliate theme 1.10: the "Check price" button on product cards is a filled 44 px button, the lead slide shows its "Read full review" button as soon as the page opens, and on phones the buy bar is visible from the first screen of a review.
- Affiliate theme: a neutral white background with pink kept for scores and buttons, darker secondary text, larger card titles, labels in regular sentence case and plain rank numbers.
- Settings, Social Media is split into two inner tabs, Profiles and Bio page.

---

## [3.12.0] - 2026-11-11  ·  _Minor_
**Bio Page for Every Site, Managed From Settings**

### Added
- Settings, Social Media now has a Bio page section: turn the page on or off, pick one of five looks, choose the accent color and tick what the page shows (social icons, website button, your links, latest posts). The page lives at /bio and works with any theme.
- Turning the bio page on from Settings also activates the Social plugin when it is off, so there is no separate step.
- Bio page: a new "Solid color" look that fills the page with your accent color.

### Improved
- The Settings section and the Bio page editor under Social read and write the same settings; links, their order, click counts and the QR code stay in the editor.
- Bio page: without a color of its own it now follows the primary color of the active theme, buttons pick a readable text color on light accent colors, and section titles are set in regular sentence case.

---

## [3.11.0] - 2026-11-11  ·  _Minor_
**Seven Themes Redesigned, Each With Its Own Typeface and Shape**

### Added
- Crypto theme 3.0: a price strip tinted by the day's move, a market map with a price table, real coin icons, step-by-step guides and a risk note on articles.
- News theme 4.0, for a blog that covers the news of one sector: the lead headline sits on a color panel beside its cover, an "On the agenda" list runs next to the second row, and headlines use the serif of the reading text while menus and labels stay sans.
- Finance theme 3.0: a mint lead band, topic boxes with a one-line description each, and a calculator block with three tools (savings growth, loan installment, 50/30/20 budget). Headings are set in a slab serif.
- Pets theme 2.0: a full-width yellow lead band with a tilted, framed photo, round species photos that open their category, a "how old in human years" tool and a vet note box. Headings use a rounded typeface and every corner is soft.
- Tech theme 4.0: a lead grid that mixes photo tiles with flat color tiles, a password strength checker block, wide headings and sharp corners.
- Entertainment theme 2.0: a dark band with upright posters, condensed poster-style headlines, star rating and five reactions under each post, and a "pick one for me" block that draws a random post.
- Minimalist theme 2.0: the site description opens the home page in large serif type, the lead story shows its text before its image, and posts follow as a quiet index with small images. Black and white with a single accent color, square corners.

### Improved
- The seven themes no longer share one look: each has its own heading typeface and its own corner shape, from square (Minimalist, Tech) to fully rounded (Pets). Card corner radius and both fonts can still be changed in the customizer.
- Updating to the new versions keeps saved theme settings: colors, fonts, menu and sidebar choices and footer texts carry over.
- When you pick a light primary color, buttons and links that use it now choose a readable text color on their own.

### Fixed
- Sidebar designs "boxed", "clean", "cards" and "dark": a theme's colored newsletter box lost its background and its text became hard to read.
- Sidebar "pill" title style: the title text could blend into its background in some themes.

---

## [3.10.0] - 2026-11-10  ·  _Minor_
**New News Theme: A Newspaper Front Page**

### Added
- News theme 3.0, rebuilt from scratch for news sites. The top bar shows the date and the latest headlines; below it sit a centered masthead and a menu row between thin rules. On phones a strip of sections scrolls sideways under the menu.
- News theme, home page: a front package with the lead story's headline and summary beside a large photo, two stories next to it and a row of four below; then the latest stories, section blocks, a "Don't miss" pair, an "In brief" list of short headlines, a dark "Featured" band, a numbered most-read list and a newsletter band. Stories already shown higher up are not repeated while fresh ones are left.
- News theme, footer: the masthead with today's date, a section index listing each section's latest headlines, a short description with About and Contact buttons, and the legal links.
- News theme: an article page with a clear byline, update time and photo caption, an opinion row for sites with an opinion or column category, and an 18-story sample pack with its own cover illustrations.

### Improved
- News theme updates keep your saved settings: colors, fonts, menu layout, sidebar choices, breaking-news banner and footer texts carry over to the new design.

---

## [3.9.0] - 2026-11-10  ·  _Minor_
**New Tech Theme, Cleaner Legal Pages in Every Theme**

### Added
- Tech theme 3.0, rebuilt from scratch for technology news sites. Home page: a cover mosaic with headlines set on the images, topic circles you can tap to open a category, a rotating bar of the latest headlines, a numbered most-read band and a newsletter band.
- Tech theme, post page: the text runs as wide as the cover image; the contents box shows how far you have read; once you scroll, a slim bar keeps the site logo (links home), the post title (back to top), search, light/dark switch and the menu within reach.
- Tech theme: designed sidebar boxes (most read, categories, tags, newsletter), a four-column footer and its own legal page with a contents rail that marks the section you are reading, numbered sections and a print button.

### Improved
- Legal pages in all themes follow the theme's colors in light and dark mode, show one contents list and one number per section, keep wide tables inside a scrolling box on phones and no longer repeat the page title at the top of the text.
- Theme updates now remove files the new theme version no longer uses. Copying an update never deleted anything, so a leftover section file from the old version could take the place of the current one.
- Sticky contents box: when a theme has a bar above a sticky header, the box now stops below the header instead of sliding under it.

### Fixed
- Personal theme legal pages showed two contents lists and numbered each heading three times ("01 1. Cookies"); on phones a table pushed the page sideways and the section numbers were hard to read in light mode.
- Legal pages in the shared template left a white block in dark mode, and the Entertainment theme printed a white title on a white background.
- Sample content: when a demo pack's cover images change, they get new file names, so visitors no longer see the old images from the browser or CDN cache.

---

## [3.8.0] - 2026-11-09  ·  _Minor_
**Phones: Tidy Headers, No Zoom on Forms, Steady Archive Pages**

### Improved
- All themes, phones: tapping a search, newsletter or comment field no longer zooms the page on iPhone. Safari zooms in on fields with text smaller than 16 px and stays zoomed; form fields are now 16 px on screens up to 900 px wide.
- All themes, phones: the cookie banner no longer covers the open menu. It steps aside while the menu is open, comes back when the menu closes, and takes less room on small screens.
- Header on phones: the search, theme and menu buttons always sit at the right edge. When the logo was an image (seen on Lifestyle, News, Entertainment and Finance sites), the buttons stood right next to the logo and the right half of the header stayed empty.
- Archive pages (category, tag, author, search) keep still while they load. The above-the-fold styles written into the page are now collected separately for the home page, archive pages and posts; archive pages used to miss theirs and jumped on desktop (layout shift measured at 0.87).
- Older iPhones and Macs (iOS 15 and earlier) show post images again: when the browser cannot open an AVIF image, it switches to the WebP copy saved with the upload.
- Affiliate theme on phones: a review page opens with the product name, brand and score, followed by the photo and the buy button. The name used to sit below the photo, thumbnails and share buttons, about one and a half screens down. Small labels are 12 px, slider dots have a larger tap area and the home search box shows its full placeholder on narrow phones.
- Travel theme on phones: the header is shorter and the Popular Destinations row fits the screen; the third continent was cut off at 390 px.
- Finance theme on phones: the three figures under the home page heading sit in one row instead of breaking into a misaligned second line.
- Tech theme on phones: a long site name wraps onto two lines instead of ending in an ellipsis.

### Fixed
- Recipes theme: the About page showed broken images for its recipe section covers and requested a background image that does not exist, leaving two errors on every visit.
- Pets theme: the post image viewer no longer leaves an empty image in the page, and its close button is labelled in the site language.
- Image sizes: when a card shows the medium size of an image, the size list no longer repeats the same file with two different widths.

---

## [3.7.0] - 2026-11-09  ·  _Minor_
**Site Trust: Honest Pages, Clean Alt Text, No Ads on Empty Screens**

### Added
- AdSense Readiness, three new checks: Template claims (theme sentences on About, Contact and FAQ that the site cannot back up), Image alt text (alt text that reads like an image-generation prompt) and Title template (titles ending in the same phrase or carrying a year). Each one lists the affected posts and links to the editor.
- Content quality gate: before publishing, a post gets a warning when its title contains a year, when its title ending repeats the pattern of three or more published posts, or when an image alt text reads like a prompt. Publishing is not blocked.

### Improved
- Recipes and Travel themes: About, Contact and FAQ pages no longer print ready-made first-person claims ("every photo is shot in our kitchen", "thousands of subscribers", camera brands, a fixed number of authors). When the page has content in Pages, that content is the page; otherwise the page shows the site's own data: authors, sections and recent posts.
- Recipes theme: newsletter boxes use a neutral line ("Get new recipes by email. Unsubscribe at any time.") instead of claiming thousands of subscribers.
- Imported posts: the import template now asks for alt text that describes what the image shows, and alt text is cleaned on publish so lighting, camera and "no text, no logo" phrases from the image prompt do not reach the page.
- AdSense Readiness: when the host blocks requests named Googlebot from its own server (a common fake-bot shield) while the AdSense crawler gets through, the check reports it as information with a Search Console test link instead of a failure. When a manually placed ads.txt file declares a different publisher ID than the page, the check says which file to fix.
- Mobile first paint, all themes: the shared mobile header stylesheet is written into the page instead of being fetched as a separate file. On phones it was the only stylesheet that held back the first paint, costing one extra server round trip.
- Home page sliders no longer jump while the page loads: the shared hero slider keeps slides on top of each other from the first paint, and the Affiliate product slider gets its layout rules with the page. Before, every slide showed stacked until the stylesheet arrived (layout shift up to 0.9 on desktop).
- Accessibility: footer legal links have a 32 px tap height on phones and stronger contrast, the form privacy note is easier to read, share buttons in the Minimalist theme and search buttons in the Lifestyle theme have names for screen readers, the Finance reading progress bar is labelled, Lifestyle footer headings follow the page heading order, and the Trends newsletter band and Affiliate review shelf no longer use ARIA roles their elements cannot carry.

### Fixed
- Ads are no longer loaded on screens without publisher content: 404 and 410 pages, maintenance, site search, login and account screens. The AdSense code pasted into the header used to load there too, which AdSense policy does not allow.
- Links inside posts that point to a post not yet published (draft, scheduled or waiting in the content queue) or removed with 410 are shown as plain text until the target goes live. Readers and search engines used to land on 404 pages.
- Travel theme: the FAQ sidebar and the hero slider no longer link to demo destinations that do not exist on the site (404), and the hero slider no longer shows demo author names.
- Personal and Affiliate themes: the e-mail icon in the social links opens the mail app. The address was written without mailto: and produced a broken link on every page.
- Travel and Recipes themes: live search results are built so that the page source no longer contains half-written link addresses that crawlers reported as 404.

---

## [3.6.2] - 2026-11-07  ·  _Patch_
**Affiliate Article Header and Sidebar**

### Improved
- Affiliate theme, articles: the cover image sits beside the title in a fixed frame instead of full width under it. Tall cover images used to push the first paragraph a whole screen down.

### Fixed
- Affiliate theme, article sidebar: the author card, share buttons, table of contents and other widgets are styled as on product reviews. Share icons used to render hundreds of pixels wide and the contents list as plain text.

---

## [3.6.1] - 2026-11-07  ·  _Patch_
**Affiliate Home Page Fixes**

### Fixed
- Affiliate theme, newsletter strip: the privacy note sits on its own line under the form. It used to squeeze the heading into a narrow column, one word per line.
- Affiliate theme, Latest reviews: the card count rounds to full rows of four, so no single card is left alone on a second row.

---

## [3.6.0] - 2026-11-07  ·  _Minor_
**Topic Icons for Categories and a Tidier Affiliate Home Page**

### Added
- Categories get topic icons: a set of 107 line icons (kitchen, home, smart home, audio, fitness, pets, travel, money and more) ships with jekcms and loads from your own site. A category without a chosen icon gets one that fits its name, in English or Turkish, so no theme shows a bare letter any more.
- Pick the icon in Categories → edit, or for all categories at once in Customize → Home page → Category icons. Both use a searchable picker and write to the same place, so a choice made in one shows in the other. An uploaded category image still takes priority.

### Improved
- Affiliate theme, Latest reviews: equal compact product cards, four in a row, instead of one oversized lead card that took half the screen. On phones the cards scroll sideways in a single strip.
- Affiliate theme, Latest articles: two columns of horizontal rows with a small image beside the title and summary. Tall pin covers used to make each card half a screen high.
- Affiliate theme, newsletter section on the home page: a single slim strip with the form beside the text instead of a large box.

---

## [3.5.0] - 2026-11-06  ·  _Minor_
**Link-in-Bio Page With Blocks, Click Statistics and a QR Code**

### Added
- Social → Bio page: a tab of its own for the single link in your Instagram, TikTok, YouTube and X profiles. Build the page from blocks and put them in any order: website button, link, product list, latest posts, featured post, newsletter form, heading, text and social icons. A phone preview sits next to the editor.
- Links can be highlighted, and they can open and close on set dates, so a seasonal page appears and disappears without anyone touching the panel. Each block can be shown in every language or in only one.
- Four looks (band, minimal, cards, dark) in the site's colour, with the site logo. The page loads nothing from outside services.
- Views and clicks for the last 30 days, broken down by channel and by link. Choose the profile a link is for and the page builds it with the channel code; clicks on products carry the code on to the affiliate tag.
- QR code of the profile link, ready to download for posters, cards and packaging.

### Improved
- Affiliate theme, Highest scores cards line up: score, badge, image, title and category sit at the same height on every card. Short badges used to sit next to the score and long ones below it, which pushed images and titles out of line.
- Affiliate theme on wide screens: newsletter headings no longer break with loose line spacing, the second newsletter and the repeated stats are hidden when the page already shows them, footer links stay on one line with their counts, home page categories use the category colour instead of a letter badge, and slider product photos no longer show a white box.

---

## [3.4.0] - 2026-11-06  ·  _Minor_
**Affiliate Theme Rebuilt for Phones**

### Added
- Affiliate theme, product reviews on phones: a buy bar slides up from the bottom once the top buy button scrolls out of view, with the product name, score and the store button. It steps aside when the footer comes into view.

### Improved
- Affiliate theme on phones: a product review now opens straight into the review. The sidebar with the score, buy button and newsletter used to come first, so readers scrolled more than two screens before the first sentence.
- Category, search, tag and author pages list reviews as compact rows with a small image beside the text. A category of eight reviews went from eight screens to about two.
- Home page on phones: the stats strip sits on one line, categories show in two columns, featured cards put the title under the photo instead of over it, and the hero slider uses readable text sizes and a larger product image.
- The comparison table keeps the first column in place while the products scroll sideways. Its buttons, and those of the best-of list, pros and cons, specs and FAQ boxes, now use the theme colour instead of the plugin's default blue.
- Headings inside reviews have tighter line spacing, the duplicate newsletter and repeated stats are hidden, and the menu has a single close button.
- Social → link-in-bio page redesigned: the site logo on a band in the brand colour, a search box that finds an item by its number or name (the number from a video), category filters and bigger item numbers with a Check price label on every row. A link like /bio?item=37 opens the page on that item. The logo used to show as a letter on sites whose logo is stored as an icon or a generated SVG.

### Fixed
- Site icon: /favicon.ico and /favicon.svg now serve the icon uploaded under Settings → Branding. The package's own favicon.svg (the jekcms mark) was served instead, so browsers, Google results and link previews showed the jekcms icon on sites that had uploaded their own.
- Social → Connections → Facebook: when the account manages several Pages, the Page matching the site's name or domain is chosen. It used to take the first Page in the list, which could be another site's Page.
- Affiliate theme default texts no longer say the products are tested hands-on.
- Affiliate theme, About page: when the page has no content of its own, the fallback text now describes a review site (what it covers, how reviews are put together, how the site is funded). It used to show a personal-journal text about software and productivity.

---

## [3.3.0] - 2026-11-05  ·  _Minor_
**Short Videos From Product Reviews**

### Added
- Product Reviews → edit a product: when the site is connected to the video server (Social → Video), a Product video box appears. It makes a vertical infographic video from the review's own features, pros and cons, spec table and score, with a matching cover. Prices are never shown in the video.
- Three templates (Burst, Grid, Poster). Choose one, or all three: the script and narration are written once and used in three different designs, so each network can get its own version of the same product.
- Finished product videos appear in Social → Video with the post videos, ready to preview, download and send.

---

## [3.2.0] - 2026-11-05  ·  _Minor_
**Affiliate Channels, Cleaner Click Counts and Products in the Link-in-Bio Page**

### Added
- Affiliate Links → Programs: add a separate tag for each channel (for example yt=yoursite-yt-20). Share a /go/ link with ?c=yt and that channel's tag is used, so your Amazon report shows which channel brought the sale. The click log records the channel as well.
- Social → Settings → Link-in-bio page can now list your latest product reviews with their numbers. When a short video says "item 12", viewers find it there. Give the profile link as /bio?c=ig and the buttons carry the Instagram tag.
- REST API: new /api/v1/products endpoint to list, create, update and delete product reviews. Store links are mapped to Affiliate Links on save, exactly as in the panel.

### Fixed
- Affiliate click counts no longer include page scanners: a visitor opening more than three different links within ten seconds, link-preview HEAD requests and browser prefetches are counted as bots. The redirect still works for them.

---

## [3.1.1] - 2026-11-03  ·  _Patch_
**One Clean Screen for AI Settings**

### Improved
- Settings → API now shows every AI provider in one list, each with its own logo. Open a row to enter its key, pick a model and test it. The order of the list is the fallback order.
- Choose a default separately for content writing, helper jobs (SEO titles, alt text, social captions) and images.
- The separate key fields, the extra open-model block and the second Gemini model box are gone; quotas and usage statistics sit at the bottom under Usage and limits.
- The OpenRouter key for image generation is now entered in the same list instead of the AI Images settings.

---

## [3.1.0] - 2026-11-03  ·  _Minor_
**AI Pool: Open Models and Automatic Fallback**

### Added
- Settings → API has a new AI pool. If the default provider runs out of quota, is overloaded or cannot be reached, the request moves to the next connected provider. You set the order by dragging or with the arrows.
- A provider that fails is moved to the back of the order for 10 minutes, so requests do not keep waiting on it.
- New providers for open-weight models: DeepSeek, Qwen (Alibaba Cloud), Kimi (Moonshot AI), GLM (Z.ai), MiniMax, Mistral, OpenRouter, Cerebras, NVIDIA NIM, Hugging Face and Together AI. Several have a free tier.
- Own endpoint: connect any OpenAI-compatible address, such as Ollama, LM Studio, vLLM or your own gateway. A key is optional.
- Fetch models: each provider card lists the models your key can use, straight from the provider.

### Fixed
- When the default provider has no key but another provider does, the writing screens no longer report that AI is not connected.
- Provider error messages no longer show your API key in the AI usage log.

---

## [3.0.7] - 2026-11-03  ·  _Patch_
**Better Phone Layouts Across Themes**

### Fixed
- Recipe theme: on phones the author, share, newsletter and table of contents boxes no longer appear as a narrow column before the article.
- Health and Travel themes: a text site name (no uploaded logo) no longer turns into a squashed line or disappears in the header on inner pages.
- Pets theme: the menu button now sits at the right edge of the header.
- Trends, News, Entertainment and Minimalist themes: the site name in the header is no longer cut off as early, and the Trends dark mode switch takes less space.
- Trends theme: article and archive images are landscape on phones instead of tall strips; page headers no longer show a half background panel.
- Minimalist theme: sidebar widgets on phones take the full width in one column.
- Personal, Lifestyle and Finance themes: removed the scroll hint on phones, put the article details on one line, and the breadcrumb no longer breaks word by word.
- Travel theme: the contact page no longer shows a broken image when no demo images are installed.
- The "Replying to: Cancel" chip in comment forms no longer shows before you click Reply.

---

## [3.0.6] - 2026-11-03  ·  _Patch_
**Redesigned Featured Sliders and a Simpler Licence Screen**

### Improved
- Every slider layout was redrawn: the slider no longer touches the menu, side panels lost their heavy frame and shadow, and the overlapping card in the magazine layout is gone.
- The scattered dots, bars, counter and arrows are replaced by one navigation strip (slide number, progress and arrows) that sits in the same place in every layout.
- Portrait images, such as tall recipe cards, are no longer cropped in wide frames, so the text printed on them stays readable.
- Each theme draws the slider in its own style: the recipe theme uses a tall photo frame, and the finance rail uses thin dividers instead of thick grey bars.
- The licence agreement screen now has three plain steps (what to know, the full text and acceptance) on a light page with dark mode support.

### Fixed
- The "Decline and sign out" button on the licence screen now signs you out; before, it only reloaded the page.

---

## [3.0.5] - 2026-11-03  ·  _Patch_
**Google Console Gets a Setup Wizard**

### Added
- A five-step setup wizard asks which Google services you use (Search Console, Analytics, Tag Manager, AdSense) and only sets up those. Choosing "Not yet" shows how to open the service.
- Before connecting, the wizard walks through each Google screen, including the "Google hasn't verified this app" warning and exactly where to click to continue.
- After connecting, the Search Console property, Analytics property and AdSense account that match your site are selected automatically; the Analytics measurement ID and AdSense publisher ID are read from Google.

### Improved
- Google is asked only for the permissions of the services you chose, so the consent screen is shorter.
- The panel shows only the tabs and summary cards of the services you use.

### Fixed
- The connection screen described the jekcms Google app as verified while Google's review was still in progress; it now says so plainly.

---

## [3.0.4] - 2026-11-02  ·  _Patch_
**Visitor Data Stays on Your Server, and a Tool for Privacy Requests**

### Added
- Libraries a theme or your own code loads from cdnjs, jsDelivr or unpkg are now downloaded once by your server and served from your own domain, the same way Google Fonts already were. Visitors' browsers no longer contact those CDNs, so their IP addresses do not leave your server.
- A Personal data requests page under System finds everything stored about an email address (comments, contact messages, newsletter, contact records, form submissions, orders), downloads a copy as JSON and erases what can be erased. Orders and consent records are kept and the reason is shown.
- Comment, contact and newsletter forms in every theme now show the same short privacy notice with a link to your privacy notice page.
- Newsletter sign-ups now keep a record of the notice shown, the page and the time, and the moment the confirmation link was clicked, so you can prove how consent was given.

### Improved
- Google reCAPTCHA loads only when a visitor starts filling in a form, not on every page view, and a line under the form says so.
- Commenter avatars come from your own site by default; Gravatar can be turned on under Settings → General → Discussion, and the privacy notice then mentions it.
- YouTube previews are served from your server; YouTube is contacted only when a visitor presses play, and the preview says so.
- Newsletter consent boxes now ask for exactly one thing: receiving the newsletter. Contact forms no longer ask for consent they do not need.
- New installs start with newsletter open and click tracking off. The privacy notice generator now covers Gravatar, YouTube and newsletter tracking as they are actually set up.

### Fixed
- On sites without the cookie banner, the Google preferred-source button loaded Google's script without asking; it now shows a plain link instead.

---

## [3.0.3] - 2026-11-02  ·  _Patch_
**AdSense Readiness Becomes a Step-by-Step Guide**

### Added
- AdSense Readiness now walks you through six steps: content, legal pages and contact, authors, technical setup, AdSense code and applying. A summary at the top shows your score, progress across the steps and the next task to do.
- Every open item explains why it matters and lists what to do in plain steps, with a button that opens the exact screen that fixes it: the right settings tab, the author's own profile, the privacy page editor or the category being edited.
- Items that concern several posts, categories or authors open a list where each row goes straight to its edit screen.
- When the privacy policy is missing Google's required advertising disclosure, a ready-made paragraph in the site's language is shown with a copy button.
- New measurements: legal and contact links in the menus, mobile layout, empty pages, page response time, broken links, the site icon and the last 30 days of traffic from ZeroTrack.
- The apply step lists what cannot be measured, such as submitting the sitemap, opening the AdSense account and requesting review, and lets you tick each one off. The publisher ID step ticks itself when the code is found on the site.

### Fixed
- On older installs without the author job title field, the whole author check failed to run. It now measures what exists.
- The policy scan showed internal group names and gave every hit the same security-content explanation, even for a place name in a travel post. Groups now have readable names and each hit is explained in context.
- Some readiness texts used shouting capitals or internal setting names; they now speak plainly.

---

## [3.0.2] - 2026-11-02  ·  _Patch_
**Newsletter and Analytics Pages Join the New Look**

### Improved
- Every newsletter page now follows the panel's new look: campaigns, subscribers, campaign results, templates, appearance and settings. Status shows as a small dot instead of a coloured badge, and filters sit in one compact row.
- Newsletter settings use on/off switches and save from a bar that appears when something changes. Day of month and weekday only show for the digest frequency you picked.
- Setting names in the newsletter speak plainly: Confirmed sign-up, Count opens, Count clicks and Emails per round, each with a one-line explanation.
- Draft campaigns open in the editor from the list; sent ones open their results.
- ZeroTrack has three tabs: Overview, Earning pages and Settings. Earning pages and Settings use the same cards and switches as the overview.

### Fixed
- On sites where the newsletter was installed before template protection existed, saving an email template or applying an email design failed. The missing field is now added on first open.
- The "All" count on the campaigns and subscribers lists showed only the filtered number.
- In Turkish, the error shown when an email design could not be applied left out the reason.

---

## [3.0.1] - 2026-11-02  ·  _Major_
**A Calmer Admin: One Design Across the Whole Panel**

### Added
- Social & Video has its own Audio summary & podcast tab. AI writes a short spoken summary of a post (about 1, 2 or 3 minutes) using only what the post says, and it is read aloud with Google Gemini, OpenAI or ElevenLabs. The player at the top of the post can play, skip 15 seconds and change speed, and the post's structured data tells search engines that it has audio.
- Narration runs in the background: you can leave the page, and when you come back the post shows that it is still being narrated, so it is not started twice. On sites that use the jekcms video service, audio is saved as MP3.
- You can add more than one Gemini key for narration. When one key's daily quota runs out, the next one is used. If a key is rejected, the page says so and lets you enter a new key right there.
- Social & Video > Video: a finished video can be made again in another style or deleted. Posts that already have a video are marked in the post list. Title, description and hashtags each have their own Copy button, hashtags are written without # and separated by commas, and the post's category is shown under its title.
- Generated videos and audio summaries do not mention the current year, so they do not look dated a year later. The post's own text is not changed.

### Improved
- The dashboard opens with a To do list: missing backup, comments waiting for approval, broken links, posts without a search description, images without alt text, drafts and posts not updated in a year. Each row has one button that takes you to the fix.
- Buttons, cards, tabs, tables and notices share one look on every screen. Main actions are a solid ink button instead of blue, cards no longer sit inside other cards, and lists are more compact. Content Studio and its pages follow the same look.
- Settings has a quiet section menu on the left and each group in its own card. Plugins can be filtered by on/off and searched.
- Traffic & Distribution is split into three tabs: Automatic distribution, News platforms and Backlinks. Each news platform and backlink source is one row; its steps and form open in a side panel. The Google preferred source button can be turned on and off from its row.
- The newsletter dashboard shows what to do next, 30-day subscriber growth, where subscribers come from and the latest campaigns.
- Lists of referrers, platforms and sources show each site's own icon instead of a letter.
- Social settings list only the channels you have connected, each with its logo, account and an on/off switch.
- The sign-in, password reset and licence agreement screens use the same black and white look as the panel.
- Over 70 help texts in the English admin showed placeholder words such as "Plugins Description"; they now explain what the setting does.

### Fixed
- Pinterest rejected pins whose image was AVIF or WebP with "This site doesn't allow you to save Pins". The image is now sent to Pinterest as a JPEG file.
- Long narrations no longer stop halfway with a time-out message on shared hosting.
- Fixing one image's alt text in SEO no longer keeps you waiting up to 90 seconds when the AI service is slow. After 30 seconds the alt text is written from the file name instead.
- Saving a setting could end in a server error when two cache clean-ups ran at the same moment. The clean-up now carries on.

---

## [2.172.0] - 2026-10-31  ·  _Minor_
**Money Pages Now Shows Ad Revenue per Page and Outbound Clicks**

### Improved
- With Google connected and an AdSense account selected, Money Pages lists your pages by AdSense earnings, with views, RPM and ad clicks. The amounts are AdSense's own estimates; jekcms does not calculate them. Sites that earn from ads used to see only "No conversions yet" here.
- Clicks from your posts to other sites are now counted. Links marked rel="sponsored" or pointing to well-known affiliate sites count as affiliate clicks, so direct affiliate links work without /go/ addresses.
- A new strip at the top shows which revenue sources are being measured and, for anything missing, what to do and where to do it.

---

## [2.171.0] - 2026-10-31  ·  _Minor_
**Internal Links That Stay Put and Reach the Posts Nobody Links To**

### Improved
- Automatic internal linking no longer removes and rebuilds links on every run. Existing links stay where they are; running it again only fills the gaps, so Google does not see your links change each time.
- Posts that no internal link points to are served first, then the posts with the fewest links. No post receives more than ten internal links, so links no longer pile up on the same few articles.
- Adding links no longer changes a post's updated date, so search engines are not told that content changed when it did not.
- Anchors read naturally: phrases keep their small words ("book a multi-country trip") and city guides are linked from phrases like "in Prague".
- Automatic linking and the Orphan Content tool now use the same engine and the same count, taken from the real links in your posts. On large sites the work runs in rounds and the screen continues by itself until it is done.

---

## [2.170.1] - 2026-10-31  ·  _Patch_
**Dark Mode Header Fixes and a Guided Setup for Audio Articles**

### Improved
- When no AI key is set, the Audio articles section explains in three steps how to get a free Gemini key, links to Google AI Studio and to the API settings, and keeps the Generate button off until a key exists. Its input fields now match the rest of the panel.
- The Indexing page lists every step at the top, so the Bing and Yandex steps are one click away instead of below a long page list.
- YouTube Shorts no longer appears in the connection list or the platform switches.

### Fixed
- The automatic light logo for dark mode was not created when the logo had been saved as a full address of your own site. It is now created in that case too.
- In the Travel theme the header turned white in dark mode once you scrolled the homepage, so the light menu text disappeared. The dark header now applies on every page.

---

## [2.170.0] - 2026-10-31  ·  _Minor_
**Video Studio Retired; Audio Articles Move to Social Settings**

### Improved
- Audio articles are generated per post from Social Publishing → Settings → Audio articles & Podcast. Generation runs in the background, so long posts no longer time out, and the player appears there when the audio is ready. Automatic voicing of new posts works as before.

### Removed
- Video Studio has been removed from Social Publishing. Videos could only be rendered in an open browser tab, so the jobs opened automatically for new posts were never finished: on the sites we checked, none of 48 jobs had produced a video. The old address now opens the Connections screen, and about 680 KB of rendering files are gone from the package.
- YouTube Shorts is no longer offered as a connection, because it only published videos made in Video Studio.

---

## [2.169.1] - 2026-10-31  ·  _Patch_
**Every Social Account Shows in the Footer, and Test Copies Never Post**

### Fixed
- Social accounts entered under Settings → Social media now appear in the footer of every theme. Themes used to show a fixed set of four to seven networks, so accounts such as LinkedIn, Bluesky, Mastodon or Threads were never shown, and in some themes none appeared at all.
- A local or test copy of a site (localhost, an internal network address, .test or .local) no longer posts to social networks. When a live database was copied to a local machine, its connected accounts came along and the local copy could publish posts linking to localhost addresses.

---

## [2.169.0] - 2026-10-31  ·  _Minor_
**Problems Now Come With the Fix, and Google Analytics Counts Each Visit Once**

### Improved
- SEO Status now tells you what to do for every problem and fixes the safe ones with one click (clearing stale caches, moving a file that hides your real web app manifest aside), with a direct link to the right setting for the rest.
- When a CDN in front of your site blocks the site's own checks (for example Cloudflare and Hostinger CDN switched on together), SEO Status and the SERP identity check measure directly from your server and show a single card with the real cause and the steps to fix it, instead of a dozen misleading critical errors.
- The Google integration settings open with a status overview of Search Console, Analytics, AdSense and PageSpeed, then walk through the steps in order; expert options are tucked away at the bottom.
- ZeroTrack now shows visitor countries without any setup. The country comes from Cloudflare when available and otherwise from the visitor's browser time zone; no IP database or third-party service is used.
- Indexing actions (notify Bing and Yandex, resubmit the sitemap) now show their result inside the step you clicked, and the button shows that it is working.
- The homepage slider uses each theme's own colour instead of a generic blue, the split layout no longer grows to the photo's full height, and the minimal layout no longer squeezes into the reading column. The Travel theme slider has a new editorial look with a centred serif headline and a numbered story strip.
- About and Contact pages in the Travel theme have proper spacing between headings and paragraphs, and the About page heading is the page title.

### Fixed
- If the same Google Analytics ID was entered in Settings and also pasted as Google's full snippet into Custom scripts, every visit was counted twice after cookie consent. The duplicate snippet is no longer printed, the tracking code never loads a second time after consent, and the Analytics tab offers a one-click cleanup. Other code in Custom scripts (AdSense, other IDs, your own events) is left untouched.
- Category, tag, author and archive pages in the Travel theme showed one full-width card per row and stretched to about 10,000 pixels. The card grid is back.
- In dark mode a dark logo disappeared on the dark header. If no dark logo is uploaded, jekcms now creates a readable light version automatically and keeps the coloured parts of the logo.
- The PageSpeed tab no longer ties up the admin panel or ends in a gateway timeout: measurements run in the background and the result appears when Google finishes.
- A hidden anti-spam field on contact forms showed up as "Leave this field empty" in themes that style the form themselves.
- The site name fallback no longer announces the site as "jekcms" when the Site name setting is empty; the domain is used instead.

---

## [2.168.2] - 2026-10-17  ·  _Patch_
**Sitemaps Are Checked Against Google's Rules Before They Go Out**

### Improved
- Every sitemap is now checked against Google's required tags before it is served. If a single entry is broken (no address, an empty news title, a video without a player link, an image without an address), that entry is left out and the rest of the file stays valid. Before, one bad entry could make Search Console reject the whole file.
- The daily SEO check now also opens all your sitemaps, including the news and video sitemaps that are not listed in sitemap.xml but can be submitted by hand. If Search Console would report one of them as having errors, you see a warning at the top of the admin panel before Google does.
- SEO Status has a new "Sitemap rules" line that shows, file by file, whether your sitemaps are valid.

---

## [2.168.1] - 2026-10-17  ·  _Patch_
**News Sitemap Passes Search Console on Quiet Days**

### Fixed
- When no post had been published in the last 48 hours, sitemap-news.xml came back with no entries and Google Search Console reported "Missing XML tag". It now lists your latest posts instead, so a news sitemap you submitted by hand stays valid.
- No sitemap (news, video, tags, authors, categories, or a posts page past the last one) is ever returned empty any more. If a sitemap has nothing to list, it lists your home page.
- Post titles with broken characters no longer turn into an empty title tag in the news and video sitemaps, and a language setting such as "tr_TR" is now written as "tr", the format Google News expects.

---

## [2.168.0] - 2026-10-14  ·  _Minor_
**Privacy by Default: Consent First, Accurate Legal Pages**

### Improved
- The legal page generator was rewritten. It reads the tools enabled on your site (cookie banner, Google Analytics, AdSense, reCAPTCHA, ZeroTrack, newsletter, Cloudflare and others) and writes tables of what is processed, why, on what legal basis, which cookies are used and who receives data. It refuses to generate when tracking code in Custom scripts runs without consent or the cookie banner is off. The texts are templates, not legal advice.
- Google Fonts are now served from your own server, on the site and in the admin panel. Visitors' browsers no longer connect to Google for fonts.
- View, reaction and rating records no longer store visitors' IP addresses or full browser details; a one-way hashed value and the device type are kept. Existing records are converted during the update.
- Failed sign-in records are deleted after about 90 days. IP addresses in comments and contact messages are cleared when the log retention period ends.
- The installation marker is now sent by your server at most once a day instead of from every visitor's browser.

### Changed
- Google Analytics, Tag Manager and Meta Pixel now load only after the visitor clicks Accept, for visitors from every country. Before, consent was asked only in the EU, UK and Switzerland. Settings > Cookie consent lets you go back to the old behaviour; the legal consequences of that choice are yours.
- The Reject and Accept buttons on the cookie banner now look the same (same colour, size and text size).
- When your site has no legal page yet, themes now show a text built from your site's actual setup instead of a fixed sample text.
- The Newspaper theme's "weather and prayer times for the visitor's location" option is now off by default. When on, it works only after the visitor accepts cookies.
- After this update, admins are asked to read and accept the updated licence agreement (EULA 3.0) once.

### Security
- An API key stopped working only when the key itself was revoked. If a user was banned or set to inactive, their existing keys for the REST API and the AI connection (MCP) kept working with that user's role. Keys now work only while their owner is active.

---

## [2.167.3] - 2026-10-13  ·  _Patch_
**Bold One-Line Subheadings in Posts Now Stand Out**

### Fixed
- A paragraph made of a single bold line (for example "3. Apply the one-item-out rule.") was shown at body text size and did not read as a subheading. It now gets a little more size and space above it.

---

## [2.167.2] - 2026-10-13  ·  _Patch_
**Term Lists in Posts Are Easier to Scan**

### Fixed
- Back-to-back lines like "Wool: durable and stain-resistant" or "48-inch round table: 8-foot rug" used to run as plain text. They now show as a list: the term in bold on its own line, the explanation below it.

---

## [2.167.1] - 2026-10-13  ·  _Patch_
**Step Boxes in Posts Now Cover Every Step**

### Fixed
- In posts with numbered steps (Step 1, Day 2, Week 3-4), only some steps were shown in a box and the rest stayed as plain text. One-sentence steps, steps with a bold label and steps with a dash now get the same box.
- Lifestyle theme: on post pages the sidebar starts at the top again instead of further down the page.

---

## [2.167.0] - 2026-10-12  ·  _Minor_
**What You Set Is What Visitors See: Sidebar, Footer and Header Settings Now Match the Site Exactly**

### Fixed
- Some themes showed their own fixed widgets (search, categories, popular posts, topics) on post and category pages next to the ones you chose in Customize → Sidebar. Now only the widgets you turned on appear.
- Turning off Table of Contents in the sidebar now removes it from post pages in every theme.
- Sidebar visibility switches for pages where a theme has no sidebar (for example the home page in some themes) are no longer shown, since they had no effect.
- Header: announcement bar options appear only while the bar is on, and header button options only once the button has a label and an address.
- Footer: templates with fewer columns now mark the columns they will not show, instead of dropping them silently.
- Footer: in the Newspaper template, turning off the bottom bar now also hides the copyright line.

---

## [2.166.1] - 2026-10-12  ·  _Patch_
**Footer Editor Preview Stays on Screen and Shows the Real Desktop Layout**

### Improved
- Footer editor: the preview stays next to you while you edit columns, social links and the bottom bar further down the page.
- Desktop preview draws the footer at a real desktop width (scaled to fit), so column layouts look the way they will on the site; the box fits the footer's height.

---

## [2.166.0] - 2026-10-12  ·  _Minor_
**Customize Side by Side: a Large Live Preview With Device Sizes, and Visual Cards for Design Choices**

### Added
- Large preview: one click puts your settings on the left and the real site on the right, with a Save button above the preview.
- Desktop, tablet and phone buttons show the preview at the real width of each device.
- The preview follows the tab you are editing: the Post tab shows a post, the Archive tab shows a category page, the rest show the home page.
- Button style, hover effect, shadow and size, form fields, quotes, tables, link hover, image corners and shadow, captions, header shadow and the announcement bar are now chosen from cards that show a real miniature of each option.
- Category band: three new looks (cover cards, circles, numbered list) plus icon shape (round, soft square, square) and icon colour (light tint, brand fill, outline, dark).

### Fixed
- On home pages with the new slider, the slider's own styles could reach other home page sections.

---

## [2.165.0] - 2026-10-12  ·  _Minor_
**Rotating Hero Sliders Designed for Each Theme, With a Live Preview in the Customizer**

### Added
- Eight slider layouts: Cinema, Split, Headline rail, Card strip, Magazine, Minimal, Thumbnails and Stack.
- Six transitions (fade, slide, zoom, Ken Burns, wipe, rise) and five timer indicators (filling bar, story segments, bar on the list item, 01 / 05 counter, none).
- Each theme comes with its own slider: Finance shows a headline list whose top line fills while a story is on screen, Travel uses thumbnails with a slow zoom, Crypto a dark split panel, Trends a card strip, Minimalist a type-first layout.
- In Customize, Homepage, Hero, the choices appear as cards with small moving previews, and a live preview of your home page plays your choice before you save.

### Improved
- The hero rotates every 7 seconds by default, pauses on hover, when the tab is hidden or when it scrolls out of view, and can be swiped on phones or moved with the arrow keys.
- Slider text follows the page colors, so it stays readable in dark and light mode; posts shown in the slider are not repeated in the latest posts list on the first page.

---

## [2.164.0] - 2026-10-12  ·  _Minor_
**The Table of Contents Now Sits at the Bottom of the Sidebar and Stays on Screen, in Every Theme**

### Improved
- On post pages the table of contents is always the last box in the sidebar and stays on screen while you scroll, just below the sticky header.
- Themes that had no table of contents (Affiliate articles, Entertainment, Starter, Tech) now show one in the sidebar when a post has subheadings.
- News and Newspaper move the table of contents from the top of the article into the sidebar; with the sidebar turned off it stays at the top of the article.
- Pets moves its table of contents from a separate left column into the sidebar, so the article text gets more width.
- Other sticky boxes in the sidebar step aside so they no longer cover the table of contents.
- Every theme is now checked for readable text in both dark and light mode before each release.

### Fixed
- Travel: the "On this page" box at the bottom of the sidebar did not stay on screen while scrolling.
- In the sidebar table of contents of some themes the items showed two numbers side by side.
- Finance dark mode: headlines, list titles and post text were dark blue on a dark background and could not be read.
- Dark mode: the News breaking label, the Newspaper "All" link, the Recipes newsletter box, Travel buttons, the active Personal category button and the Health most-read numbers are readable again.
- Light mode: the Finance post breadcrumb was white on white; Trends cards without an image showed a white title on a light background; faint labels in Affiliate, Starter, Travel and Entertainment are darker.
- Starter: after changing the accent color, category chips kept the old light blue background behind the new color.

---

## [2.163.0] - 2026-10-12  ·  _Minor_
**Sharper Crypto, Finance and Trends Themes, Readable Step Lists and a Sidebar That Never Scrolls on Its Own**

### Improved
- Crypto: the lead story and the post header sit on a dark band that matches crypto imagery, and the home page shows your categories with their post counts under the lead story.
- Crypto and Finance posts get clearer headings, tables, quotes and code blocks, and long lines are capped to a comfortable reading width.
- Finance: the masthead shows your tagline as the headline with the counters beside it, and the list next to the lead story is numbered.
- Trends: sidebar boxes on posts are frosted cards, the table of contents is numbered and highlights the section you are reading, and the share buttons show icons instead of letters.
- Paragraphs that start with "Step 1:" or "Day 2 -" are shown as marked steps with the step name in bold, in every theme.
- Sticky sidebars follow the page and stop at their bottom edge instead of scrolling inside a box.

### Fixed
- With a square icon logo, the site name next to it was invisible on the home page of themes with a dark header.
- Minimalist: related post cards had no space between image and title and showed the date too large.
- Tags named "NULL" or "undefined" sent by publishing tools through the API are no longer created.
- Finance: the subscribe pop-up and the after-post disclosure no longer promise daily market insights or say the author may hold positions.

---

## [2.162.0] - 2026-10-12  ·  _Patch_
**Setup and Import Polish After a Full Test Round on Every Server Type**

### Improved
- The Import screen's tabs fit on one line and say what each one uses (package, XML, CSV, REST API), and the page description lists every way in.
- The setup wizard's package step shows how many menus the package contains, and no longer tells you to leave images out of a large package; large packages upload in parts.

### Fixed
- After a package was uploaded on the Import screen, the file field and the import button stayed visible next to the found counts; they are now hidden until you start or cancel.
- The setup wizard no longer deletes its own files if it is asked to finish before the installation is complete, which could leave a half-installed site behind.

---

## [2.161.0] - 2026-10-12  ·  _Minor_
**Import WordPress's Own Export File, and Packages of Any Size from the Admin Panel**

### Added
- Admin panel → Import → WordPress XML. Upload the file WordPress makes under Tools → Export. Posts, pages, statuses, categories with the primary category, tags, authors, comment threads, menus, SEO fields and redirects come across with the same rules as the plugin package. Images are downloaded from your old site and converted to AVIF or WebP.
- Import report. When an import finishes, the Import screen shows how many posts, pages, comments, media files, menus and redirects came across, what was already there and what could not be imported, with links to each list.

### Improved
- The WordPress package in the admin panel is uploaded in parts sized to your host's upload limit and imported in short steps, so a large site no longer hits the upload limit or a timeout. If you close the page, the import continues from where it stopped when you come back.
- The menu option is now on the package screen as well. On a site that already has its own header or footer menu, imported menus wait in Menus instead of replacing it.
- The SQL → CSV and REST API migration pages now use the same content converter as the other paths: galleries, embeds and captions come across instead of being removed, and image links point to the local copies.
- Importing the same WordPress site twice no longer duplicates comments.

### Fixed
- The file field on the Import screen showed ".csv" for every file type; it now shows the size and type of the chosen file.

---

## [2.160.0] - 2026-10-11  ·  _Minor_
**Move Your Whole WordPress Site: Galleries, Menus, SEO and Comment Threads Come Along**

### Added
- Menus come across. WordPress menus are imported with their sub-items, and each item stays linked to the page, post or category it points to. On a new install your header and footer menus become the site's header and footer menus.
- Packages of any size in the setup wizard. The package is uploaded in parts sized to your host's upload limit, and if the connection drops it continues from the last part it received.
- Media library after migration. Images and files from WordPress appear in the media library in a folder named WordPress, with their alt text, titles and captions.
- Category and tag addresses are redirected to their new archive pages, in addition to posts and pages.
- jekcms Migrator 1.1.0 for WordPress. The package now contains reusable blocks expanded into the content, the images used in cover, gallery and media-and-text blocks, linked files, your logo and site icon, and optionally the whole media library. It no longer copies media files before packing them, so the export needs half the disk space.

### Improved
- Connecting the setup wizard to your WordPress database now brings across everything the plugin package does: SEO fields, menus, comment threads, sticky posts, scheduled and private posts, the primary category and redirects. Both paths use the same import engine.
- Content arrives the way it looked on your site: galleries become jekcms galleries you can edit, YouTube, Vimeo, Spotify and SoundCloud embeds become players, X and Instagram embeds become links, image captions stay captions, and paragraphs written in the classic editor are kept.
- Plugin shortcodes such as contact forms are removed from the text, while ordinary text in square brackets stays.
- Scheduled, private and pending posts keep their status, sticky posts become featured posts, and each post keeps its comment setting and its primary category from Yoast or Rank Math.
- SEO fields now include the focus keyword, canonical address and "hide from search engines". Fields that only contain template variables are left empty so jekcms builds the title itself.
- Importing the same package or database again does not create duplicates. On a new install, your own pages such as the privacy policy replace the default pages the setup created; a different post that happens to have the same address arrives with "-2" added to it.
- When jekcms is uploaded into the WordPress folder, PDFs and other linked files are copied along with the images, so they keep working after the old WordPress files are removed.
- Comment counts on posts are correct straight after the import.

### Fixed
- Package import: comments of a post whose address had to change went to another post with the old address; they now stay on their own post, and replies keep their thread.
- Package import: scheduled, private and pending posts were imported as drafts.
- Images that could not be fetched during a migration to a new domain were pointed at the new domain, where they do not exist. They now keep their old address and keep showing while the old site is online.
- A redirect to the WordPress "Uncategorized" category, which is not imported, led to a missing page; it is no longer created.
- Redirects for old addresses with Turkish or other non-English characters now match.
- The export summary in the jekcms Migrator plugin always showed Turkish words; it now follows the WordPress language.
- A full backup no longer stops when the server's virus scanner locks a file in the uploads folder; that file is left out and the rest of the backup is completed.

### Security
- During a migration, the uploaded package and the data read from WordPress are kept under names that cannot be guessed, and they are deleted when the import finishes.

---

## [2.159.0] - 2026-10-11  ·  _Minor_
**A Setup Wizard That Walks You Through: Language, Theme, Site and Admin in Clear Steps**

### Added
- Choose the language on the first screen. Pick Türkçe or English at the top of the wizard; every step, the site and the admin panel follow that choice.
- "Where do I find these details?" on the database step. Short instructions for cPanel, Plesk, DirectAdmin, Hostinger, aaPanel, CloudPanel, HestiaCP and CyberPanel show where to create the database and its user.
- A theme step of its own. All 15 themes appear with a preview, a one-line description and a link to the live demo. The recommended theme is marked, and you can change it later.
- Password strength and a strong password generator. The admin password shows its strength as you type, can be shown or hidden, and one click creates a strong password.
- A summary when setup finishes. Your site address, admin panel address and admin email are listed on the last screen, with copy buttons.

### Improved
- Site details and the admin account now have their own steps, so each screen asks only a few questions and points straight to the field that needs fixing.
- The install screen lists each stage (unpacking files, creating tables, adding content, saving settings, importing, checking the server) and marks it as it completes.
- When the server meets every requirement, the system check shows a single line; warnings and missing items stay in view, and the full list opens with "Show details".
- The database server and port fields moved under "Advanced", since most hosts use localhost.
- On phones, the wizard fits the screen at every step, including the theme gallery and the final screen.

### Fixed
- A full backup no longer fails with "Can't open file" when a temporary file in the uploads folder is removed while the backup is being written.

---

## [2.158.0] - 2026-10-11  ·  _Minor_
**Install on Any Hosting Panel: A Setup That Checks Your Server**

### Added
- Server check at the end of setup. Your browser tries your site the way a visitor would: do page addresses work, are the log, backup and cache folders closed to the outside, would a script placed in the uploads folder run. If something is open, you get step-by-step instructions for your server and panel (cPanel, Plesk, DirectAdmin, aaPanel, CloudPanel, HestiaCP, CyberPanel, nginx, Caddy), with the rules filled in for your site ready to copy.
- The same check under Settings → Security → Security Center → Server Check. Run it again whenever you move to another server or panel.
- Settings → General → Redirect to HTTPS. After you install an SSL certificate, one switch moves your site to https. Before switching on, the https address is tested; without a working certificate it stays off and tells you why.
- Smarter database step. The server field accepts every form hosting panels give (localhost, host:port, a socket path), the MySQL/MariaDB version is shown, and permissions are tested before anything is installed.

### Improved
- Setup now runs in short steps, so it completes on hosts that stop a request after 30 seconds. If the connection drops in the middle, the next attempt picks up where it left off.
- A site without an SSL certificate yet (a new domain, a temporary panel address) installs and opens over http instead of being sent to an https address that does not work. Behind Cloudflare (including "Flexible") and other proxies, https is recognised and there are no redirect loops.
- A site installed on www.yourdomain stays on www; it is no longer sent to the bare domain.
- Database details and the licence key are now kept in PHP files that a web server never hands out, and log, cache and backup file names can no longer be guessed. This keeps them private on nginx, Caddy and Plesk servers even before the server rules are added.
- Setup and the site work on hosts that switch off PHP functions such as set_time_limit, exec or mail, and on servers without the ctype or fileinfo extensions.
- Clearer messages for the most common setup problems: the MySQL user was not added to the database, wrong password, unknown database server, MySQL/MariaDB too old, and a site folder PHP cannot write to (with the folder owner and the user PHP runs as).
- The setup wizard no longer depends on the server's PHP session folder; on servers where that folder is not writable, setup no longer stops at the first step.
- The system check now also covers encryption (openssl), file type detection, XML support, uploads, the temporary folder and the connection to jekcms.com for updates.

### Fixed
- Database passwords containing spaces, # or quotes now work.
- Updates no longer reset your site's own .htaccess choices (the HTTPS redirect and the AI bot access block).
- ads.txt, the favicon, visitor statistics and the API now work on nginx and Caddy, not only on Apache.
- Visitor statistics and ad/performance events are recorded when the database runs on a port other than 3306 or through a socket.
- Warnings PHP 8.5 wrote to the error log on some admin pages are gone.
- The Affiliate theme now shows its preview image in the setup wizard.

### Security
- Setup no longer deletes tables that belong to another application in the same database (common names such as users, posts or settings); it stops and asks for an empty database. An earlier jekcms installation is only replaced after you confirm it.

---

## [2.157.0] - 2026-10-11  ·  _Minor_
**AI Drafts at the Length You Asked For, an Optional Humanizing Pass and Menus per Language**

### Added
- Humanizing pass for AI drafts (Settings → AI). When it is on, a finished draft gets one more read that rewrites only the sentences that sound machine-made. Headings, links and images stay exactly as they were, and if the rewrite would not read more naturally the original draft is kept. It is off by default because it uses one more AI request per draft.
- Menus per language. If you publish posts in more than one language, you can now set a language for a menu on the Menus screen. A post in that language shows the menu set to its language for the same location; every other page keeps the menu set to all languages. If a language has no menu of its own, its posts fall back to the all-languages menu.

### Improved
- AI drafts that come out noticeably shorter than the length you picked (short, medium, long) are now completed in the same style before they reach the editor, keeping their headings. Before, a "long" draft could arrive at half the length.
- Gemini: when the daily limit of the selected model runs out, the draft is written with the next model in the list instead of stopping with a quota error.

---

## [2.156.0] - 2026-10-11  ·  _Minor_
**Menus That Show Up Everywhere: Dropdowns, Phones, Footers and Easy Reordering**

### Added
- Dropdown menus in every theme. Sub-items you add on the Menus screen now appear under their parent in all 15 themes, up to three levels deep. On a computer the dropdown opens when you point at the item, on touch screens and with the keyboard through a small arrow button; in the phone menu sub-items are listed indented under their parent.
- Move up and move down buttons on the Menus screen. Menu items could only be reordered by dragging with a mouse, which does not work on phones, tablets or with a keyboard. Each item now also has two buttons; dragging still works.

### Fixed
- Sub-items added on the Menus screen did not appear at all in 12 of the 15 themes (Affiliate, Crypto, Finance, Health, Lifestyle, Minimalist, News, Newspaper, Pets, Tech, Travel and the phone menu of Recipes).
- The menu assigned to the Footer location was ignored by 7 themes when the Footer kit is not in use; it now appears in the footer, next to the legal links.
- "Open in a new tab" was ignored by 8 themes. It is now honoured everywhere and always comes with the safe link setting that stops the new page from controlling yours.
- Tech: there was no menu button on phones, so visitors on a phone could not reach the menu at all.
- Recipes: the phone menu showed a fixed list (categories, About, Contact) instead of the menu you built on the Menus screen.

### Security
- AI Images plugin: if a request failed, the error message shown in the panel could contain the API key, because the pattern meant to mask it never matched. Keys in those messages are masked now.

---

## [2.155.0] - 2026-10-11  ·  _Minor_
**AI Writing That Reads Like a Person Wrote It**

### Improved
- AI Draft, the Content Wizard, Content Studio and Trend Content now avoid the patterns that give machine writing away. The instructions name them one by one: "not X, but Y" contrasts, em dashes, habitual lists of three, moral or summary closing lines, stock openers such as "In conclusion", inflated words, rhetorical questions and filler transitions. Turkish articles get their own list based on how Turkish AI text actually reads.
- Articles no longer all share the same skeleton. Each one still uses at least two scanning aids, but picks the ones the content needs (a table only for a real comparison, numbered steps only for real steps, a tip box only when there is a real tip) instead of always adding a table, two lists, a quote box and a closing list.
- A final clean-up pass runs on every generated article: dashes used as asides become commas, number ranges get a plain hyphen, and stock opening phrases are removed. Links, images and code are left untouched.
- Measured on ten test articles generated before and after this change, the machine-writing score per 1,000 words fell from 16.4 to 8.1 in Turkish and from 8.7 to 1.1 in English. The same measure now runs on every release.

### Fixed
- Time-sensitive figures in AI articles were dated with a past year ("as of 2024"); the current year is now used, with a note to check the live value.
- Backups: a file refused on restore (broken or not a backup) was left behind in the backups folder on the server; it is now removed whether the restore succeeds or not.

### Security
- The Gemini API key is now sent in a request header instead of the web address, for AI writing and the AI Images plugin. Web addresses can end up in proxy and server logs; headers do not.

---

## [2.154.0] - 2026-10-11  ·  _Minor_
**Settings, Backups and Maintenance Mode Checked End to End on Every Release**

### Improved
- Every release is now checked the way you use the panel. Each Settings tab is saved as your browser sends it: saving without changes alters nothing and adds nothing to the history, every field is stored as entered and recorded in Settings history, and Undo in the history brings the old value back.
- Backups are restored, not just created, in every release check. A full backup is taken, downloaded, its database dump is verified, then restored; deleted content comes back, an automatic backup is kept from just before the restore, and broken or non-zip files are refused without touching your data.
- Maintenance mode is verified from both sides: visitors and search engines get the maintenance page with a 503 status and a retry hint (so your pages are not dropped from search), while you keep seeing the site and the panel while signed in.
- Security checks from an attacker's point of view: no admin page or panel action answers without a login, configuration, backups and logs cannot be read from the web, PHP files cannot run from the uploads folder, uploads of PHP, .htaccess, double-extension and script-carrying files are refused, and protective headers and secure session cookies are in place.
- Moving from WordPress was rerun end to end with the current package: posts, pages, comments, images, categories and old addresses arrive, and importing the same package twice creates no duplicates.

### Fixed
- Post editor and banner editor: a file the server refused (for example a type that is not allowed) was treated as uploaded and no message appeared. The reason is now shown.

---

## [2.153.0] - 2026-10-11  ·  _Minor_
**Customizer You Can Trust: Every Setting Shows, Preview Matches the Live Site**

### Improved
- Every color and font setting was checked in a real browser in all themes. Each one now changes something you can see on the home page, an article, a category page or the 404 page. Settings that did nothing were connected or removed.
- Link color now colors the links inside your articles. In most themes it only changed a few interface links before. It is applied only when you pick a color, so sites that never touched it look the same.
- Body text size and line height now reach the article text. The theme's own proportion between interface and article text is kept: a theme that sets articles slightly larger than the menu still does after you change the size.
- Site width now also applies to Crypto, Personal and Newspaper; in Crypto the article column stays at a comfortable reading width when you widen the site.
- Corner radius now reaches the cards and card pictures in News, Finance, Health, Pets, Crypto and Affiliate.
- Reset to defaults and Import keep a copy of your previous settings in Version history, so a wrong click can be undone with Restore.
- Affiliate: the Typography settings (article text size, heading size, line height, paragraph spacing) now work. Content width uses the shared Text width setting.
- Clearer setting names: themes with their own article text size show the general one as "Interface text size (not the article text)"; the share accent color says it applies to the single-colour style and the one-tap Share button on phones.
- Removed settings that never changed anything: Personal "Serif font", Affiliate "Content column width" (the shared Text width setting does this) and the Starter secondary color.

### Fixed
- The preview now shows exactly what publishing will. Some color, font and layout changes appeared in the preview with your previously saved values and only took effect after saving.
- Affiliate: the Primary color setting was overwritten by the Accent color when both were saved.
- Tech: in light mode, links and accents stayed neon green on a white background. They now use a readable shade of your brand color, and the light palette is kept.
- Tech and Travel: Text color and Background color had no effect.
- Finance: a rule that squared every corner on the page also blocked the Corner radius setting.
- Badge color now reaches the category labels on Trends and Affiliate cards.
- Recipes: Background color and the handwriting font on the contact page now apply. Personal: the heading font is kept when you also choose a body font. Lifestyle: the accent color now colors highlighted and selected text.
- Health: the customizer showed square corners while the home page pictures were rounded; both now start at the same value.

---

## [2.152.0] - 2026-10-11  ·  _Minor_
**Every Theme Refreshed: Shorter Pages on Phones, Calmer Colors, Real Front Pages**

### Improved
- Tech, News, Finance and Crypto were rebuilt. Each home page now opens with a lead story and its picture, a short list of other headlines next to it, and a feed below that never repeats what the top already shows. Box stacks, shadows and gradient bands gave way to clean lines and a clear reading order. Tech keeps its code-green identity with IBM Plex type; News reads like a wire service with ink headlines and red only as an accent; Finance drops the gradient banner and the vanity counters; Crypto replaces purple with a single accent you can change.
- Phones get shorter, denser pages in all themes. Lists and section cards turn into rows with a small square picture, while the first story keeps its large image. Typical home pages are now about half as long on a phone: Trends from 16,900 to 8,800 pixels, Recipes from 10,100 to 5,600, Health from 9,900 to 6,300, Travel from 6,700 to 3,100.
- Purple and pastel gradients were removed from Entertainment, Lifestyle and Crypto; each theme now uses one accent color that the customizer controls. Colors you have already chosen are kept.
- Long site names stay on one line on phones instead of wrapping under the buttons.
- The home page slider fills the slide count you choose with your latest posts when there are fewer featured ones.

### Fixed
- Travel: a text logo was white on the white header and could not be seen; cards started invisible and stayed blank until the page script ran.
- Finance: social links in the footer overflowed their 40-pixel boxes; the newsletter pop-up no longer opens after 30 seconds or on the home page, only after a reader has read most of an article, at most once every 14 days.
- Phones: the menu button no longer jumps to the top-right corner over other content (it was measured before the web font loaded); a 42-pixel sideways scroll on News and a 13-pixel one on Recipes are gone.
- News: the brand red set in the customizer was also turning every headline red; the Latest Stories list no longer repeats the three lead stories.
- Crypto: the trending list showed a vote count of 0 next to almost every post; it now shows the rank. Voting stays on the article page.

---

## [2.151.0] - 2026-10-11  ·  _Minor_
**Every Plugin Reviewed: Safer Forms, No Lost Data, Lighter Pages**

### Improved
- Lighter pages. Seven plugins checked their database tables on every page view; they now do it once a day. Story settings load in one query instead of about ten, and the horoscope fetch waits 10 minutes after a failed attempt instead of retrying on every visit.
- Google Search Console: a revoked connection stops retrying instead of filling the shared limit; the coverage screen loads in one query.
- Purple accents, emoji and developer notes were removed from plugin screens, emails and messages, and those messages now follow the panel language.

### Fixed
- Nothing gets lost quietly. If the form builder is set not to store entries and the notification email fails, the entry is now kept. A newsletter signup whose confirmation email could not be sent is told so, instead of hearing "check your inbox". A short DNS outage no longer marks real subscribers as bounced.
- Audience (CRM). A contact you delete stays deleted; it no longer comes back the next day. If one source can't be read, the daily update no longer removes that source's contacts along with their tags and notes.
- Files are cleaned up. Deleting a form removes its uploaded files; a download product's old file is removed when you replace or delete it; a product with paid orders is taken off sale instead of deleted, so customers keep their links.
- AI images. The bulk scan no longer loops forever (and keeps paying) when one post fails; images are added to the latest version of the post, so an edit you saved meanwhile is kept; a partly finished post is completed later instead of being marked done.
- Horoscopes. Saving one sign in the panel no longer freezes the other eleven; each sign page has its own description and an unknown sign returns a real 404; coming days are prepared by the scheduled task instead of waiting for visitors.
- Recipes. Amounts like "1,5" scale with the servings and Turkish pages show results with a comma; the card image no longer breaks when only a cover image exists.
- Newsletter subject lines show "Q&A" as written, not as "Q&amp;A"; a sent campaign can't be queued again by accident; emails and footers follow the site language.
- Push broadcasts that run in parts no longer cancel each other; the A/B test goal field accepts paths like /contact.
- The home page slider shows as many slides as you choose: when there are fewer featured posts than slides, the rest are filled with your latest posts.

### Security
- Google connection relay. A specially written return address could hand a site's Google access to another address. Return addresses are now checked character by character and rebuilt from their parts.
- A/B tests, contact form and form builder only send visitors back to your own domain; addresses like yoursite.com.example.net or ones hiding a backslash no longer pass.
- Auto-replies cannot be used to mail strangers. The contact form and form builder now limit auto-replies per visitor per day, strip links from the name field, and the form builder's default reply no longer echoes the visitor's text back.
- Visitor counters can't be inflated by scripts. Story polls and reactions, A/B test impressions, quiz completions and analytics read the real visitor address behind Cloudflare and add per-visitor limits.
- Push notifications are accepted only from real browser push services.

---

## [2.150.4] - 2026-10-10  ·  _Patch_

### Fixed
- Every theme reads the site name from one place. Themes looked the name up in more than twenty different ways; several fell back to a fixed name such as Finance Pro or Recipes when the setting was empty, and one theme read it straight from the database, past the settings layer. All of them now use a single core function that returns exactly the name under Settings, General, so no page can carry a different name.

---

## [2.150.3] - 2026-10-10  ·  _Patch_

### Fixed
- The site name you set is now the only name Google sees. On the home page several themes printed the site name twice in the main heading (once for screen readers, once visibly), the app manifest cut long names after 12 characters, and an old manifest.json file left in the site folder could replace the generated one. Google reads all of these when it picks the name it shows above your results, so it received a different name from the one in Settings. The heading, page title, site name tag, structured data and manifest now all carry exactly the name under Settings, General, and a check before every release keeps it that way in all 16 themes.

---

## [2.150.2] - 2026-10-10  ·  _Patch_

### Fixed
- Posts with a wide table no longer cut text off on phones. A table with several columns could not shrink below its content, so it widened the whole article column beyond the screen and every paragraph lost its last words on the right. The table now stays inside the column and scrolls sideways on its own; on a wide screen it still fills the column.

---

## [2.150.1] - 2026-10-10  ·  _Patch_

### Added
- A new cookie consent card, on by default. It looks the same in all 16 themes: a compact card in the corner on desktop and at the bottom on phones, with a dark version for visitors who use dark mode. Reject and Accept are equal buttons, the choice is kept for 180 days, and the card links to your cookie or privacy page when you have one. The text follows the language of each page (Turkish, English, German, French, Spanish, Italian, Portuguese, Dutch, Russian and Arabic), so a bilingual site shows the right language on every page. You can still turn it off or write your own text under Settings, Analytics.

### Improved
- The up-next card and the percent bubble no longer cover the text on phones. The up-next card used to open over the middle of the article once 70 percent was read, and both it and the percent bubble sat well above the bottom edge of the screen, right over the lines being read. The card now appears when the reader reaches the end of the post and closes again when they scroll back up. On phones it is a full-width strip at the very bottom, the percent bubble sits low in the corner, and the bubble steps aside while the card is open.
- Less server load on shared hosting. Ready page copies are now served for an hour instead of five minutes. On a site with few visitors, most search engine and bot visits used to find the copy expired and built the page from scratch; that work counts against the hosting plan's resource limit. Saving a post, page, menu or setting still refreshes the copies at once, so visitors never see an old version. The duration is under Settings, Advanced, Cache.
- Fewer pages built for nothing. One in ten visits that had a ready copy was sent through the full page build so scheduled tasks could run on hosts without a cron job. That now happens only when a scheduled task is actually due, and never when the host runs the real cron.

### Fixed
- Google Analytics counts your visitors again. With the cookie banner on, every visitor started with analytics refused until they clicked a button. Most people never click, so Google received only anonymous signals that do not show in reports: the tracking code was on the site but Analytics showed almost no one. Refusal by default now applies only where Google requires prior consent (the European Economic Area, the United Kingdom and Switzerland). Everywhere else measuring starts at once, and a visitor who clicks Reject is still not tracked.

---

## [2.150.0] - 2026-10-10  ·  _Minor_

### Added
- Indexing: a step-by-step assistant inside Advanced SEO. It is the first screen of the SEO plugin and tells you, in order, what your pages need to get into Google, Bing and Yandex: connecting Search Console, keeping the sitemap fresh in Google, Bing Webmaster Tools, Yandex Webmaster, addresses where Google gets "not found" and posts hidden from search. Every step is measured live and has one button.
- Today's 10 pages for Google. Google accepts about ten manual indexing requests a day, so the assistant lists the ten most important pages that are not in Google's index yet, with Google's own status for each. One click opens that page in Search Console, where you press "Request indexing"; a sent page stays off the list for a week. With Search Console connected, 150 pages are checked with Google every day.
- Automatic notification to Google. Google stopped accepting sitemap pings in 2023; the only way left to make it read the sitemap again is to submit it in Search Console. With your permission jekcms now does that on its own whenever posts are added or changed, and removes sitemap entries left over from a previous system.
- Bing and Yandex hear about every page. New and changed pages are reported through IndexNow every hour, including posts that arrive through the API, an import or a schedule. On the first run the whole site is reported.

### Improved
- Old addresses from a previous system now redirect on their own. When a site moves to jekcms from WordPress or another script, Google keeps visiting the old addresses for weeks; each "not found" tells it that the content was deleted. jekcms now resolves these before showing a 404: Yoast, Rank Math and WordPress sitemap addresses lead to the new sitemap, WordPress feed addresses (/comments/feed, /category/.../feed) lead to the feed, and old post addresses with a date, a folder such as /review/ or /blog/, an /index.php/ prefix or a different year in the slug lead to the post with the same address. Each match is saved as a permanent 301 redirect you can see under Redirects.

### Fixed
- Post addresses with special characters open again. A slug sent through the API or an import could keep a percent-encoded dash or an emoji (for example step%e2%80%91by-step). Such a post appeared in the sitemap but returned "not found" at its own address. Slugs given from outside now pass through the same cleaning as slugs made from a title, and the old form redirects to the clean address.

---

## [2.149.1] - 2026-10-01  ·  _Patch_

### Fixed
- The dark logo now shows in dark mode in the News and Newspaper themes. Both themes ignored the Dark Theme Logo setting: in dark mode the header kept the light logo, and a dark wordmark disappeared against the dark background. The header and the newspaper footer now switch to your dark logo, and footer designs that use the site logo pick it up too.
- Post titles fit the search result line in the News, Newspaper and Pets themes. These themes added "| Site name" to every title, so a 70-character headline became 90 characters and Google cut it before the site name ever showed. Like the other themes, they now leave the site name out when the title would not fit in 60 characters. The headline itself is never shortened.

---

## [2.149.0] - 2026-09-28  ·  _Minor_

### Added
- Choose where your pins lead: the post or the store. Social Auto-Publish has a new Pin link setting. With "Store", the pin for a product review goes straight to the product's store page with your affiliate tag, and posts without a product still link to the post. The link is sent exactly as your store address, with no campaign tag and no redirect, and the pin description starts with an affiliate disclosure (#CommissionsEarned), as Amazon asks for social posts. Works with the Product Reviews add-on.

---

## [2.148.5] - 2026-09-27  ·  _Patch_

### Improved
- The dashboard tells you when your site cannot send email. On a server without mail set up, every message fails quietly: newsletter confirmations never reach subscribers and contact form notifications never reach you. When the last messages have all failed, the dashboard now shows a warning with the server's reason and a link to the email settings.

### Fixed
- The dashboard shows the real time of your last IndexNow submission. The traffic card read an old value that is no longer updated, so it could show a date months in the past even though new posts were being submitted normally.
- Fewer false entries in the database error log. Feeds, the admin menu and social hashtags looked up tables belonging to add-ons that were not installed. The page worked, but each lookup added a line to the error log. These checks now look before they ask.

---

## [2.148.4] - 2026-09-27  ·  _Patch_

### Fixed
- Pinterest can now read the links your pins point to. The generated robots.txt closed every address with a query string to crawlers, including links carrying campaign tags (?utm_source=...). Pinterest's crawler follows robots.txt, so it could not open the page a pin pointed to. Tagged addresses are now open to crawlers; other query strings stay closed and the canonical tag still names the clean address.

---

## [2.148.3] - 2026-09-27  ·  _Patch_

### Improved
- Every shared link is checked before it is sent. Social Auto-Publish now follows the link to its final address and shares that address, so no network receives a redirect. A page that no longer exists (404 or 410) is not shared at all and the queue shows why.
- A spam rejection pauses the channel instead of retrying. The queue used to resend a rejected link up to six times, which lowers the account's standing further. Now the item fails at once, the channel pauses for 72 hours and Queue & Logs explains what happened, with a button to resume early once the network lifts the block.

### Fixed
- Automatic Pinterest publishing no longer stops with "We blocked this link because it may lead to spam". Social Auto-Publish adds campaign tags (utm_source and friends) to every shared link, while the site redirected any address carrying those tags to the clean address. Every pin therefore pointed at a redirecting link, and Pinterest treats redirecting links as spam. Tagged addresses now open directly; search engines still see a single page because the canonical tag never includes the tags.
- Social traffic reports finally see campaign tags. The same redirect removed the tags before the page loaded, so ZeroTrack could not tell which network or campaign a visitor came from. Visits from shared links are now attributed correctly.

---

## [2.148.2] - 2026-09-25  ·  _Patch_

### Improved
- A maintenance page that looks like your site. The maintenance and coming-soon page now uses your logo, your theme's heading and body fonts and its colours, with a clear status label, the expected return time, and your social links and contact address in the footer. The dark, light and brand-colour styles are still available under Customize.

### Fixed
- Posts prepared on a local computer no longer point Google back to it. Content built on a local copy and moved to the live site could keep a canonical address such as http://localhost/..., which tells search engines the real page lives on a machine they cannot reach. Such addresses are now ignored and every page names itself; a canonical you set on purpose to another real site still works.
- The Media Library grid fills every row. A full page of files used to leave empty squares on the last row on wide screens. The page now shows 48 files and the grid only uses 2, 3, 4, 6 or 8 columns, so full pages always end on a complete row.

---

## [2.148.1] - 2026-09-25  ·  _Patch_

### Improved
- Every plugin has its own menu item again. Plugin pages were folded into tabs at the top of a shared page, so an installed plugin such as AdSense Readiness was hard to find. Each plugin now sits in the menu under its own name. Only closely related core pages, such as Categories and Tags, still share a menu item with tabs.
- A clearer Comments screen. Each comment shows who wrote it, when, on which post and, for replies, which comment it answers. Pending and spam comments carry a clear label, the spam score appears only when it matters, and the actions are proper buttons. Replying to a pending comment approves it, so your reply never sits under a hidden comment. Click a post title to see only that post's comments.
- A tidier Media Library. Every file card now has the same shape, with the name, type, size and dimensions under the thumbnail, so the grid no longer leaves gaps. The list view, which was broken, now shows one clean row per file with its thumbnail, details, date and actions. The page header is a single summary line that points out images missing alt text.
- AI images and voice-overs follow the newest model. The AI Images and Social Studio voice-over settings used to keep the model name they were installed with. They now follow the built-in model list, so an update that moves to a newer model reaches them too; a model you picked yourself stays as it is.
- Money Pages counts cleaner. The same visitor clicking the same link again within 30 minutes counts once, and clicks on an A/B test goal button now appear in the report as well.

### Fixed
- Long post titles are shown in full. Posts created through the content API or an import could carry a copy of the title cut at 70 characters, so the browser tab and the search result ended mid-word. The full title is used again, and new posts no longer store the cut copy.
- Every site has a share image. A site whose logo exists only as SVG and that has no default share image was shared on social networks as a bare link. It now gets a 1200x630 card with the site name and tagline, drawn once by the built-in card maker. Choosing your own share image replaces it.
- Product ratings stay honest. A visitor could add a new star rating to a product every day; now each visitor has one rating and can only change it. Ratings and price alerts are accepted only from your own pages.
- Post votes on the Crypto theme. Vote messages follow the site language, votes are accepted only for published posts and from your own pages, and the visitor's IP address is no longer stored.
- Download e-mails in your site's language. The buyer's download e-mail and the new-order notice were half Turkish, half English. File names with accented letters now download with the right name.

---

## [2.148.0] - 2026-09-24  ·  _Minor_

### Added
- Money Pages: see which posts actually earn. A new tab under Analytics counts affiliate link clicks, newsletter and push signups, form submissions and downloads, and ties each one to the page it happened on and the page the visitor entered the site from, together with the source that sent them. No cookies are used. When Google Console is connected, each page also shows its average Google position, and the report points out the quickest win: a page that already converts but sits between positions 4 and 20. It also names the most-read post that brings nothing yet, so you know where a product link or a newsletter call belongs.

### Improved
- A calmer admin panel. Every page now opens with a one-line title and a one-line description. The explanations that sat under each field as two or three lines of text moved into a small ? next to the field name: hover or tap it when you need it, and the form stays readable when you do not.
- A shorter menu. Pages that belong together now share one menu item with tabs at the top: Analytics holds ZeroTrack, Google Console and AI Visibility; Ads holds AdSense readiness; Categories holds Tags; Import holds Backups. Recipe cards, quizzes, stories and other content types sit in their own group that starts folded. Nothing was removed; every page is still one click away and in the Ctrl+K search.
- A dashboard that starts simple. A new account sees the essentials first. Charts, status cards and repeat lists are one click away under Customize this screen, and your own choice always wins.
- Warnings where they matter. The update, license and SEO signal notices no longer stack on top of every page; each shows on the page it concerns.
- Tidier forms. The affiliate link form lines fields up in logical rows and uses the same on/off switch as the rest of the panel. Membership and payment settings moved out of Site Information into their own card. In the post editor, Structured Data and Editorial Details start folded until you use them.

### Fixed
- Dark mode no longer shows white boxes. The revenue settings and A/B test cards on the Ads page, and the notices on the Horoscope page, kept light colours in dark mode.
- Pages no longer jump while loading. The Customize and Import pages rebuilt their layout a moment after opening, pushing the content down; they now appear in place.
- The menu highlights the right page. On several plugin pages the menu marked Dashboard as the current page and the breadcrumb showed only Dashboard.
- Ad slots show their status in your language. The badge read Disabled in English on Turkish sites.
- The automatic stories bubble uses your site’s language. On some new Turkish sites it was created as Latest Posts; it now shows Son İçerikler unless you renamed it.

---

## [2.147.1] - 2026-09-23  ·  _Patch_

### Fixed
- A malformed search link no longer takes the search page down. A link such as `/search?q[]=x` sends the search term as a list instead of text. Every theme expected text, so the page answered with a server error. Bots probe addresses like this all the time, which filled the error log and showed search engines a broken page. Values that must be a single piece of text (search, page number, sort order and a few others) are now checked before any page code runs; a list in their place is simply ignored and the page opens normally. The admin panel is not affected.

---

## [2.147.0] - 2026-09-20  ·  _Minor_

### Added
- Forgot your password? Now there is a way back in. The sign-in screen carries a recovery link: enter the account email and a link arrives that is valid for one hour and works only once. Until now there was no way back at all - someone who forgot the admin password had to edit the database by hand, and with two-step verification switched on they were locked out for good. The reset link never switches off an authenticator, because recovery must not become the way around a second factor. Requesting a link shows the same confirmation whether or not the address belongs to an account, so the form cannot be used to find out who is registered on your site. Setting a new password also signs out the “remember me” sessions on other devices. If the site cannot send email yet, the screen says so up front instead of letting you wait for a message that will never arrive.

### Fixed
- Emails now speak your site’s language. Every message the CMS sends - password reset, account activation, welcome, order, invoice, support ticket - was written in Turkish no matter what language the site ran in, while the licence email was English-only in the other direction. Readers of an English site received Turkish instructions they could not follow. Subjects and bodies are now written in both languages and picked to match the recipient, and the diagnostics on the mail test screen follow the same rule.
- The sign-in screen no longer prints the version number. Anyone who could load the page - no account needed - could read exactly which release a site was on. After a security release that turns the open internet into a list of which installs are still behind. The version stays where it is useful: on the dashboard and the Updates screen, once you are signed in.

---

## [2.146.1] - 2026-09-20  ·  _Patch_

### Improved
- Setting up a program shows you the result before you save. As you type the tag or the network address, a sample link appears underneath showing exactly how your links will go out. The link form tells you whether the address you pasted matches a program and where the visitor will actually be sent, and the link list marks every tagged link with its program. Pasting a full address with a path into the domain field now works too.

### Fixed
- Links you add by hand now pick up your program tag too. The programs feature promised that every link to a store domain gets the tag, but only the buy buttons on product reviews did. A link you added yourself, or a plain store address inside a post, went out untagged and the sale was never credited to you. The tag is now applied at the moment of redirect, and to plain store links inside your posts, so every link honours the program you defined.
- Saving Product Reviews settings no longer wipes your Amazon tag. With Affiliate Links switched on, the settings form hides the old tag boxes. Saving that form still wrote the missing boxes back as empty, so a tag that had not been moved to a program yet was lost. The old tag is now left untouched, and the move to programs also runs on any admin visit rather than only when you open the Affiliate Links screen.

---

## [2.146.0] - 2026-09-20  ·  _Minor_

### Added
- Affiliate programs: set your tag once, every link gets it. Until now the tag was an Amazon-only field buried in Product Reviews settings. If you worked with anything else - a local marketplace, a network, a shop’s own scheme - you pasted a tagged address by hand for every single product. Now you define the program on the Affiliate Links screen: the store domain, and either the tag it adds to the link or the redirect address your network gave you. From then on every link to that domain picks it up automatically, including the buy buttons on product reviews. Amazon is preconfigured with its 21 marketplaces, and a tag you already had is moved across on the first visit - nothing to re-enter.

### Changed
- Store buttons other than Amazon are tagged too. Previously only Amazon addresses were stamped; a link to any other shop went out exactly as you pasted it. Now any address that matches a program you defined is tagged on its way out.
- The link list says where each link came from. Links created from product reviews sat in the same list as the ones you added by hand, which read as a second, separate product inventory. Each row now names its product and links straight to it.
- Product Reviews no longer keeps a second tag field. With Affiliate Links switched on, the tag boxes in Product Reviews settings became a place you could type into without effect. They are replaced by the tags in force and a link to the program screen.

---

## [2.145.28] - 2026-09-20  ·  _Minor_
**What owners report, and a tidier product header**

### Added
- A new “What owners report” section on product reviews. A review page tells people what a product does; it rarely tells them what living with it is like after a few months. This field holds three to five sentences on what long-term owners consistently say - the complaint that keeps coming back, the workaround everyone finds, the thing that surprises people. It appears after the verdict, and it is labelled as a summary of owner feedback, not as a test we ran. Write it in your own words: copying review text from a shop breaks that shop’s terms and copied text earns nothing in search.

### Fixed
- Affiliate theme: the score line is aligned again. The label under the stars carried a divider and an indent left over from an older layout, where it sat beside the score rather than below it. That left a stray vertical line and pushed the text out of line with the stars.
- Affiliate theme: the product header no longer leaves a tall gap under the image. The byline and share row now sit under the product photo instead of at the bottom of the much longer right-hand column, so the two sides finish closer together.
- Affiliate theme: the “Pin this” block moved up to just after the reader rating. It used to sit below the related reviews, by which point the reader had already moved on.

---

## [2.145.27] - 2026-09-20  ·  _Patch_
**Two admin banners that would not go away**

### Improved
- “Sample content is installed” no longer forces you to delete it. The only button on that strip removed the posts, so anyone who had rewritten the sample articles and made them their own was stuck choosing between deleting their work and seeing the notice on every page. There is now a second button that keeps everything and simply stops the reminder. The non-destructive choice comes first, and the wording no longer assumes you want the content gone.

### Fixed
- The SEO watch stops talking once the change has settled. Its notice sat at the top of every admin page until you dismissed it by hand - fixing the thing it reported, or putting it back, changed nothing, because a clean measurement never cleared the old notice. From now on, a measurement that finds nothing changed clears it. The history stays in the system log; only the banner goes quiet. A run that could not reach the site at all does not count as clean, so a network problem cannot silence a real warning.

---

## [2.145.26] - 2026-09-20  ·  _Patch_
**The channel card's dropdown stays inside the card**

### Improved
- The Pinterest mode selector fits its card. The two options spelled out when to use each one - “Sandbox (test - before Standard approval)” - which ran past the edge of the narrow channel card and squeezed the dropdown arrow off the end. They now read Test (sandbox) and Live (production); the explanation already sits in the setup notes above, where there is room for it.

---

## [2.145.25] - 2026-09-19  ·  _Patch_
**The English admin speaks English**

### Improved
- Social connection fields no longer spill out of their card. In the narrow channel cards the App ID and secret boxes could not shrink below their default width, so they ran past the card edge.

### Fixed
- Turkish no longer shows up in the English admin. A number of screens still printed Turkish whatever language you had chosen: the billing details page in full, ticket status labels, the legal page generator link, a couple of buttons and one screen-reader label. They now follow the panel language. Our own leak detector had missed them because it only looked for letters unique to Turkish, and a word like “kaydet” has none - it now also checks words visible on screen that are Turkish without those letters.
- The error and maintenance pages pick one language instead of printing two. When the database is unreachable the site cannot read its own language setting, so these pages used to print an English paragraph followed by a Turkish one. They now choose: the site language when it can be read, otherwise the visitor’s browser language, otherwise English - and the page’s `lang` attribute finally matches what is written on it.

---

## [2.145.24] - 2026-09-19  ·  _Patch_
**Hashnode connects for real**

### Fixed
- Hashnode can now actually be connected. It was listed as a channel in the previous release but never reached the code that publishes: a platform has to be declared in three places, and one of them was missed, so the connection simply returned nothing. All three now agree, and the release gate checks that they keep agreeing - a channel that is advertised but silently does nothing is worse than one that is not offered at all.

---

## [2.145.23] - 2026-09-19  ·  _Minor_
**Hashtags on every channel, and Hashnode joins the list**

### Added
- Hashnode is now available as a publishing channel. The full article is syndicated with a canonical link pointing back to your own site, so search engines still treat you as the original source. Connect it with a personal access token and your publication address under Social → Connections.

### Improved
- Every social post now goes out with hashtags, not just Pinterest ones. A post with no tags of its own used to reach Pinterest with a made-up hashtag and reach every other network with none at all. There is now one rule for all of them: the post’s own tags come first, then the product’s brand, then its category, aiming for three to five tags. Nothing is invented - if those sources run out, the post simply goes out with fewer. A new Default hashtags box under Social settings lets you supply a short list that tops up what the post cannot fill.
- Each network gets the number of hashtags it actually wants. Five was applied everywhere. Reddit, Discord, Tumblr and Dev.to now get none in the body, because a hashtag there either does nothing or means something else entirely (in Discord it is a channel link, and Tumblr and Dev.to have their own tag field we were already filling). Pinterest, X and Bluesky get three, where the character budget is tight or a wall of tags reads as spam. Mastodon, LinkedIn, Instagram, Threads and the rest get up to five.

---

## [2.145.22] - 2026-09-19  ·  _Patch_
**Pin hashtags are terms again, not squashed headlines**

### Fixed
- Pinterest pins no longer carry a hashtag made out of the whole headline. When a post had no tags of its own, the pin description fell back to the post’s focus keyword and title - both of which are sentences. Spaces are not allowed in a hashtag, so they were pressed into one word and the pin went out with something like `#furminatordesheddingtoolreview`: thirty characters nobody has ever typed into a search box. The fallback now proposes short terms only - the product’s brand and the post’s categories - and anything longer than three words is dropped rather than mashed. Pins also carry at most three hashtags instead of eight, because a wall of tags reads as spam on Pinterest.

---

## [2.145.21] - 2026-09-19  ·  _Patch_
**The end-of-article pin block fits the page**

### Fixed
- Affiliate theme: the “Pin this” block at the end of an article now sits inside the page, not across it. The block was printed without the wrapper every other full-width section uses, so it ran to the edge of the browser window while its text stayed pinned to the left, leaving a wide empty gap on the right. It also borrowed the styling of the small in-article save box, which was drawn for the narrow article column. It now has its own layout - image, text and button across three columns - and folds down sensibly on a laptop and a phone.

---

## [2.145.20] - 2026-09-19  ·  _Patch_
**Images carry their own alt text, and the pin button saves the right picture**

### Added
- Affiliate theme: a “Pin this” block at the end of an article. A vertical 2:3 image with the article’s own sentence already written into the pin description, so a reader who saves it does not land on an empty description field. The product photographs on the page are marked as not pinnable, so the save button can no longer pick the wrong one.

### Improved
- Every image can now carry its own alt text, and the site uses it. The media library has had an alt text field for a long time, but the themes ignored it: a featured image, a product photo and a related-article thumbnail on the same page all printed the article title. For a reader using a screen reader that is three images described identically, and for Google Images it is three pictures with nothing to tell them apart. Alt text is now read from the library entry, and the title is only the fallback when the entry has none. Nothing to switch on - fill in the alt text on an image and every place that image appears starts using it.
- Social preview images describe the picture, not the headline. The `og:image:alt` tag repeated the post title, which told a reader who could not see the image nothing they were not already reading next to it. It now uses the image’s own alt text. `twitter:image:alt` was never sent at all and now is.

### Fixed
- “Save to Pinterest” now saves the image you designed for it. On a product review the save button picked up the plain product photograph on its white background, because that was the image sitting next to the button. Pinned to a board it became an unreadable square. The button now saves the article’s featured image, and the box that previews it is shaped 2:3 - the proportion Pinterest actually shows - instead of 3:4.

---

## [2.145.19] - 2026-09-19  ·  _Patch_
**Your affiliate tag is read from settings, not baked into old links**

### Fixed
- Changing your affiliate tag now applies to links that already exist. The tag was written into each store link at the moment the product was saved, and only a save on the plugin’s settings screen refreshed those links. So if the tag changed any other way - a new Amazon account, a restored backup, an import, a change made outside the settings form - every link kept pointing at the old tag. Nothing looked broken: the page worked, the redirect worked, and the sale was simply credited to an account that no longer existed. The tag is now read from your settings at the moment a visitor clicks, so the current tag always wins. A marketplace you have no tag for is left untouched, because sending a visitor there with someone else’s tag earns nothing.

---

## [2.145.18] - 2026-09-18  ·  _Patch_
**List pages do far less work to draw the same screen**

### Improved
- List pages now run close to half the database queries. A list of posts asked the database about each card separately - this card’s author, this card’s categories, this card’s reaction counts - so a twenty-two card home page could run seventy-nine queries, most of them fetching the same few authors over and over. Lists now ask once for everything the page needs. Measured on identical content: the Personal theme’s home page went from 79 queries to 40, Entertainment from 82 to 50. Nothing on the page changes; it simply takes less work to draw.
- The author’s title now appears on the Personal and Trends themes. Both themes carried their own copy of the author lookup and neither copy returned the job title, so what you typed into the profile page never reached the author card. There is now a single lookup for the whole product, and it returns every field.

### Fixed
- A setting saved while a page is being built is now seen by the rest of that page. Settings are read from the database once per page load and kept in memory for speed. Saving one wrote to the database but left that in-memory copy untouched, so any step that saved a value and then read it back in the same page still saw the old one - no error, no warning, the value simply appeared not to have been saved. Activating a theme had the same shape: the remainder of that request kept using the previous theme’s layout. Both the settings and the active theme now refresh the moment they change.
- Best-of lists no longer link to posts you kept private. The affiliate theme’s list section looked up a product’s review page by id and checked only that it was published, missing the visibility filter every other list query applies - so a review set to private or written in another site language could surface as a card on the home page.
- Two image frames in the affiliate theme could collapse. The card image is a link, and a link is inline by default, which makes the fixed aspect ratio have no effect: the frame did not reserve its space, so the layout could jump while images loaded. The score table and article cards now declare the frame properly.

---

## [2.145.17] - 2026-09-18  ·  _Patch_
**Internal links now use anchor text that means something**

### Fixed
- Automatic internal links sometimes used meaningless anchor text. Phrases were taken from the whole title, including the sentence after the colon, so a link could read “people buy” or “stop thinking” and point at a product review. The title before the colon names the subject; the part after it is a sentence about it, and sentences make poor links. Phrases now come from the subject, so anchors read like “Apple Watch” or “air fryer”. Measured on a 39-post site: four of seventeen links were of the bad kind.

---

## [2.145.16] - 2026-09-18  ·  _Patch_
**Confirmed price alerts, faster first paint and titles that fit**

### Improved
- Round-up pages no longer claim to be someone else’s review. Putting a best-of list or a comparison inside an article printed full review markup for every product listed, each pointing at a different address - the page was telling search engines it was the review page for products it only mentioned. Those pages now publish a proper list instead, with each entry linking to its own review.
- Fonts no longer hold up the page. The font stylesheet was loaded in a way that blocks drawing, so when Google’s font service was slow or unreachable the page waited for it: we measured a page taking 15 seconds to show while the server itself answered in half a second. Text now appears immediately and the font swaps in when it arrives.
- Long titles keep their words instead of the site name. Search results cut the title at about sixty characters, and “| Site name” was always appended - on a long headline the suffix was never visible anyway but it ate the space. The site name is now added only when it fits; search engines still read it from the page’s structured data.

### Security
- Price alerts now require confirmation. The form accepted any address, so someone could have put another person’s email on a product without their knowledge. A confirmation link is sent first and alerts go only to addresses that clicked it; requests nobody confirms are deleted after seven days.

---

## [2.145.15] - 2026-09-18  ·  _Patch_
**A fresher update date for reviews, and a readable robots.txt notice**

### Fixed
- Editing a product did not refresh the review’s update date. Product details live apart from the article, so changing a price, a specification or a question changed what the page shows while search engines were still told the page had not been touched since the article itself was last saved. The date now follows whichever was edited last.
- The SEO watch could not show what changed in robots.txt. It printed the before and after values, but robots.txt repeats the same rules for every crawler it names, so the part that fitted on screen read “allow: / | allow: / | allow: /” on both sides - identical, and no help at all. The notice now names the rules that were added or removed.

---

## [2.145.14] - 2026-09-18  ·  _Patch_
**Clickable cards, a sectioned product form and a warning for posts hidden from search**

### Improved
- The product editing screen is a workspace now. Sixty-five fields ran down one long column and the width was capped, which left the screen half empty and the fields cramped. The form now uses the full width and is split into named sections, each with a line explaining what belongs there; a sticky list on the right jumps to any section, marks the one you are reading, shows how many fields each one holds, and keeps Save within reach. Ctrl+S saves.
- Questions and answers are readable by answer engines. The FAQ on a review page is now published as structured data when it is visible on the page. Google has limited FAQ rich results to official and health sites since 2023, so this is not about a search result box: question and answer pairs are the form AI answers quote most readily.
- The author archive report says what you are missing. It only said that author archives are noindex by default. It now also says how many of your authors pass the threshold, and why the page matters on a review site: a reader and a search engine both want to see who tested the product.

### Fixed
- Card bodies still did not open the article. The overlay that was supposed to make the whole card clickable sat on the heading rather than on the heading’s link, so it covered the card without being a link: it swallowed the click and disabled the cover photo’s own link underneath. Blog cards, review cards, score cards and best-of cards now open from anywhere on the card.
- The home page carried two H1 headings. The site name in the header became an H1 on the home page while the headline section printed one as well, so the page’s main heading announced the brand instead of the subject. The site name is now an H1 only when the headline section is absent, so the page always has exactly one.
- Nine published guides were hidden from Google. Sample content ships marked “noindex” on purpose; when those posts are turned into real articles the mark stays behind and nothing says so. The SEO report now lists every published post that carries it, with a link to each.
- Affiliate redirects were open to crawlers. Every store button goes through a counted redirect; those addresses are now closed in robots.txt, so crawl budget is spent on your pages rather than on redirects.
- The affiliate disclosure was only in the footer. On a review page the first store button appears long before it, so a reader could click without ever being told the link earns a commission. A single line now sits under the buy buttons, and it can be switched off in the customiser if you disclose elsewhere.
- Footer links to your legal pages went through a redirect. Two parts of the system disagreed about the canonical address of a privacy or terms page when you have not written your own: the router served one address and the footer linked to another, so every one of those links took a 301. Both now read the same list.

---

## [2.145.13] - 2026-09-18  ·  _Patch_
**Calmer blocks, clickable cards, a visible comment button and a rebuilt product form**

### Improved
- The review page blocks are calmer. The reaction bar, the author card, the price history and the price alert each had a coloured stripe on top and a frame on all four sides. That stacking of outlined boxes is the look of a generated page, so the stripes are gone and the blocks are separated by space and a single hairline instead.
- The product editing form was rebuilt. Sixty-five fields sat in one ragged column with section headings stuck to the hint above them. Fields are now in even columns, each section has room and a rule above it, repeated rows read as numbered cards, and the Save button follows you down the page.
- The Model field says what it wants. It was being filled with variant details such as a size, so it now asks for the manufacturer’s model number and points variant details to the Specifications section.
- Store buttons name the store. “Check best price” read like a link to a comparison site; the button now says “Buy on Amazon”, or whichever store the link actually goes to.
- How we review products, rewritten. The section claimed hands-on testing over extended periods and counted “products tested”. That is not what this kind of site does, so the four steps now describe the real process and the numbers say what they actually count.

### Fixed
- Cards in the highest-scores block only responded on the title. A reader clicking the product photo got nothing. The photo and the whole card now open the review, and the same was done for the best-of list cards.
- The Post Comment button was invisible. It had no styling, so it rendered as plain black text on the page background and did not look like a button at all.
- The share label sat above its buttons instead of beside them, because a bottom margin left over from another layout pushed it up.
- The slider timer bar moved in visible steps. It animated its width across 34 pixels, which reads as stuttering; it now animates smoothly and respects the reduced-motion setting.
- Blog cards on the home page had no real cover photos, only generated purple gradients. Every guide now carries a photograph of the products it is about.

---

## [2.145.12] - 2026-09-18  ·  _Minor_
**Tell me when the price drops**

### Added
- Readers can ask to be told when a price drops. A short form sits on the product page next to the price history: the reader leaves an email address, and when you next save that product at a lower price a single email goes out with the old price, the new one and a link back to your review. Every email carries a one-click unsubscribe link, and clicking it a second time says the alerts are already off rather than warning about a broken link.
- It only ever writes when the price really falls. Raising a price notifies nobody, and a reader who signed up at a lower figure is not emailed about a price above it. Nobody receives the same drop twice.
- Sending does not hold up your save. A drop marks everyone waiting in one step; the emails then go out in the background, twenty-five at a time, without you setting up a scheduled task. Where the newsletter plugin is installed its own delivery settings are used.
- The form never appears on a product without a price, because there would be nothing to promise. It can also be switched off for the whole site under Product Reviews, or per theme under Customize.

---

## [2.145.11] - 2026-09-18  ·  _Patch_
**Product sections were built twice, and an image-less product broke its page**

### Improved
- The Affiliate theme now tells you which plugins it needs. Activating it brings up the recommended plugins card with one-click activation and a line on what each one is for: without Product Reviews the posts are ordinary blog posts, and without Affiliate Links the store buttons are not counted and every visitor goes to the same store. The theme also lists where each homepage section pulls its content from.

### Fixed
- A product with no image took its own review page down. The save-for-later box asked for the product photo without checking that one exists, and the page answered with a server error instead of the review. Any product you had not uploaded an image for was affected. The box is now skipped when there is no image, and the page renders.
- Every product section was being built twice. The Affiliate theme draws the product header, features, pros and cons, specifications and FAQ itself, and the Product Reviews plugin was adding its own copy of all of them underneath. The theme was hiding the copies with a styling rule, which had two costs: the duplicate text stayed in the page for search engines to read, and a shortcode you placed on purpose was hidden along with it. A theme can now declare that it draws these sections, and the plugin stops building them. Shortcodes you write yourself keep working.
- The reader rating box appeared twice on product reviews, for the same reason.

---

## [2.145.10] - 2026-09-18  ·  _Minor_
**Each visitor to their own Amazon store, plus price history**

### Added
- Every visitor now lands in their own country’s Amazon store. Someone reading your review from the UK goes to amazon.co.uk, someone from Turkey to amazon.com.tr, and each click is counted with that country’s own tag. Before this, all of that traffic went to one store and earned nothing outside it. The decision is made at the moment of the click, so it works even though the page itself is cached. It only ever sends a visitor to a store you entered a tag for, because a click sent to an untagged store earns nothing.
- Tags for all twenty-one Amazon marketplaces. The settings screen offered five; the rest could not be filled in even though the product supported them. Poland, Brazil, Singapore, Saudi Arabia, Belgium and Egypt were added as well.
- Price history, with the lowest price you recorded. Every time you update a product’s price it is recorded, and the review can now show that history as a chart with the lowest and highest figures. When the current price is the lowest one yet, the card says so. The chart is drawn on the page itself, with no external library and no script.
- Fill a product in from its Amazon address. Paste the address or the ASIN and the product identifier, the store link and the cover image arrive on their own. The name, brand and price stay with you: Amazon does not allow reading its page content, so nothing is invented.

### Fixed
- The price history table had been filled in on every save since the feature shipped, and nothing ever read it. The recorded prices are now shown.

---

## [2.145.9] - 2026-09-17  ·  _Patch_
**Product reviews pass the Rich Results Test**

### Fixed
- Product reviews were failing Google’s Rich Results Test. Every review page carried an offer block with no price, and Google rejects that: an offer has to state a price. The page was being judged as a merchant listing, which is the wrong category for a site that reviews products rather than selling them. Reviews now publish as product snippets, which is the category they belong in, and the star rating still shows. When you do enter a price, the offer is published in full with currency, validity date, condition and seller, so that path passes too.
- The review score was being published twice, once as a self-awarded average. A page with no reader votes still claimed an average rating of one vote, which was the site rating itself. Search engines treat that as self-serving. The editorial score now travels as what it is, a signed review, and the average rating appears only once real readers have voted.
- Product images were published as site-relative paths instead of full addresses, and only the main image was sent. Gallery images now go out too, as full addresses.
- A review is now signed by its author. The writer’s name, the publication date, the last update and the verdict text are all published with the review, instead of an unnamed company byline.

---

## [2.145.8] - 2026-09-17  ·  _Patch_
**Affiliate theme: build the review page block by block**

### Added
- The product review page can be built block by block. Customize → Post page now carries a switch and a design picker for every part of a review: the quick verdict box, the thumbnail strip, key features, pros and cons, specifications, the FAQ, the video, the final verdict panel with its score bars, the reader rating and the save-for-later box. Each design picker shows a small preview of what you are choosing, so nothing has to be saved to find out what it looks like.
- Quick verdict box. A review can open with a summary card that lists the score, who the product suits, the standout feature and the price range, so a reader who only wants the answer gets it in the first screen. It can also run as a full-width strip, or be switched off.
- Save-for-later box. An invitation under the article to pin the review to a Pinterest board, in a wide or a narrow design. It appears on blog posts as well as reviews.
- Buy card contents are now optional. Customize → Sidebar can switch the score, the price, the share buttons and the newsletter form in the sticky buy card on and off separately.
- The headline no longer has an empty half. On the home page the category cards now sit beside the headline as a two-column tile set, each in its category colour, instead of running as a separate strip underneath. A switch in Customize → Homepage puts them back in the strip.
- Homepage spacing and motion. The space between homepage sections is now a slider, the review counts on category cards can be hidden, and the lift that cards make on hover can be switched off for a calmer page.

### Improved
- Author box rebuilt. It now shows the writer's job title, the subjects they actually cover on the site and their social profiles as icon buttons, next to a full-size portrait. The job title was being read from the database but never printed, so every author box was missing it.

### Fixed
- Affiliate theme: the site icon, the web app manifest and the structured data block were missing from this theme's pages. The tab showed no icon and search engines received no JSON-LD. The other fourteen themes already printed all three.
- Affiliate theme: hovering a key-feature card cut off its top edge, because the grid around the cards was clipping anything that moved outside it.
- Affiliate theme: an opened FAQ answer sat flush against its question with no space between them.

---

## [2.145.7] - 2026-09-17  ·  _Patch_
**New positioning: a next-generation, smart CMS**

### Improved
- New positioning: a next-generation, smart CMS. The home page headline, the site tagline, the meta descriptions, the admin login screen and the license screen now say the same thing. jekcms was described everywhere as a blog CMS, which undersold it: the same core runs news sites, review and affiliate sites and company sites, and the wording no longer narrows it to blogs.
- Marketing site typography. Every long dash used as a separator was replaced with a plain hyphen across the site, including the changelog and the blog, so the copy reads the way a person writes rather than the way a machine does.

---

## [2.145.6] - 2026-09-17  ·  _Patch_
**Affiliate theme: 3:4 product images, rebuilt related block and styled sidebar widgets**

### Improved
- Affiliate theme: product images are now 3:4 everywhere. Review cards, the product header and its gallery, the score board, the most-read list, related reviews, blog cards and the article cover image all use the same portrait ratio, so a grid no longer mixes square and landscape crops.
- Related reviews rebuilt. The "You might also love" block now uses the same card design as the home page, with a score badge, verdict, rating and price, and falls back to article cards when there are no other products in the category.
- Sidebar widgets are styled. The author card, table of contents, share card, recent posts, categories, tags and newsletter widgets all render as proper cards in this theme instead of unstyled text.
- Author box and reaction bar redesigned. The author box sits flush in the article column with a solid accent avatar, and the reaction bar now renders inside the content column as a centred card instead of spanning the page.

### Fixed
- Affiliate theme: the product cards carried a comparison button that led nowhere, and the theme script printed debug output to the browser console. Both are gone.

---

## [2.145.5] - 2026-09-17  ·  _Patch_
**Affiliate theme: redesigned product review page**

### Improved
- Affiliate theme product review page redesigned. The header now pairs a square product shot with a gallery, a score badge and a card that holds the price and store buttons, next to the title, brand and model, the score with stars, the one-line verdict, the review meta and sharing. Below it an at-a-glance strip shows rating, who it is for, the key highlight and price, and the jump bar carries a buy button. Key features are numbered cards, pros and cons are colour-coded panels, specifications are a two-column grid, the FAQ is an accordion, and the final verdict is a dark panel with the score, per-criterion bars and the call to action. Product videos from YouTube or Vimeo now get their own section, and the sidebar card shows the product thumbnail, score, price, buy button and other stores.

---

## [2.145.4] - 2026-09-17  ·  _Patch_
**Affiliate theme: redesigned footer**

### Improved
- Affiliate theme footer redesigned. A navy footer with the brand block and social buttons on the left, four link columns with accent headings (categories show their review counts), a trust strip with review count, category count, average score and an "independent testing" note, the affiliate disclosure in its own labelled row, and a bottom bar with copyright, platform credit, light/dark switch and a back-to-top button. Fully responsive and styled for both light and dark mode.

---

## [2.145.3] - 2026-09-17  ·  _Patch_
**Affiliate theme: modern home page with most-read and score board**

### Improved
- Affiliate theme home page redesigned. Latest reviews now sit in a bento grid with one large lead card and scored cards (rating badge, one-word verdict, stars, price and a "Check price" button); a new "Most read" section ranks the six most-viewed reviews with a numbered lead card and list; a "Highest scores" board shows the top-rated products with their badges; category cards, best-of lists and blog articles use the same modern card language, and every section has a consistent header with subtitle and "View all" link. All sections are toggled and ordered from the Layout Studio.

### Fixed
- Affiliate theme: blog articles rendered with a wide share column and a narrow text column; the article layout now keeps its 60px share rail and full-width text, and the author box shows the large avatar next to the bio.

---

## [2.145.2] - 2026-09-17  ·  _Patch_
**Affiliate theme rebuilt on the original ReviewPanel design**

### Improved
- The Affiliate theme now carries the full ReviewPanel design. Home page with product slider, headline block, category strip, latest-review cards, best-of lists, blog grid, newsletter box and the "How we review" process; product pages with the framed image header, store buttons, score, quick verdict box, key features table, pros and cons, specs, FAQ, final verdict and a sticky buy box; category pages with subcategory cards, sort bar and review cards; matching blog, author, search, legal and error pages. Light and dark mode, per-category accent colours and the full-screen mobile menu are all included.

---

## [2.145.1] - 2026-09-16  ·  _Patch_
**Footer columns pick any menu; newspaper footer shows the legal pages**

### Improved
- Footer columns can now show any menu you created. In Appearance → Footer, a menu column offers every menu from the Menus page, not only the ones assigned to a location, so a four-column footer can carry a different menu in each column.
- The newspaper footer no longer hides the legal links. Privacy Policy, Terms of Service, Cookie Policy and similar pages were missing from the newspaper footer entirely; they now appear in the bottom legal row, and a link already shown in a column is not repeated there.

---

## [2.145.0] - 2026-09-16  ·  _Minor_
**Affiliate theme: product hero, scored cards, best-of lists, jump-to strip and sticky buy box**

### Added
- Affiliate theme - the 15th theme. Built for product review and affiliate sites: a product hero with score, quick verdict and store button, a top-rated grid with rank and score badges, best-of list cards, a sticky "Jump to" strip that follows the post's headings and product sections, and a sticky buy box in the sidebar. Warm pink and navy, DM Sans, sharp corners; every colour follows the customizer.
- Accent colour per category. Post and category pages can take a fixed accent colour per category, automatically or from a slug-to-colour map in Appearance → Colours. Turn it off and every page uses the primary colour.
- Product Reviews plugin works out of the box with the theme. Post cards show the score, the plugin's boxes take the theme's palette and corners, and the footer carries the affiliate disclosure from Product Reviews → Settings. Without the plugin the theme runs as a regular blog theme.

---

## [2.144.0] - 2026-09-16  ·  _Minor_
**Product Reviews plugin: scores, pros and cons, best-of lists, comparisons and tracked store buttons**

### Added
- Product Reviews plugin. Turn any post into a product review: score with breakdown, one-line verdict, who it is for, pros and cons, key features, spec table, FAQ and badges such as Editor's Choice. Store buttons carry your Amazon tag automatically, go through click-counted links when the Affiliate Links plugin is on, and every box prints the affiliate disclosure Amazon requires.
- Best-of lists and comparison tables. Rank products into a "Best of 2026" list with badges and notes, or put two or three products side by side with their shared specs, scores, prices and buttons. Both are shortcodes you can drop into any post or page.
- Reader star ratings and rich results. Readers rate a product in one click; the average feeds Product and Review structured data together with your editorial score, so reviews can show stars and prices in search results.

---

## [2.143.2] - 2026-09-16  ·  _Patch_
**No more "setting changed" banner after updates; page editor shows only fields in use**

### Improved
- The dashboard no longer shows a "1 setting changed in the last 15 minutes, undo?" banner after updates. The system's own flags were tripping it, so a site you never touched greeted you with a warning after every update. The banner is gone; settings history and undo live on their own page.
- The page editor now lists only the fields your site actually uses. It used to offer 180 fields across the marketing pages, and 143 of them were read by nothing, so an edit there changed nothing on the site. Those fields are gone; what remains is exactly what the pages render.
- Reports and the dashboard no longer break on installs without the social plugin or with an older newsletter table. The Reports page adapts to whichever subscriber timestamp column exists, and the social pipeline widget only links to the plugin when it is installed.

---

## [2.143.1] - 2026-09-16  ·  _Patch_
**Lapsed licences keep full updates; free-key link on activation; settings history shows only your changes**

### Improved
- A lapsed licence keeps receiving full updates, theme updates included. Your premium theme keeps running after your licence lapses, so it now keeps getting its updates too instead of drifting away from the core. Plugins, AI and the customizer stay off until you renew; the licence page now shows where to renew and how quickly your rights return.
- Free edition: the activation screen now says where to get your free key. Updates need a licence key; a free one comes from your jekcms.com account, and the link is right on the screen.
- Settings history now shows only the changes you made. The system's own timestamps and version records used to fill the list with dozens of entries and carried an undo button that could roll back internal state. They are no longer recorded, listed or undoable; what remains is your own changes with a real undo.

---

## [2.143.0] - 2026-09-16  ·  _Minor_
**Partner Program 2.0: share-link attribution, channel stats, commissions on renewals, in-panel agreement**

### Added
- Your share link now earns commission on its own. Anyone who arrives through jekcms.com/p/YOURCODE and pays within 30 days is credited to you, even if they never type the coupon.
- Channel-tagged links and a 30-day click chart. Create a separate link for YouTube, Instagram, X, your blog or any custom tag; the panel shows clicks, sales and conversion per channel, plus a daily chart.
- Renewals and upgrades earn commission too. A customer you referred stays yours: their licence renewals and plan upgrades are credited to you at the same rate. Installation, migration, hosting and care services stay fixed-price and outside the commission base.
- Accept the Partner Program agreement in your panel. The full text is shown in the panel; one click records the version, date and IP, and a copy of the text is e-mailed to you. When the text changes, the panel asks again.

### Improved
- Partner commissions are calculated on the licence only. Services are left out of the commission base, in line with the promo-code rule.
- Services are sold as their own products on the payment side. A service bought on its own is charged at its own list price under its own name on the invoice.
- Partner Program Terms updated. Link attribution, coverage of renewals and upgrades, and the fixed-price rule for services are now spelled out in the terms.

---

## [2.142.4] - 2026-09-16  ·  _Patch_
**Promo codes at checkout - for licences only, never for services**

### Added
- Enter your promo code on the checkout page. The discount shows in the order summary before you pay, so the total you see is the total you are charged. Codes apply to the licence only; installation, migration, hosting and care services are always at list price.

### Improved
- Each service can have its own product on the payment side. A service bought on its own is charged as that product at its own price; a service bought together with a licence is added to the licence payment.

---

## [2.142.3] - 2026-09-16  ·  _Patch_
**Clearer “after payment” steps, and your checkout note travels with the order**

### Improved
- “What happens after payment” now reads as a timeline. Three numbered steps with a timing label each - right away, in 30 minutes, within one business day - so you know what to expect before you pay.
- The note you leave at checkout reaches the team with the sale. Whatever you write in “Anything we should know?” is now in the sale notification e-mail as well as on the order page, so the person doing your installation sees it first.

---

## [2.142.2] - 2026-09-16  ·  _Patch_
**The checkout page keeps your language and reads more clearly**

### Improved
- A clearer checkout. A step strip shows where you are (account, order, secure payment, licence), the plan card lists what is included, and the agreement box, the pay button with the live total, and the security notes now sit together in the order summary. A short “what happens after payment” list closes the summary.

### Fixed
- Coming from the Turkish pricing page, the checkout opened in English, and the TR button led to a missing page. The site header worked out the language from the address, and checkout addresses carry no language part. Checkout now follows your portal language, and the EN/TR buttons switch it in place.

---

## [2.142.1] - 2026-09-16  ·  _Patch_
**The Buy button works when you are signed in, and the service cards match the plan cards**

### Improved
- The service cards under the plans now use the same layout, type and price style as the plan cards, with a shorter, scannable list. Each card also offers a Telegram button when a group link is set in Settings.
- The Add-on Services screen in the admin panel lists the catalog and the job queue in the standard table layout.

### Fixed
- Signed-in visitors could click Buy and nothing happened. The pricing page is served the same to everyone, so the button always tried to open the sign-up window - and for a signed-in visitor that window is not on the page. The button now goes straight to checkout when you are signed in and opens the sign-up window only when you are not.
- Writing to us about a service now starts with the right subject. The contact form opens with Sales selected and a short message naming the service you clicked, so you do not choose it twice. The Enterprise card does the same.

---

## [2.142.0] - 2026-09-16  ·  _Minor_
**Installation, migration, hosting and monthly care - added at checkout**

### Added
- Four services you can order with your licence. Installation on your own hosting ($49), installation with WordPress migration ($99), jekcms Hosting ($99 a year) and Monthly care ($49 a month). Each is done by the jekcms team; the pricing page explains what is included and how long it takes.
- A checkout page that shows your order before payment. Buying a plan now opens a summary of your account and plan with the services listed beside it. Tick what you need, the total updates as you go, then continue to secure payment as before. Nothing is charged until you complete the payment.
- Services you bought appear in your customer portal. A new Services page shows each one with its status - waiting, in progress, completed - and the next step. Your order confirmation e-mail lists them too, along with what happens next.
- Existing customers can order a service on its own. No new licence is needed; the Services page in the portal takes you straight to payment.

### Improved
- Buying now asks you to sign in first. The Buy button opens the sign-in or sign-up window and brings you straight back to your order afterwards, so every order is tied to your account from the first step.

---

## [2.141.4] - 2026-09-16  ·  _Patch_
**The SEO watcher no longer raises an alarm every time you publish**

### Fixed
- Publishing a post could trigger a critical SEO alert. The watcher sampled your newest post, so each new post moved that sample to a different page and the two pages were compared as if one had changed into the other - a “canonical moved” alarm with nothing actually wrong. It now watches your most-read post and only ever compares a page with itself.
- A growing sitemap was reported as a change. Every new post raised “sitemap 34 → 35”, and the same site-wide notice was repeated once per sampled page. The sitemap count now only counts when it drops by a meaningful amount, and site-wide checks are reported once.
- The alert was hard to read and easy to lose. The panel strip printed the raw log line, and the “Review” link cleared the alert without ever showing its contents. The strip now says what changed in plain language, and the SEO Status page lists the full finding before dismissing it.
- Older sites still described every page as “Welcome to our blog”. The fresh-install fix in 2.140.1 did not reach sites that were already running; that placeholder is now cleared on existing installs too, so pages fall back to the description you wrote.
- The editor showed “Index, follow” for posts that were actually hidden from search. Sample posts are seeded as no-index so that identical text across thousands of sites is not treated as duplicate content, but the stored value did not match the editor’s options and the wrong choice appeared selected. The editor now reads the value correctly and says plainly when a post is hidden from search engines.

---

## [2.141.3] - 2026-09-16  ·  _Patch_
**Online purchases now issue the one-year licence the pricing page describes**

### Improved
- Form attachments reject a few more script-type extensions on every setting, and pruned spam submissions take their attachments with them.

### Fixed
- A licence bought online was issued without an end date and with six months of support. The annual model applied only to licences created by hand; the checkout path still wrote the old open-ended licence. A licence bought online now carries its one-year term, and support runs for that same year, exactly as the pricing page says. Licences already issued are left as they are.
- Renewal reminders could arrive twice in the same minute. The 30-day and 7-day reminders both matched a licence that had received neither, so a recently sold licence got both e-mails at once. The two windows no longer overlap, and a licence that lapsed long ago is no longer told today that it has just lapsed.
- The pricing page footnote still described the old model. Under the plan cards it said the licence was permanent and updates free forever; the contact form's automatic reply spoke of six months of support. Both now describe the annual licence with support included.
- Legal page section numbers were doubled. The generated privacy and terms texts already number their headings; the table of contents added its own number in front, producing “1. 1. Scope”. One number now.
- A lapsed licence screen called your plan “Free”. When the term ends the server lowers the rights to the free tier, and the panel showed that tier name instead of the plan you bought. It now names your plan, so you know what you are renewing.

---

## [2.141.2] - 2026-09-16  ·  _Patch_
**Theme previews show the current image, at the right proportions**

### Fixed
- Theme previews in your panel could stay months out of date. The preview image is cached for a year and its address never changed, so once your browser had a copy it kept showing it - a theme could be redesigned and your Themes page would still show the old screenshot. The address now carries a stamp that moves, so a new preview reaches you within the hour.
- The theme card was scrolling the wrong part of the preview. Each card reveals a tall screenshot by sliding it, and that slide was calculated from one fixed size assumed for every theme. A taller screenshot never showed its lower half; a shorter one slid past empty space. The proportions are now read from the image itself.
- The setup wizard had the same stale previews. Its theme cards carried no stamp at all, so a first-time installer could be choosing from screenshots that no longer matched the themes.

---

## [2.141.1] - 2026-09-15  ·  _Patch_
**The contact page names its departments in your language**

### Fixed
- On the trends theme, the contact page listed its departments in English whatever language the site was in. Those three names are yours to write, but until you do the page falls back to its own list - and that list was fixed English text, so a Turkish site greeted visitors with “Editorial desk”, “Partnerships” and “Support”. The fallback now follows the site language.

---

## [2.141.0] - 2026-09-15  ·  _Minor_
**Forms accept file uploads, and newsletter sign-ups actually reach you**

### Added
- Form fields can now be file uploads. A CV, a scanned invoice, a screenshot - you set which extensions you accept and the size limit, per field. The file is checked three ways before it is kept: the extension must be on your list, the content must actually match that extension, and executable or script types are refused outright no matter what you allow.
- Uploaded files are private, not public. They go into a folder that is closed to direct access, under a random name, so the address gives nothing away about who sent it. You download them from the submission screen in the panel, and the notification email carries that link rather than the file itself.

### Fixed
- On one theme a newsletter sign-up never reached the site at all. The travel theme's form waited a second and a half and then said “Subscribed!” without contacting the server once, so every address typed into it was lost.
- Newsletter forms had no bot trap. The server has looked for one for a long time, but no theme - and not the plugin's own embedded form - ever printed the field, so that check simply never ran on this channel. It is now in place everywhere. Deliberately without the timing check that goes with it: that one measures how fast the form was filled in, and someone who types their address quickly would have been dropped without being told.
- A successful sign-up could report failure. Two themes asked the server for a page and then tried to read it as data; the read failed, so visitors who had in fact just subscribed were shown an error and typed their address again.
- The instruction that matters most was being thrown away. A sign-up is only finished when the visitor confirms it by email. One theme replaced that sentence with a two-second “Success!” on the button, so nobody learned there was a second step - and those sign-ups stayed pending forever.
- Sign-up replies came back in Turkish on English sites. Every message in that flow was fixed Turkish text, whichever language the site was set to.
- The contact form on two themes submitted to an address that did not exist. Filling it in and pressing send produced a 404 page and the message was gone - no copy stored, no email sent, and nothing to tell the site owner it had happened.
- Opening a form submission showed the form editor instead. The button on the submissions list left out one parameter, and that button is the only way into a submission, so messages could be listed but not read.

---

## [2.140.1] - 2026-09-15  ·  _Patch_
**A site with no posts yet now looks finished instead of broken**

### Fixed
- An empty homepage used to show nothing at all. On some themes the header ended and the footer began with not one line in between, because every homepage section quietly renders nothing when there are no posts. A visitor landing there had no way to tell the site apart from a broken one. Every theme now says so plainly, and the themes that already had their own wording keep it.
- The footer could float in mid-page. On nine of the fourteen themes, a page shorter than the screen left blank space below the footer - measured at 365px on one theme. It only ever showed on short pages: an empty site, a 404, a search with no results, a single short post.
- Empty boxes are no longer drawn. A sidebar widget with nothing to show still drew its container, and a footer column with an empty list still printed its heading. Both now stay out of the way until they have something to say.
- Every fresh install used to publish an English placeholder as its description. Regardless of the language you chose, every page carried `<meta name="description" content="Welcome to our blog">` until you changed it - the line Google is most likely to print under your title in search results. New installs now use the description you typed during setup.
- One theme's colours contradicted its own design. The Tech theme's colour settings shipped with a light background, dark text and an indigo accent, while the theme itself is dark with a green accent. Since the settings win, the wrong accent was what you actually saw.
- The news theme's info bar overflowed on phones. Its narrow-screen rule was written for a grid layout that was never there, so it never applied.

---

## [2.140.0] - 2026-09-15  ·  _Minor_
**The panel now tells you whether your site can appear in Google's AI answers**

### Added
- Three new rows on the SEO health screen answer a question the panel used to get wrong. Google's AI answers - AI Overviews and AI Mode - are fed by ordinary Googlebot and by whether your pages allow snippets. There is no separate AI crawler behind them. That eligibility now has its own line, read from your live pages and your live robots.txt rather than from the setting you saved.
- Gemini access is shown separately, because it is a different thing. The Google-Extended token governs the Gemini app and nothing else; blocking it does not remove you from Google Search or from AI answers. The two used to sit under one heading, which made it easy to switch off the wrong one.
- Rules written outside the CMS are now visible too. Your CDN or firewall can add its own robots.txt rules - Cloudflare's "block AI crawlers" option does exactly that. The same crawler then ends up with two entries, one allowing your site and one blocking it, and which one wins depends on the crawler. Instead of reporting your saved setting as if it were the live result, the panel names the crawlers this applies to.

---

## [2.139.1] - 2026-09-15  ·  _Patch_
**The renewal price now appears everywhere you look, and the panel tells you where you stand**

### Changed
- The first year is now priced separately from renewals. Personal $39, Standard $99 and Professional $249 are first-year prices; renewals are $49, $129 and $299. The point of publishing both is that you can see the second year before you pay for the first - the figure sits on the pricing card, in the FAQ, on your licence in your account and in the order summary at checkout. Renewal is still never automatic.

### Fixed
- Your panel now says where your licence stands. A licence coming up for renewal, or one that has lapsed, gets a strip at the top of the dashboard and on the licence card - with what is still working, what is switched off and a renew button. Before this, the dashboard only tracked the support period: it said "your support ends" while staying silent about the licence, and a lapsed licence produced no message at all.
- The panel no longer offers a plan that is not for sale. The customer panel still listed the Unlimited tier and an "upgrade to Unlimited" button, while the pricing page had already moved that tier to a conversation. Those buttons led to a checkout that no longer exists.
- An expired licence no longer sent you to the activation screen. Opening the licence page on an installation whose term had ended showed the first-run "enter your key" screen instead of your licence details.

---

## [2.139.0] - 2026-09-14  ·  _Minor_
**The licence is now annual - and if you stop renewing, your site keeps running**

### Added
- Renewal reminders and a renew button where you would look for one. Thirty days before the licence ends, seven days before, and on the day it lapses, one e-mail goes out - and each one says plainly that the site keeps running. The same notice appears on the licence card in your account, with a renew link. Lifetime licences never receive any of it.
- Renewing extends the licence you already have. A renewal adds a year to your existing key and to your support period; it does not issue a second key that you would have to activate on your site all over again. If your licence is one of the lifetime ones, a renewal only extends support and leaves the licence untouched.

### Changed
- Paid plans are now sold for a year instead of once. Personal $39, Standard $99 and Professional $249 are first-year prices, and support is included in them - the separate 12-month support add-on is gone. Renewals are $49, $129 and $299, and that number is printed on the pricing card, in the FAQ and in your account: we are not interested in the domain-registrar habit of showing a cheap first year and springing the real figure on you later. Renewal is never automatic; your card is not charged without you. The site limits are unchanged: one, three and ten sites. Unlimited is no longer on the shelf; more than ten sites is now a conversation, not a checkout button.
- What happens when a licence lapses is the part worth reading. Your site does not shut down, and your admin panel does not lock. jekcms falls back to the free edition: you keep writing, publishing and receiving updates - security patches included, because an unpatched install helps nobody. The theme you are already running keeps rendering exactly as it did. What switches off is the premium side: plugins, the Content Wizard, the AI features, switching to another premium theme, and adding new sites to the licence. Renew and all of it comes back where you left it.
- Everyone who already bought a lifetime licence keeps it. Licences sold before this release do not get an expiry date, are not re-priced, and are not asked to renew. That is a right that was paid for; the new model applies to new licences only.
- Updates are never paywalled on the free edition. This is the deliberate part of the design rather than an oversight: a CMS that stops patching the installs that stopped paying is a CMS that leaves vulnerable sites on the internet with our name on them.

---

## [2.138.0] - 2026-09-14  ·  _Minor_
**Your site starts out looking like the demo, not like an empty folder**

### Added
- Every theme now ships its own demo content. Until now a fresh installation seeded nine general "how to use jekcms" posts, whatever theme you picked - so somebody installing the Recipes theme opened their new site and found an article about how tags work. Each of the fourteen themes now carries its own set: three categories and nine real posts written for that subject, with tags, a menu and cover images. Pick Recipes and you get recipes with ingredients and steps; pick Travel and you get packing and border-crossing guides. The installer asks whether you want it, and one click under Posts removes all of it whenever you are ready to publish your own work.
- Covers are generated in your theme's colours. The demo images are not stock photos and they are not shipped inside the package - they are drawn during installation from the palette the theme declares, so the front page looks composed rather than assembled from placeholders, and the download does not get any bigger.
- Changing your theme can now bring its content with it. If the demo content on your site belongs to a theme you no longer use, the Themes screen offers to replace it with the new theme's own. Your own posts are never touched - only the demo set is swapped.

### Fixed
- Turkish words came out half-capitalised. Themes used PHP's plain uppercase function, which only knows the English alphabet: Günlük became GüNLüK, Fırın became FıRıN. Category chips and section labels read as broken text rather than design. Turkish also needs i to become İ, which the multibyte function gets wrong on its own. Uppercasing is now language-aware everywhere, and the single-letter avatar badges - which were cutting the first byte of a name, so Şule became a broken character - take the first letter properly.
- Some theme menus and buttons led to pages that were never there. A few themes linked to addresses that are not routes in jekcms at all - the Travel menu offered Destinations and Travel Tips, its homepage map linked five continents, the Pets footer and search offered six pet categories in English, its sidebar had an adoption button, the Newspaper photo section linked a tag, and the Recipes newsletter checkbox pointed at a terms page under the wrong path. On a site that does not happen to use those exact names - which is every fresh install - all of them answered 404. Each one now points at something real, or is not shown at all.
- Every card on a brand-new site read “0 views”. The view counter was printed whenever the field existed, and on a fresh install it exists and it is zero - so the first thing anyone saw was a grid of zeros, which says nothing and makes the site look abandoned. The counter now appears once a post actually has views. Nothing is invented and no number is rounded up; a post with no views simply does not carry the label.
- Sections left a hole when a category only had a few posts. On the Newspaper theme the category blocks and the latest-news row were built as a fixed four-column grid. A category with three posts filled one column and left three empty, which is exactly what a new site looks like - every category starts with three. The rows now take as many columns as they have cards, and a lone card becomes a full-width horizontal one.
- Tag links on the Pets theme ignored the theme's own colours. They were drawn in a purple-to-indigo gradient that cycled through five more unrelated colours, which had nothing to do with the theme. They are quiet now and pick up your accent colour on hover. The author initial badge on the Starter theme had the same problem: it mixed your theme colour with a fixed purple, so it drifted violet whichever theme you chose.
- The welcome post showed up as the lead story on your new site. Installing a theme demo set also seeded the post that greets the site owner - “your site is ready, edit or delete this to begin” - and on most themes it took the top card. So the first thing a visitor read was a note addressed to you, sitting above nine real articles, next to a leftover “General” category the theme never asked for. The welcome post now appears only when there is nothing else: a theme with no demo set, or demo content switched off.
- Categories with no posts were listed in menus and footers. The navigation lists were built from every category on the site, so an empty one - the default bucket, or one you made and have not written in yet - was offered as a link and led to an empty archive. Some themes had tried to hide it by matching names (“uncategorized”, “general”), which misses a category you renamed and misses your own empty ones entirely. Every theme now lists the categories that actually have posts.
- Skipping the theme step left you with the blank scaffold. If you did not pick a theme in the installer, the site was set up with starter - the empty base theme meant for building on, which is deliberately left out of the demo gallery. So the people least sure of what they wanted got the barest possible result. The installer now falls back to a real showcase theme; starter stays on the list for anyone who wants it.
- Authors imported from WordPress had a broken avatar. The importer asked Gravatar to return an error when an address had no picture, and then stored that address anyway - so every imported author without a Gravatar account showed a broken image on every page. They now get the standard placeholder.
- Choosing which categories to feature emptied their images. On themes with a category circle row, the images disappeared as soon as you picked the categories by hand instead of leaving the automatic selection. The row worked until you customised it - which is when most people look at it.
- The nine demo covers were nearly identical to each other. They now vary in brightness and warmth while staying in the theme's colour family.
- The Turkish installer showed a raw escape sequence instead of an apostrophe on the WordPress import card.

---

## [2.137.0] - 2026-09-13  ·  _Minor_
**Your site now tells you the moment it falls out of search**

### Added
- A watch that notices when your SEO signals break - at the moment they break. A site can drop out of Google quietly. A theme change, a plugin you switched on, a customiser save: any of them can flip a page to `noindex` or close the whole site in `robots.txt`, and nothing tells you. jekcms now takes a fingerprint of your home page, your newest post and your busiest category - the title, the canonical address, both robots signals, the structured data, the language links and the sitemap size - and compares it against the last one. It runs right after a theme switch, a plugin change, a core update and a customiser save, and once a day besides. When something changes, the panel says what changed, on which page, and what it means in plain words: this page has dropped out of search, not robots_meta differs. No external tool can do this, because no external tool is inside your installation watching the change happen.
- One switch decides whether search engines may index your site. Three separate signals tell a crawler whether it is welcome: an HTTP header, the `robots.txt` file and a tag in the page itself. Google obeys the most restrictive of the three, and two of them are invisible when you look at the page. They used to be set independently, which meant they could disagree - and a site could be closed to Google while its page source said it was open. They now all come from a single setting, so disagreement is no longer possible.

### Improved
- Panel screens get to the point. Some screens opened with several paragraphs explaining themselves before showing a single row of your own data. On the worst of them you scrolled past about twelve hundred characters of explanation to reach the first result. The explanations have not been deleted - they moved. Each screen now opens with one sentence, and the full account sits behind the ? next to the heading, or a fold you can open. On the Trending Content screen the distance from the title to your first result dropped by more than a third.
- The Audience screen only warns you when there is something to do. It used to carry a permanent notice explaining how the audience is gathered, whether or not anything needed attention. That explanation is now in the help bubble, and the notice appears only when the list has never been built or has gone stale - the case where you actually have to press something.
- A documentation page for the News Publishers screen. Getting into Google News, Apple News or Microsoft Start is twenty-two separate applications, each with its own review queue. The new page explains the readiness checklist, what the three tiers mean, and which publisher details reviewers look for - including the corrections policy most publishers forget.

### Fixed
- Choosing Recipe or Local Business as a post's structured data broke the page. The post returned a server error instead of rendering - the setting was selectable in the panel, and selecting it took the page down. Both types now render, and every type the panel offers is checked against the live page before each release.
- The How do I use this button was missing from four screens, and on another it led to a page that does not exist. It is now present on the Licence, SEO Status and News Publishers screens, and the link that went nowhere has been removed. On the Advanced SEO panel it had never appeared at all, because the tool is shown inside a frame there.
- The update badge in the sidebar was drawn in a colour that does not belong to jekcms.

---

## [2.136.4] - 2026-09-13  ·  _Patch_
**The Turkish documentation now reads as Turkish, not as a translation**

### Improved
- The Turkish pages were rewritten as Turkish. They had been produced by translating the English pages sentence by sentence, and it showed: English puts the verb near the front of a sentence and Turkish puts it at the end, so a sentence that reads well in English arrives in Turkish with its verb fortieth in line and a dash-parenthesis wedged in before it. Every page was measured, the worst sentences were rewritten, and a few outright errors of idiom and agreement were corrected along the way. A check now runs before each release so the problem cannot creep back.

### Fixed
- The n8n setup page still advised creating a separate editor account and issuing the API key from it. The API Keys screen is admin-only and always issues the key to the administrator who is signed in, so that was not possible from the panel. Both language versions now say what the screen actually does.

---

## [2.136.3] - 2026-09-13  ·  _Patch_
**The REST API is part of the free edition, and the licence screen now says so**

### Fixed
- The licence screen said your API access was switched off when it was not. On a free installation the REST API has always worked - nothing in the code ever refused a call because of the licence - but the *API Access* row on Admin → License showed it as unavailable. The row now reflects what actually happens, and the free edition officially includes the API, so the n8n and Zapier workflows shipped with jekcms run on a free site exactly as they do on a paid one.

---

## [2.136.2] - 2026-09-13  ·  _Patch_
**The documentation now shows you the screen you are reading about**

### Improved
- Every documentation page now carries a real screenshot, in your language. All 38 pages were reworked: the English pages show the English panel and the Turkish pages show the Turkish one, and every image comes from a working install rather than a mock-up. Twenty pages - the API reference, theme guides, integrations and automation - were rewritten from the code itself, which turned up a number of places where the documentation described behaviour the product does not have. Those claims are gone and what is written now matches what the software does.
- The offline copy in your installation package carries its images too. Until now the bundled documentation pointed at pictures that only existed on our website, so every screenshot in it was an empty box. The images now travel inside the package and the pages work with no internet connection at all.
- Four controls that led nowhere have been fixed. The Automation Centre button on the bulk-planning screen pointed at a retired page; it now opens the Content Queue. The Content Queue's settings link pointed at a tab that does not exist; it now tells you which settings are needed. The "do not track logged-in users" option in the Google Console plugin was saved but never applied, so administrators were counting their own visits; it now works. And the MCP examples on the API Keys screen printed a Turkish placeholder on English panels.

### Fixed
- The breadcrumb trail started with an English "Dashboard" even when the rest of the panel was in Turkish. It now uses the same wording as the menu.
- The licence activation screen switched itself to Turkish as it loaded, regardless of the panel language. It now opens in the language you set.
- The setup wizard showed one step number on the card and a different one on the progress bar for a fresh install. Both now come from the same place.

---

## [2.136.1] - 2026-09-13  ·  _Patch_
**The indexability check now names the plugin that is hiding your site**

### Improved
- When a plugin is what is hiding your site, the panel now names it. Development-guard plugins send a `noindex` header and a blocking `robots.txt` so a site stays out of search while it is being built, and they are meant to be removed at launch. Until now the indexability check could see the effect but not the cause, and told you to go search your server for it - while the answer was sitting in your own plugin list. The check now scans the installed plugins, names the one responsible, and tells you to disable it if the site is ready (and that nothing is wrong if it is not).

---

## [2.136.0] - 2026-09-13  ·  _Minor_
**Your SEO screens now check every way a site can be hidden from Google - including the two they could not see before**

### Improved
- The release gate now checks this from the outside too. The signal smoke test that runs against every managed site after a deploy reads the response headers, fetches `robots.txt` and fails if a site is closed to search engines by any of the three routes. Two new release gates lock the behaviour in: one keeps all three diagnostic surfaces reading headers, the other proves a cached copy returns exactly the headers the freshly built page did.

### Fixed
- The SEO screens could tell you a site was indexable while it was invisible to Google. Both the SEO Status and SERP Identity screens fetch your live homepage, but neither of them read the response headers - they only looked at the robots meta tag inside the HTML. A site can be closed to search engines in three separate ways, and two of them live outside the page body: an `X-Robots-Tag` HTTP header and a `robots.txt` that disallows everything. We found a real site serving all three signals at once - two saying "do not index", the third saying "index" - and the panel reported it as healthy. Both screens now read the headers, fetch `robots.txt`, and compare all three. When they disagree you get a new critical finding that shows the three values side by side and explains that Google applies the most restrictive one.
- The new finding also tells you where to look. jekcms only sends an `X-Robots-Tag` header in maintenance mode and on a few internal endpoints, so if you see one on a normal page while maintenance is off, it is not coming from the software itself - which is exactly why searching the files that ship with jekcms never finds it. The panel now says this plainly and tells you where such a header can actually come from: a file that is not part of the package (your environment config, a `.user.ini` or an `auto_prepend_file` directive), or a layer sitting in front of your site. It gives you the command to run on your own server instead of leaving you to hunt for a line of code that is not there.
- Cached pages lost the response headers your site had just produced. The full-page cache stored only the HTML body, so a page served from cache came back without the headers PHP had set while building it. The same URL could therefore answer with two opposite indexing signals depending on whether it was a cache hit - and the pages that get cached are, by definition, your most visited ones. Cached copies now carry those headers alongside the body and replay them on every hit. The stored format changed, so existing cached copies are ignored and rebuilt; nothing is served incorrectly during the transition. Only headers the application owns are kept - timing and cache-control headers are still produced fresh for every response.

---

## [2.135.1] - 2026-09-12  ·  _Patch_
**Scheduled jobs ran again on fresh installs: the command-line boot crashed before it reached your site**

### Fixed
- Cron never ran on a freshly installed site. The environment file defined its host-detection helpers inside a branch that only runs for web requests. PHP only pre-loads a function when it is declared at the top level of a file, so on the command line - where a cron job has no host name - those helpers were never defined and the boot stopped with a fatal error a hundred lines later. Everything that runs from the command line was affected: scheduled posts stayed unpublished, the newsletter queue never drained, backups were not taken and the integrity manifest could not be refreshed after an update. The site itself worked perfectly in a browser, which is why this could go unnoticed. The helpers are now declared before the branch; behaviour is otherwise identical, including the strict host checks that reject spoofed "local-looking" host names. A new release gate boots the software with no host name on every release, so this class of failure cannot come back silently.

---

## [2.135.0] - 2026-09-12  ·  _Minor_
**Stories can build themselves from your latest posts, and the audience screen now answers who you can actually e-mail**

### Added
- A story now has a type. When you create one you choose between building the slides yourself - image, video, text card, poll, as before - or letting the story fill itself from what you publish. Pick a window (last 3, 7, 15 or 30 days, or type your own), optionally a category and an order (newest, or most read), and the story plays those posts.
- The window rolls on its own. An automatic story keeps no stored slides: the window is recalculated every time the page is drawn. In a 30-day story a post that turns 31 days old drops off by itself and a newly published one enters at the front - no queue, no refresh job, no stale slide left behind. If nothing falls inside the window the bubble is simply not shown.
- More than one automatic story. Because the setting now lives on the story, you can run several side by side - "This week" over the last 7 days and "Sport, last month" over a category - each with its own window and cover. The editor shows the posts currently flowing through the story, in the order your visitors see them.
- The audience screen tells you what you can act on. Instead of a list of source counters, the top of the page now answers the questions that decide a campaign: how many people you may e-mail, how many have bought something, how much they have paid in total and how many joined in the last 30 days. A banner points out the people who bought but never subscribed - the single most valuable list on the page - and takes you straight to it.
- Tag hundreds of contacts at once. Segments filter by tag, but tags could only be typed one contact at a time, which made them unusable on a real list. A bar under the filters now applies a tag to every contact the current filter matches - or removes it - and running it twice does not duplicate anything.
- A segment can be limited to people who gave e-mail consent. Tick the new rule and the segment size equals the number of people a broadcast actually reaches, so the "500-contact segment, 12 e-mails sent" surprise is gone. Each segment row also has a Create campaign button that opens the newsletter composer with that segment already selected.

### Improved
- The audience keeps itself up to date. Until now the contact list only changed when someone pressed Refresh, so the numbers on screen - and the size of a segment you were about to broadcast to - could be weeks old. It is now rebuilt once a day in the background, the screen says when that last happened, and it warns you if the list has gone more than a day without a refresh.
- Every contact carries its consent and its value. The list shows whether a person is a subscriber, pending, unsubscribed or unreachable, together with how many orders they placed and how much they paid; you can sort by highest spend and filter down to buyers, subscribers, or people who are not subscribed. The same columns are in the CSV export, and refunded orders count as orders but never as revenue.
- The contact list is paged instead of quietly cut. It used to stop at the first 300 people with a note; it now pages through the whole audience with the sort order you chose, and what you see on screen is exactly what the export and the bulk tagging apply to.

---

## [2.134.0] - 2026-09-12  ·  _Minor_
**A post now shows its own category everywhere, and autosave no longer takes your unsaved fields with it**

### Added
- Pick the category that names the post. The category box in the editor now has a "main" marker next to each choice. What you mark is what the reader sees on the badge and in the breadcrumb, and what Google is told the article belongs to. Existing posts keep the category their article page has been showing, so nothing moves on its own.

### Fixed
- The article page showed the wrong category. On the news themes the badge and the breadcrumb named the site's first category instead of the post's own: a health story opened under Education. The cause was a single line in the theme header that reused the same variable name the article template keeps the post's categories in, wiping it halfway through the page. The header now keeps to its own name, and a new gate fails the build if any included template fragment reuses a shared name again.
- One post, one category, everywhere. A post can sit in several categories, but nothing recorded which one names it, so every surface picked its own: the badge took the alphabetically first, the card took the lowest id, the structured data took whatever the database returned first. Cards, badges, breadcrumbs, Open Graph and the data sent to Google now all read the same category, and the editor lets you mark which one that is.
- Autosave stopped erasing unsaved fields. Writing a new post, the first autosave opened a draft on the server and then reloaded the page to switch into the edit view - within twenty seconds, even mid-sentence. Autosave only carries the title and the body, so the SEO title and description, the excerpt, categories and tags were gone. The page no longer reloads: the draft is adopted in place, Save updates that same draft instead of creating a second post, and a line at the bottom of the screen says what happened.
- Author photos were broken on cards. The author box and the structured data added the uploads path to the avatar; the post cards printed the stored value as it is, so the same page showed a working photo next to the article and a broken one on every card. All surfaces now resolve the path the same way.
- Feed and API images pointed nowhere. The RSS enclosure, the JSON feed image and the featured image returned by the API were built without the uploads path, so news aggregators, Pinterest and any automation reading the API got a 404 while the post page showed the picture. They now use the same resolver as the sitemap.
- Two different descriptions in one page head. The meta description used what you wrote in the SEO panel, while the structured data quietly generated its own from the excerpt. Google was told one thing and shown another; both now use your text when there is one.
- Old articles flashed a red LIVE badge. The badge read the row\'s last-touched timestamp, which a bulk SEO or auto-linking pass also refreshes, so months-old posts looked like breaking news while the byline under them still showed the original date. The badge now reads the content date, the same one the update line uses.
- Reading time disagreed with itself. Where the value was missing, some screens printed a flat five minutes and others recalculated from the text, so one post could say 5 minutes in the archive and 11 in the latest strip; the structured data rounded where the page rounded up. One rule now answers everywhere.
- Author links that went nowhere. Some theme bylines linked to a column that does not exist or to a made-up "staff" author, landing the reader on a 404; others quietly pointed at the homepage. A byline now links to the real author page or stays plain text.
- Static pages claimed to be updated every day. The "Last updated" line on pages read the system touch date, so any maintenance pass made an About or Terms page look edited that morning. It now shows when the content actually changed.
- Category pages counted differently than they listed. The page count ignored child categories, future-dated posts and the language filter while the list did not, so a parent category lost its last pages and a category with scheduled posts opened empty ones. Both now use the same rule, and posts filed under a child category appear in the parent everywhere: the archive, the sitemap and the API.

---

## [2.133.1] - 2026-09-11  ·  _Patch_
**The AI meta texts come back reliably, and the bulk run takes one post per round**

### Fixed
- An empty answer instead of the meta text. The current generation of fast models spends part of its budget on internal reasoning, and the meta request was capped low enough that some posts came back with a fragment rather than the title and description. The budget is raised and a failed read is retried once, which cleared it on every post we measured live.
- The bulk run is paced for slow servers. A single provider call can take up to a minute when the first model is busy and the request walks to the next one. Each round now writes one post and hands control back to the browser, so the run cannot sit long enough in one request to hit a hosting time limit. Stopping and pressing the button again continues from what is left.

---

## [2.133.0] - 2026-09-11  ·  _Minor_
**SEO analysis is back at the top of the tool panel, and the meta texts can be written with AI one row at a time or for the whole site**

### Added
- Meta texts for the whole site, written in rounds. Gelişmiş SEO's content tab can now hand the meta title and description of every published post to the AI. The work runs in short rounds instead of one long request, so a site with hundreds of posts finishes without hitting the server's time limit, and a progress bar names each post as it is written. You choose between filling only the empty fields and rewriting everything, and you can stop mid-run - what is written stays written.
- One row, one button. Every row in the same table has an AI button that writes that post's meta title and description into the input boxes without saving, so you read the text and press Save yourself.
- The SEO title question is answered where it is asked. Under the SEO title field, and in the bulk panel, jekcms now explains what the field is for: the post title speaks to the reader on the page, the SEO title to the Google result line. Left empty, the post title is used - which is the right choice when it stays under 60 characters with the site-name suffix and opens with the search phrase. The AI follows the same rule and keeps a title that already works instead of inventing a different one.

### Fixed
- The SEO analysis panel is visible again. Once the tool column started scrolling inside its own box, the analysis panel sat two thousand pixels below its fold: scrolling the page no longer brought it into view, so it looked like it had been removed. Save and preview are now pinned to the top of the column, the analysis panel sits directly underneath, and the check list scrolls inside the panel instead of pushing categories, tags and the featured image out of reach.
- The AI button sits where it can be read. The button next to the meta title and description was floated to the end of the label line, where it collided with the character counter and slipped out of view in a narrow column. Each field now has a proper header row: the field name on the left, the counter and the button on the right, with the button saying what it does.
- An old installation no longer keeps AI silently switched off. Sites whose AI table was created by an earlier release were missing the consent column, and without it every AI feature reported itself as disabled with nothing on screen to explain why. The nightly maintenance run now adds the column, as it already does for the multi-key columns.

---

## [2.132.0] - 2026-09-11  ·  _Minor_
**The editor's side panel scrolls on its own, a flagged sentence is selected where it lives, and AI writes the meta texts and image alt text**

### Added
- AI for the meta title and description. A small AI button next to each field writes both from the post itself in one request: the title inside 60 characters including the suffix your theme appends, the description between 130 and 155, in the site language and your brand voice, with the focus keyphrase worked in. The text lands in the field and the SEO score updates at once; you still read it before publishing.
- Image alt text written by AI. The image fixes used to restate the file name or the post title. With an AI key connected they now describe what the image shows, using the file name, the post title, the focus keyphrase and the sentence around the image - one request per 20 images, so a bulk run stays inside the quota. Without a key, or for anything the model skips, the old file-name text is still produced.

### Changed
- The side panel follows you. Categories, the SEO panel, the brief and Publish used to sit at the top of a long post, so reaching them meant scrolling the whole page up and back. The column now sticks under the header and scrolls inside itself, keeping the tools where you left them. On narrow screens the layout is one column as before.
- A flagged sentence is selected, not just scrolled to. Clicking a long sentence or paragraph in the SEO analysis now selects that exact text in the editor with the caret already in it, so the fix can be typed straight away; the paragraph still glows for a moment as a second cue. When the text cannot be matched exactly, the old scroll-and-glow behaviour remains.

---

## [2.131.0] - 2026-09-11  ·  _Minor_
**Content Refresh moves into the Advanced SEO panel, under Content**

### Changed
- Content Refresh sits with the other content SEO tools. The refresh queue is about posts going stale or losing rank, so it now opens inside the Advanced SEO panel's Content group, next to Content SEO, Heading Fixer and the Year Updater, with the number of waiting posts shown on the menu entry. Administrators no longer have a second entry for it in the sidebar; opening the old address lands on the panel. Editors, who do not have the Advanced SEO panel, keep their sidebar entry and reach the queue exactly as before.
- A public demo can now try niche research and the competitor analysis without draining the operator's AI credit: Trend Content runs in stages, so it counts against its own hourly allowance (24 calls) instead of the single-shot AI budget, and the writer's brief endpoint joins that budget. Demo mode is off on normal installs, where nothing is limited.

---

## [2.130.0] - 2026-09-11  ·  _Minor_
**Competitor analysis in your language and honest about what it counts; Prepare shows each step live; the draft opens at once**

### Changed
- Prepare shows what it is doing. A live step list (collecting variants → the AI writes the subheadings → searching competitors → measuring pages → preparing the report) with an elapsed-time counter replaces the static wait note. Results arrive as cards: stat tiles, a target-length callout, the get-ahead checklist, competitor headings as add-in chips and a measured-pages table that also lists skipped pages and why. The model that wrote the subheadings is shown. The create button sits on its own row under the options.

### Fixed
- English headings in a Turkish report. Search results in another language were being measured and their headings fed the recommendations and the brief. Pages are now checked for language and skipped (shown as such), the search asks for pages in the site's language, and the brief is instructed to stay in it.
- Image counts and headings from site chrome. A page's related-post grid, sidebar and promo blocks inflated the image count ("68 images") and pushed "You may also like" and "Categories" into competitor headings. Measurement now uses the article's real content container and drops boilerplate headings.
- Creating a draft waited on the model. The AI brief ran before the redirect (10-20 s on slower hosts). The draft now opens immediately with the outline; the brief is generated in the editor's Brief tab in the background with a visible progress state.

---

## [2.129.1] - 2026-09-11  ·  _Patch_
**The editor dial shows the server's SEO score - one number everywhere; the feature pages describe the new research, brief and AI provider tools**

### Changed
- One score, by construction. The editor still runs its instant checks for the list and the click-to-scroll examples, but the number on the dial now comes from the server engine (the same function the posts list, the SEO Optimizer and batch recalculation use), refreshed as you type and stored on save. The two screens cannot drift apart any more.
- jekcms.com feature cards now cover Trend Content (niche research), Competitor Analysis & Writer's Brief and the five AI providers with current models; the editor, SEO settings and calendar cards describe the 30+ checks, the SEO pack additions and role scoping.

---

## [2.129.0] - 2026-09-11  ·  _Minor_
**Competitors are found and measured automatically, with a plain report on how to get ahead; the posts list and the editor now agree on the SEO score**

### Added
- Automatic competitor analysis. "Prepare" no longer waits for you to paste URLs: with a Gemini key the model searches Google for the phrase, the ranking pages are fetched and measured (words, subheadings, images, FAQ, tables, video, last update) and a report says what it takes to get ahead: the target length against their average and longest, headings they cover that your plan lacks, how many images to add, whether an FAQ block or a table sets you apart, stale years in their titles, and the snippet answer to place. The brief reads the same report, so the intro and the sections tell the writer how to beat them.
- Prepare shows its progress. The step runs in two requests: subheadings arrive within seconds with a "1/2" line, the competitor search and measurements follow with "2/2" and their expected duration, and the button is disabled until both are done.

### Fixed
- Posts list said 70, the editor said 77. Batch recalculation and the SEO Optimizer handed the engine partial rows (no slug, status, dates or schema fields), so the gaps were graded as missing. The engine now completes the row from the database whenever it has the post id; a gate compares the partial and the full row.

---

## [2.128.0] - 2026-09-11  ·  _Minor_
**Natural subheadings, a real writer's brief in the editor, and one SEO scoring engine for the whole product**

### Added
- Subheadings written for readers. Google's completions ("how to update browser pc", "… phone", "… ps3") are keyword variants, not headings. With an AI key, "Prepare" now turns them into a natural outline: 5-8 H2s that keep the long-tail search inside without repeating one pattern, fold device variants into one section and follow the reader's path; the raw variants stay collapsed underneath for reference.
- Writer's brief, section by section. The brief now says for every subheading what to write, what to mention and which screenshot or visual to add, plus FAQ questions, phrases to work in, the closing and the one thing to avoid. It lives in the editor's SEO panel as a "Brief" tab next to Analysis/SERP/Social (opened by default on research drafts) with a tick per section; any post can generate or refresh its brief from there.
- New SEO checks in both the editor and the server: readability on the site language's scale (Ateşman for Turkish, Flesch for English), keyphrase length and its spread across the text, consecutive sentences opening with the same word, duplicate headings, published content not updated for a year, and the competitor target length from the research brief.

### Fixed
- Two SEO scores for one post. The posts list, the SEO Optimizer page, batch recalculation and API saves used an older 100-point list (OG title and description cost 20 points even though the theme fills them, an undefined canonical earned 5) while the editor dial ran 26 checks with category budgets. One engine now scores everywhere; a real-browser gate keeps the editor dial within 5 points of the server.

---

## [2.127.1] - 2026-09-11  ·  _Patch_
**Settings → API tab renders again; the Gemini chain never ends in a 503**

### Fixed
- Settings → API stopped halfway. The per-provider model selects added in 2.127.0 ran before the AI client was loaded, so the tab ended in the generic error page on every site. The client now loads at the top of the tab, and a new gate test renders the tab end to end, checks the registry defaults and saves a model choice.
- Gemini under load. Measured tonight: 3.8, 3.6 and the "latest flash" alias all answered 503 "high demand" on a free key while 2.5 Flash answered in a second. The fallback chain now ends in 2.5 Flash as a last resort, so a request gets the newest model whenever Google serves it and never fails on capacity.

---

## [2.127.0] - 2026-09-11  ·  _Minor_
**Trend Content 4: the AI researches your niche and hands you long-tail topics with titles; every AI provider moves to its current generation**

### Added
- Research the niche. One button collects raw candidates (what Google completes for your niche words and categories, Wikipedia's most-read, the daily trends, Search Console), drops excluded and single-word terms and topics you already cover, then sends the rest to the connected AI with your site summary. The model keeps only what your reader would search, writes each as a long-tail search phrase plus a concrete post title, names the intent (how-to, definition, comparison, list…) and the angle, and adds a few topics of its own. Only these curated rows reach the board; the draft opens with the AI title and the phrase as focus keyword. 2-4 AI requests per run, staged so slow hosts never time out; runs by itself weekly when a key exists.
- AI model registry. One file names the model every provider uses; Settings → API lists them from there and lets you pick a model for OpenAI, Claude, Groq and Cohere too. Defaults are the current generation's best price/performance: Gemini 3.8 Flash, GPT-5.6 Terra, Claude Sonnet 5, GPT-OSS 120B on Groq, Command A. Under load the Gemini request falls down a chain (3.8 → 3.6 → latest alias) with the same key instead of failing. A gate keeps frozen legacy model names out of the core and forces re-verification every 120 days.

### Changed
- Raw search completions and Wikipedia titles are no longer stored as board rows (the previous board listed one-word and generic items such as "Google" or "Linux"); they are research input only. Without an AI key the page says so plainly and disables the research button.
- The trend scan keeps the daily Google Trends list and Search Console; rows that fit the niche appear in a secondary "Trending and in your niche" list under the researched topics.

---

## [2.126.2] - 2026-09-11  ·  _Patch_
**New niche suggestions are judged by the AI during the scan; misfits never reach the board**

### Changed
- Automatic AI verdict on niche suggestions. A Google completion can contain a niche word and still be off topic (the seed "SEO" brought a Korean actor). With an AI key, every scan now sends the new suggestion and Wikipedia rows (up to 25) to the model in a single request; rows it rejects are hidden, rows it confirms carry the "AI confirmed" pill. Google Trends and Search Console rows stay on the word model and cost nothing.
- The AI client is loaded for the hourly cron scan too, so niche derivation and verdicts no longer happen only when someone presses "Scan now".

---

## [2.126.1] - 2026-09-11  ·  _Patch_
**AI niche derivation reads the model's answer in full; Wikipedia signals must name a niche word**

### Fixed
- AI answers shaped as a JSON list were collapsing to their first object. The niche derivation reported "bad_json" on a live site and the AI verify button only ever judged one row. Both prompts now ask for a wrapper object and the reader accepts lists, wrapper objects and lists embedded in prose.
- Fresh installs asked Google about their sample categories. "Getting Started", "Writing", "Site Tips" and the catch-all "General" are now neither scan seeds nor niche phrases; a fresh site's board stays empty until it has real categories, keywords or an AI key.
- Wikipedia signal too loose. A TV series ("Daha 17") reached the board because the digits and the word "series" each occur somewhere in the site's titles. An encyclopedia title now has to name a niche word, a category or an existing post to count.

---

## [2.126.0] - 2026-09-11  ·  _Minor_
**Trend Content 3: your niche gets its own sources, and the AI derives the niche from your site**

### Added
- Niche search sources. The daily Google Trends list is mostly sports and politics, so a tech or health site saw an empty board no matter what it wrote into the niche settings. Every scan now asks Google what is being searched right now for up to 12 of your niche words and categories (rotating through all of them) and adds Wikipedia's most-read articles of the day that fit your niche. Both are keyless and free; rows carry a "Searched in your niche" or "Wikipedia" pill.
- AI-derived niche. With an AI key, the model reads your categories, description and latest titles once a day and names the 12 topics your readers type into Google; those become scan seeds and niche phrases. One request a day, cached; the niche settings box shows the list and when it was refreshed.
- Topics scanned line on the board: the exact seeds the radar asks about, so an empty board is never a mystery.

### Changed
- Installer catch-all categories (General, Uncategorized and the like) are never used as seeds; a completion of a niche word that still does not fit the niche ("life" → "Lifetown taxi") is dropped instead of stored.
- The scan summary now says how many signals came from Search Console, niche suggestions and Wikipedia.

---

## [2.125.1] - 2026-09-11  ·  _Patch_
**The retired Trend Radar address redirects to Trend Content on updated installs**

### Fixed
- Old page could linger after the update. The updater never deletes files, so an updated site would have kept serving the retired Trend Radar screen at its old address. The package now ships a small redirect in its place; bookmarks and old links land on Content Studio → Trend Content.

---

## [2.125.0] - 2026-09-11  ·  _Minor_
**Trend Content 2: one board, one row per topic, covered topics folded away, a real writer's brief**

### Added
- A writer's brief. Every draft carries a brief read from the search intent (definition, how-to, comparison, price, application, informational): who the reader is, what the intro must do, target length. With a connected AI key, a small call adds the intent, the intro's two sentences, 3-5 points to cover, the angle and one thing to avoid; the option is on by default and says it uses quota.

### Changed
- The Trend Radar page is gone. Content Studio → Trend Content is the single place for rising searches; the scan, region and the hourly cron are unchanged and the dashboard card keeps its numbers.
- Subheadings and titles are in Title Case (Every Word Capitalised, acronyms kept), with correct Turkish İ/ı.

### Fixed
- Duplicates and covered topics. Near-identical queries ("nginx nedir", "ngnix nedir", "nginx nedir ne için kullanılır") fold into one row; topics your site already answers are no longer on the writing board but in a collapsed "Already written" list with a refresh action. A one-letter typo in your own Search Console queries still finds the post; long Turkish stems are folded so "dns değiştirme" finds "DNS Nasıl Değiştirilir".
- No boilerplate in the draft. The post body is the outline only (one H2 per subheading); the instructions that used to be pasted as the intro now live in the editor's Trend brief box.

---

## [2.124.1] - 2026-09-11  ·  _Patch_
**Trend Radar re-scores open signals on every scan**

### Fixed
- Stale verdicts stayed on the board. A signal that did not trend again kept the relevance it was given by an older model, so a term rejected by the new niche rules could still show as "fits the niche". Every scan now re-scores all open signals with the current model, which also picks up new posts and changed niche keywords.

---

## [2.124.0] - 2026-09-11  ·  _Minor_
**Trend Content: rising searches filtered by your niche, real long-tail subheadings, a competitor read-out and a one-click draft**

### Added
- Trend Content (Content Studio → Trend Content). The rising searches of the day and week, in your site's language and region, reduced to the ones that belong to your niche. Each entry shows the traffic band, the news behind it and whether you already cover it (then it offers a refresh instead of a duplicate). Prepare pulls the long-tail questions people actually type into Google as subheadings, sentence-cased, with a checkbox each; you can add your own. Create trend content opens a draft with the title, one H2 per chosen subheading, the focus keyword and a brief in the editor's right column (sources, competitor numbers, headings competitors cover that you do not). No API key or quota is needed for any of this.
- Competitor read-out. The trend's own news sources, plus any URL you paste, are fetched and measured: word count, headings, images, FAQ blocks. The card states the average and the longest, suggests a target length and lists the subheadings competitors cover so you can add them with one click.
- Optional AI. With a connected key you can have the body written from the outline and the sources (the page says so and that it uses your quota), and you can run an AI niche check on the list. Without a key the module works in full; only these two extras are absent.
- Niche settings on the same page (admin): extra niche words and excluded words; saving re-scores the open signals.
- Content Studio overview shows the top three trends in your niche with a link to the module.

### Fixed
- The niche match was too loose. A trend touching a single word of a category ("sosyal konut" against "Sosyal Medya") counted as in the niche. The model now requires coverage: every content word of the term, or at least two of three, must belong to the site's vocabulary (categories, description, owner keywords, titles, tags used twice), or the term must match a post title strongly. A partial touch never pins a category. Lone generic words ("oyun", "denetim") no longer match a post that merely contains them; a one-word Search Console query still does, because the site already ranks for it. Turkish suffixes are folded so "konutları" and "konut" meet, and dotted/dotless İ/ı are handled correctly in sentence case.

---

## [2.123.2] - 2026-09-11  ·  _Patch_
**Audit round 2: an author's bell and post list match their dashboard, New post for every role, queue AI disclosure setting, honest bulk save**

### Added
- Queue AI disclosure default. Settings → General → Reading gets the field that the content queue already read but nobody could set: the default AI disclosure for posts published from the queue (not specified, no AI, AI assisted, AI wrote and a person edited, AI generated).
- New post and Posts quick buttons on the dashboard for every role, not only editors and authors.

### Fixed
- Author view is consistent. The notification bell no longer shows an author the site-wide scheduled count, the Posts list opens on the author's own posts by default, and site-wide chart series are no longer written into an author's page source.
- Bulk meta save reports failures. "Save changed rows" now saves rows one after another, marks a rejected row with ✗ and says how many succeeded; before, the counter cleared as if every row had saved.
- Image file report says when it could not read. A failed media query used to render the green "nothing to do" message; each query now fails on its own and the card says the report could not be read. Camera-dump names such as 20260910_1200 count as generic.
- Turkish words inside the dashboard's social card and activity tooltip (Pending, Failed, Comments) are translated on English panels.

---

## [2.123.1] - 2026-09-11  ·  _Patch_
**Audit round: comment replies actually send, one setting lives in one place, SEO plugin fixes, real English strings**

### Improved
- Settings say where each text goes. Tagline, site description and footer text each list the places they appear; the default meta description states its fallback order. Posts per page and excerpt length explain that the Archive Studio and card settings take their defaults from here and override them when set.
- Archive Studio and cards follow Settings → Reading by default. Posts per page in the Archive Studio starts from the Settings value; the card excerpt length follows the Settings value once it is 60 characters or more.
- IndexNow key is owned by the core. The Traffic plugin shows and uses the key from Settings → SEO and re-syncs its key file if the core rotated it.

### Fixed
- Replying to a comment did nothing. The reply box sat inside the comment list's bulk-action form, and browsers drop a form nested in a form, so the Reply button submitted the wrong form and the reply never left the page. The box is now its own block: the reply is sent in the background, a confirmation appears, and the list reopens on the new reply. A plain form post to the reply endpoint also returns to the list instead of showing raw JSON.
- Google tracking ids were kept in two places. The Google plugin's settings form showed its own stale copy of the GA4, Tag Manager and AdSense ids and, on save, cleared the ids entered under Settings → Analytics when its checkbox was off. The form now mirrors the ids from Settings, so there is one source.
- Maintenance mode could not be switched off. A coming-soon or maintenance page chosen in the customizer stayed active after the Settings → Advanced switch was turned off. Switching it off now also resets the customizer mode, and the switch shows which page is currently active.
- Trend Radar and ZeroTrack shared one on/off row. Both stored their switch under the bare key `enabled` (setting keys are unique site-wide), so turning one off turned the other off. Trend Radar now uses its own keys.
- Favicon PNGs ignored the chosen style and colour. The generator's style and colour were never posted, so the 48px and 180px files were always the blue gradient. They now follow your choice.
- Footer logo from the footer designer never rendered on the Lifestyle theme (the resolver looked for a different key).
- SEO plugin. The English interface of the SEO optimizer, content optimizer and scheduler showed generated placeholder labels ("Seo Fix All"); 184 strings are now real English. A per-post robots value set in the editor now beats the URL-shape rules. Custom robots.txt rules without a User-agent line get `User-agent: *` so crawlers apply them; a pasted Sitemap line is no longer printed twice; the help lists every accepted directive. Sitemap exclusions accept `/path/*` for whole subtrees. The SERP identity check no longer compares the site name against the value the admin header overwrote. The site tab's button opens the SEO tab. The CSV export link carries the session token; the CSV import checks the upload. IndexNow pings accept only this site's URLs. Clearing a meta description also clears the Open Graph text that was copied from it. The content fixer previews only what it will apply to; the slug rebuilder keeps its filters when applying. The Personal theme printed verification tags twice. A dead "image migration" link on Featured Images now opens Import.
- Weekly 404 report. The table is created when needed, a failed e-mail no longer costs a week, and the text now says what the threshold is: addresses seen again in the last seven days with three or more misses in total.
- Tag slug rename. A stale redirect from the old slug is corrected instead of skipped, and an unrelated rule that happened to start at the new address is no longer deleted.
- Trend Radar. The first visit no longer waits on a network scan (up to 18 seconds on a host that cannot reach Google); Search Console signals are shown under every region; the "Open queue" button works for editors because the content queue is now an editor screen.
- Demo mode. Content-queue actions sent as JSON were invisible to the demo guard; the exempt operator no longer sees the demo banner; the password form gets the account message.
- Stories. The cover-only story's virtual slide used a negative id that skipped the ownership check; it now uses a verifiable id.
- Screen options. Saving from an editor or author panel no longer wipes the dashboard choices an admin made for sections that role cannot see, and a failed save is reported instead of showing "Saved".

---

## [2.123.0] - 2026-09-10  ·  _Minor_
**Roles: editors and authors get a content-only admin; site operations stay with the owner**

### Added
- A dashboard per role. An author's dashboard shows their own numbers: published posts with drafts, scheduled and in-review counts, views on their posts, files they uploaded, and lists of their own drafts, scheduled and recent posts. An editor sees the content picture of the whole site (posts, pending comments, media, content health, calendar, publishing activity, category split, winning content, recent comments) but none of the operations widgets: traffic, system status, site health, SEO and storage charts, the setup checklist, update and license banners.
- A sidebar that only lists what the role can open. Authors get Posts and Media. Editors add Categories, Tags, Pages, Comments, Content Studio, Content Refresh and Trend Radar. Settings, Themes, Plugins, Ads, Users, Updates, License, Import and Backups are the owner's. The quick-access buttons, the customize-this-screen panel and the notification bell follow the same rule, so nobody meets a dead link or a 403 by clicking around.

### Improved
- Server-side guards match the menu. Categories and Tags require the manage-categories capability (editor and up), Reports requires analytics access (owner), Content Studio and the content wizard require editor, and the bulk AI, queue, import, duplicate-finder, logo, image-repair, upload-scan and SEO batch endpoints refuse lower roles with a clean 403. An author can now change only the media files they uploaded. Hiding a menu entry was never the enforcement; the page is.
- Customize-this-screen hides the whole card. Switching a dashboard card off used to hide only its header; the card body stayed. The switch now covers the card.

---

## [2.122.0] - 2026-09-10  ·  _Minor_
**SEO pack: custom robots rules, sitemap exclusions, tag slug redirects, a weekly 404 digest, an image file report and one-click bulk meta save**

### Added
- Custom robots.txt rules. Settings > SEO now has a text box whose lines are appended to the generated robots.txt. Only real directives are kept (User-agent, Allow, Disallow, Crawl-delay, Sitemap, Host, Clean-param and comments); anything else is dropped, so a typo cannot break the file.
- Sitemap exclusions. A second box takes one path per line (/landing-page, /category/internal, /tag/test). Those entries are left out of the sitemap while the pages themselves keep working.
- Tag slug changes redirect. Renaming a tag's slug now records a 301 from the old tag address to the new one, the same way posts and categories already did. Chains are retargeted so a tag renamed twice still lands on the current address.
- Weekly 404 digest. Turn it on in Settings > SEO and once a week the admin e-mail receives the addresses that returned 404 at least three times in the last seven days, with hit counts and a link to the redirect screen.
- Image file report. The SEO optimizer's Images tab lists image files over 300 KB and files whose names carry no meaning (IMG_1234, screenshot, untitled, camera dumps), so you can rename or compress them before they hurt page speed and image search.
- Save all edited rows. The Posts tab of the SEO optimizer tracks which meta title and description fields you changed and saves all of them with one button instead of one row at a time.

---

## [2.121.3] - 2026-09-10  ·  _Minor_
**Screen options: choose what your dashboard and sidebar show; demo mode exempts the operator account**

### Added
- Customize this screen. A new button in the top bar of the dashboard (next to the search box) opens a panel where you switch each dashboard section on or off: the onboarding checklist, alert badges, every summary card, the traffic, calendar, trend and activity cards, the charts, and the side-column lists. The same panel lists the sidebar entries, so a user who never touches, say, the media library or the newsletter can hide those entries too. Everything starts visible after installation; the choice is remembered per user and can be reset with one click. Dashboard, Settings, Updates and License can never be hidden, so nobody locks themselves out.

### Improved
- Demo mode: the operator stays in charge. JEK_DEMO_EXEMPT names the account ids or e-mails that the demo guard leaves alone, so the site owner can still manage users, settings and updates on a public demo while visitors cannot. "Check for updates" is allowed for everyone in demo mode; it only reads.

---

## [2.121.2] - 2026-09-10  ·  _Patch_
**Stories: a cover-only story now shows; dashboard cards softened and a fifth card added; plugin x theme matrix gate**

### Improved
- Dashboard summary cards. Five compact cards instead of four large ones, in soft tints that follow the light and dark panel theme rather than saturated solid colours. The new fifth card, Content Health, shows how many posts are waiting in the refresh queue, how many trend signals fit your niche and how many posts carry a broken outbound link.
- Plugin x theme matrix in the release gate. With every packaged plugin active, all fourteen themes must serve the home page, a post, a page and a category without a PHP error, show the story strip for a cover-only story and carry the analytics tracker. Theme-dependent extras such as the share bar are reported, not enforced.

### Fixed
- A story saved with a cover image but no slides never appeared on the site. The feed skipped it silently, so "Home" could be selected and nothing showed. A cover-only story now plays its cover as a single slide, on every theme, and the story list marks it as "cover as single slide" so you know why it looks that way.

---

## [2.121.1] - 2026-09-10  ·  _Patch_
**Demo mode: a public demo panel refuses deletions, account, settings and install actions**

### Added
- Demo mode for showcase installations. With the JEK_DEMO_MODE constant set in the configuration, the admin panel stays fully browsable and editable, but the server refuses, for every panel user, anything a stranger could use to spoil the demo for the next visitor: deleting or trashing posts, pages, media, comments, categories, tags and menus; creating or changing users, passwords and profiles; saving settings; license, plugin, theme (except session previews), update, backup and import/export actions; bulk content tools such as encoding repair and auto-linking; and outbound tools such as link-health scans. Single-shot AI helpers keep working with a small hourly allowance per visitor. Refused page requests come back with a message; refused background requests answer 403. A banner at the top of the panel says what is off and that content resets nightly. On the public jekcms demo, combined with the nightly snapshot restore, this closes the gap a visitor used today to deactivate the demo's license.

---

## [2.121.0] - 2026-09-10  ·  _Minor_
**Trend Radar: rising searches next to the posts your site already answers with**

### Added
- Trend Radar (Growth menu). Every hour the site reads the day's rising searches for its country from Google Trends (no API key, no quota) and, when the Google Console plugin is connected, the queries whose impressions grew at least 50% in the last 28 days. Each search is compared word by word with your post titles, category and tag names, so the list shows what people are looking for today and whether you already have the answer: a found post, a topic that fits your niche, or noise. Related headlines from the trend are listed under each term.
- Three exits, nothing automatic. "Refresh the post" sends the matching post to the Content Refresh queue with a "Trending" reason; "Queue a draft" drops a brief with the source headlines into the content queue for tomorrow morning so an editor writes it; "Mute" hides the term for 30 days. The radar never publishes on its own. Region follows the site language and can be overridden; the hourly scan can be switched off.
- Content queue honours an external refresh signal. Other tools can now open a Content Refresh row for a post with their own reason (used by the radar for "Trending").

---

## [2.120.4] - 2026-09-10  ·  _Patch_
**Operator license lock: a showcase or demo installation can no longer be deactivated from the panel**

### Improved
- A site operator can lock the license against deactivation. Setting the JEK_LICENSE_LOCK constant in the configuration (or JEK_LICENSE_LOCK=1 in the environment file) hides the Deactivate button on the License page and refuses the action if it is posted anyway; activation, verification and refresh keep working. This is meant for demo and showcase installations where visitors have panel access. On the public jekcms demo a visitor had deactivated the license, which put the demo into lockdown until it was restored; the lock closes that path.

---

## [2.120.3] - 2026-09-10  ·  _Patch_
**Posts published from the content queue carry an AI-use disclosure; the Pets theme no longer links to empty categories**

### Improved
- A post published from the content queue can now carry its "AI usage" disclosure automatically. Until now the disclosure field in the editor's Editorial box stayed empty for every queued post, so sites that publish on a schedule had to open each post afterwards to set it. A queue item may state its own value, and a site can set a default for everything the queue publishes (no AI, AI-assisted and human-edited, AI-generated and human-reviewed, or editorially reviewed). Posts you write by hand in the editor are not affected.

### Fixed
- Pets theme: the mobile menu, the footer and the 404 page listed every category, including ones with no published post yet. A visitor who tapped one landed on an empty archive. Those three places now list only categories that have at least one published post, as the desktop menu already did. Empty categories stay in the admin and fill in as posts are published.

---

## [2.120.2] - 2026-09-09  ·  _Patch_
**Fresh installs on Apache no longer fail with a 500 from .htaccess; support policy applied on every channel**

### Improved
- Ticket support is granted by the license on every channel, not only in the customer portal. The free edition includes documentation, not tickets; a paid license includes six months of ticket support. The contact form's "Technical Support" subject and the client API now apply the same rule: a message from a sender without an active support entitlement is kept and read, but it does not open a ticket, and the sender receives an automatic reply explaining what is included and where the documentation and licenses are. Customers whose support period has ended are told how to renew.
- The customer portal home now shows your support status. Free license: support is not included, with links to the documentation and licenses. Paid license with 30 days or fewer left: the end date and a renewal link. Ended: a renewal link and a reminder that your license, site and updates keep working.

### Fixed
- A fresh installation on an Apache host (Plesk, cPanel) could answer every page with a 500 error. The shipped .htaccess began with an invisible byte-order mark; Apache read it as an unknown directive on the first line and refused the whole file, while LiteSpeed hosts silently tolerated it, so the problem had gone unnoticed since May. The .htaccess in the package and on every managed site is clean now, the installer strips the mark if an editor or FTP client adds it back, and the release check refuses any package text file that starts with one. Existing sites that already load fine are unaffected. If your fresh install shows this error, open .htaccess in your host's file manager and save it as UTF-8 without BOM, or replace it with the copy from the new package.

---

## [2.120.1] - 2026-09-09  ·  _Patch_
**Retired plugin no longer lingers in the menu after an update**

### Fixed
- On sites updated to 2.120.0 the retired Editorial Calendar could still appear in the sidebar, under a generic "Plugins" heading with its raw database name. The update package had left out the small replacement file that marks the plugin as retired, and an update only adds or overwrites files, so the old plugin stayed in place and its menu entry survived. The package now carries the replacement file, and the sidebar, the plugin list and the plugin loader each check the retired flag themselves, so a leftover database row can never surface a menu entry again. Fresh installations were never affected.

---

## [2.120.0] - 2026-09-09  ·  _Minor_
**One calendar instead of two: the Editorial Calendar plugin retires into Content Studio**

### Improved
- The Editorial Calendar plugin has been retired. Its board only turned existing drafts into cards - it could not create anything, so on a site without drafts it was an empty screen with no obvious next step - and its month view was a weaker copy of the Content Studio calendar that also missed scheduled posts stored without a schedule timestamp. Content Studio is now the single calendar; editor approval stays where it always was, as a core setting. The plugin disappears from the menu and the plugin list on existing installs; its old address redirects to Content Studio. New installations never receive it.
- The Content Studio calendar now places scheduled posts by whatever date they carry (schedule time, then publish time, then creation time), so posts scheduled by an import or the API no longer vanish from the month.
- Page headers no longer wrap their description in a half-width column. Six plugin pages had pinned the intro text to 660 pixels; on pages without stat cards on the right, the text broke at the middle of the strip. The header text column now flexes across the strip on every admin page.

---

## [2.119.0] - 2026-09-08  ·  _Minor_
**One voice for every AI tool, a queue that tells you which posts to refresh, and an MCP server for your agents**

### Added
- Brand voice. Under Settings → API & Automation, describe your audience, tone, how you address the reader, banned words, house rules and a sample paragraph - once. Every place the AI writes now follows it: Content Studio and the wizard, the single-post generator, social captions, video scripts, the SEO analysis and the new short answers. Your banned words join the built-in AI-cliché list, so the generation self-check catches them too. Leave a field empty and it is simply not sent; switch the whole thing off and prompts are exactly as before.
- Content Refresh, a new queue under Growth. It gathers signals that used to live in five places into one list of posts that need attention: clicks fell 30% or more in Google Console, a broken outbound link, published over 18 months ago and untouched for 12, an old year in the title, or a popular post without a short answer. Each row shows why, with a priority score, and offers Edit, Snooze for 30 days or Done. The queue rescans itself weekly; when a signal disappears the row closes on its own, and a “done” post that is edited later while the signal persists comes back. The problem a blog dies of in year two now has a to-do list.
- MCP server. Claude Code, Claude Desktop, Cursor and any Model Context Protocol client can now connect straight to your site at `/api/mcp/` with an ordinary API key. Eleven tools: site info, list/get/create/update/publish/trash posts, categories and tags, the refresh queue and the AI visibility summary. New posts are drafts until `publish_post`, which runs the same quality gate as the panel and returns the reasons when it refuses; authors are limited to their own posts exactly as in the REST API. The API Keys page shows the connection snippet; the docs have a full page.
- Trust page: “How is this sustainable?” A one-time license with lifetime updates raises a fair question, so the answer is now written down: where the revenue comes from, the measurable release rhythm, no lock-in even if jekcms disappeared (WXR/Ghost/JSON export, REST and MCP access), and what we deliberately do not promise.

---

## [2.118.0] - 2026-09-08  ·  _Minor_
**See the AI engines reading your site: AI Visibility report, per-post short answers and an llms.txt switch**

### Added
- AI Visibility, a new report under Growth. Which AI bots crawl your site (OpenAI Search, ChatGPT-User, GPTBot, Claude Search, ClaudeBot, Perplexity, Google-Extended, Common Crawl, ByteDance, Amazon, Meta, Apple and more), how often, which pages they read, when they were last seen, and whether each one is allowed or blocked by your access policy. A daily crawl chart, a 7/30/90-day window and a top-pages table come with it. Analytics scripts never saw this traffic: bots do not run JavaScript. The log is written at the server, on cached and uncached pages alike, and kept for 90 days.
- Visits that arrive from AI assistants. With ZeroTrack Analytics active, the report counts visitors who came from ChatGPT, Perplexity, Gemini, Copilot, Claude, Grok, Meta AI and others, shows their share of all visits and the pages they landed on. When an AI answer cites you, you now see the click-through.
- A short answer block for every post. In the post editor’s SEO box, write a 40–70 word direct answer to the question your title asks, or press “Write with AI” to draft one from the body. It is published as a “Short answer” box at the top of the post in all 14 themes, as the schema.org abstract in your JSON-LD, and as the post’s line in llms.txt. This is the single strongest signal for answer engines to quote you rather than paraphrase you. Off switch in Settings → SEO.
- GEO readiness list. The report tells you at a glance whether llms.txt is live, how many published posts carry a short answer and an FAQ block, and what your bot policy allows. Each row links to where you fix it.
- llms.txt can be switched off from Settings → SEO → AI Bot Access, with live links to both files right there. Seven more AI bots (Perplexity-User, Meta fetcher, DuckDuckGo AI, You.com, Mistral, Cohere, Diffbot) joined the access policy list so what you see in the report can also be governed.
- Honest by design. The report says plainly what cannot be measured: AI engines do not publish which source they showed for which query. jekcms does not invent a “visibility score”; it shows two things that are certain - crawl activity and real visits from AI assistants.

### Fixed
- The Pets theme never showed the FAQ block. Its table-of-contents generator pre-rendered the post to collect headings and threw the result away, which consumed the one-per-post guard, so the real body came out without the FAQ. The pre-render now skips the boxes; FAQ and the new short answer render once, where they belong.

---

## [2.117.0] - 2026-09-08  ·  _Minor_
**A calmer admin: grouped menu, a drawer that closes on mobile, a collapsible sidebar and a search that actually searches**

### Added
- The admin menu is now grouped: Content, Growth, Appearance, Revenue, System. Forty-plus items used to sit in one flat list, so capable features read as if they did not exist. Every plugin now lives in the group it belongs to - SEO, Google Console, Traffic, Social, Newsletter, Web Push, Audience, A/B tests and ZeroTrack under Growth; AdSense Readiness, Affiliate Links and the Ad Manager under Revenue; Forms, Quizzes, Recipe Cards, Stories, Downloads, AI Images and the Editorial Calendar under Content. Groups collapse with a click and remember their state; the group holding the page you are on always opens.
- Pin what you use. Hover any menu item and click the star - it appears in a “Pinned” group at the top of the menu, on every page, in this browser. Unpin the same way.
- Collapse the sidebar to icons. The button next to the version number shrinks the menu to a 68-pixel icon rail and gives the content the room. The choice persists, and the page paints in the chosen state without a flash.
- Ctrl+K opens a real command palette. Type a few letters to jump to any admin page or Settings tab; after two characters it also searches posts, pages, media, users and comments. Arrow keys move, Enter opens, Esc closes. The search box in the header used to be an input that did nothing on focus.
- A new release gate opens every plugin admin page with a real admin session and fails on a PHP error or a missing shell, so a page cannot break silently again. A second gate drives the new shell in a real browser at phone and desktop widths.

### Fixed
- On phones and tablets the admin menu could not be closed. Below 1024 pixels the content moved to the left edge but the 256-pixel menu stayed fixed on top of it, with no way to dismiss it. The menu is now a drawer: hidden until you tap the menu button, closed by tapping outside, by Esc, by the close button, or by choosing a page. Content is never covered.
- Admin pages scrolled sideways on small screens. The update banner drew a single 1000-pixel line and the filter toolbar did not wrap, so every page was wider than the phone. The banner wraps, toolbars wrap, wide tables scroll inside their own box, and the page body stays put. Measured on the dashboard, posts, media, settings and plugins pages: zero horizontal overflow.
- Plugin admin pages look like one product. Web Push had a full-width header over a 760-pixel column of cards, fifteen inline styles and thirteen emoji icons; it is now a two-column layout that matches the rest of the panel. Emoji used as icons were removed from thirty-nine places across fourteen plugin pages, the post editor and the media library (they render differently on every device and look like a chat window). A gate now keeps inline styles and emoji from creeping back.
- Quick search no longer leaks other authors’ drafts. Authors see only their own posts and pages in results, in line with the posts list. Result labels are translated instead of raw status codes.

---

## [2.116.13] - 2026-09-08  ·  _Patch_
**Sidebar widgets are visible again, and the AdSense contact check reads the right setting**

### Fixed
- Part of the sidebar was hidden behind a scrollbar inside it. Both themes capped the sidebar at the height of the screen and gave it its own scrollbar. Anything past that point - usually the widgets you added yourself in Customize - was only reachable by noticing a thin scrollbar and scrolling inside the column. Measured on a live post page: 580 pixels hidden in Pets, 521 in Travel. The column now flows with the page and everything in it is visible. Stickiness is still available where it belongs, in Customize → Sidebar → Sticky mode.
- The AdSense readiness check said your contact e-mail was missing when it was not. The check only looked at a setting that had no field anywhere in the panel, so a site whose owner had filled in the only e-mail field available still failed it. The check now reads the address you actually set, and Settings → General has a proper “Contact Email” field for the address you want published - separate from the admin e-mail used for logging in and notifications.

---

## [2.116.12] - 2026-09-08  ·  _Patch_
**Pets theme: sidebar widgets no longer overlap each other**

### Fixed
- The sticky widget group was sitting on top of the widgets below it. The sidebar is already a sticky, scrollable column, and the group inside it was made sticky a second time - so it rode over whatever followed. On a post page the “Categories” heading was printed inside the list above it, overlapping by 62 pixels. The inner group now scrolls with the column it lives in.

---

## [2.116.11] - 2026-09-08  ·  _Patch_
**Post layouts: the article gets the wide column again, and the recipe jump links actually go somewhere**

### Fixed
- Pets theme: the table of contents was taking the article’s column. When a post has a table of contents the theme lays out three columns - contents, article, sidebar. A sidebar rule was forcing a two-column grid on top of that, so the contents box took the wide column, the article was squeezed into roughly 320 pixels, and the sidebar dropped to its own row underneath. This happened on a clean install with nothing changed, because the theme’s own default sidebar position triggered the rule. Sidebar settings no longer override a three-column layout; they adjust the last column instead of collapsing the design.
- Trends theme: turning share buttons off shrank the article to a sliver. The layout declared a fixed three columns (share rail, article, sidebar) while two of them are optional. With sharing switched off the article fell into the 64-pixel share rail. The column set is now derived from what is actually on the page, so any combination of share and sidebar reads correctly.
- Recipes theme: six of the seven “In this recipe” links went nowhere. The list was hard-coded to a fixed set of section anchors that most posts never contain - and on a Turkish site none of them matched. The list is now built from the headings the post actually has, and it is not shown at all when there are none.

---

## [2.116.10] - 2026-09-07  ·  _Patch_
**Horoscopes: the panel now says when no new reading can be written**

### Fixed
- A silent standstill is now visible. On a Turkish site the external service’s English text has to be translated before it can be published, and translation uses the AI key. With no key configured the module wrote nothing at all and the page simply stayed on the last day that was written - with no sign of it anywhere in the panel. Plugins → Horoscopes now states the problem, says which of the two fixes applies (configure a key, or switch the source to editor text), and shows how many of the twelve signs are filled for the day, the week and the month.

---

## [2.116.9] - 2026-09-07  ·  _Minor_
**Horoscopes: weekly and monthly readings, days prepared in advance, and text produced on your own site**

### Added
- Weekly and monthly readings. The module only ever kept a reading for the current day. Each sign's page can now also show a weekly and a monthly reading underneath the daily one. If a period has no text yet, its block is simply not printed - no empty headings.
- Days prepared in advance. Plugins → Horoscopes now has a "days ahead" setting (0–7, default 3). The module fills those days quietly in the background, but a prepared day stays invisible until its date arrives: a visitor always sees today's reading, never tomorrow's. This is what stops the site running dry if the source is unreachable for a few days.
- A third source: produced on this site. Alongside "written by an editor" and "external service", readings can now be produced on your own site with your own AI key. Because the text is generated where it is published, it carries no third-party rights, it comes out in your site's language with no translation step, and - unlike the external service - it can fill future days at all.

### Changed
- The rights notice is now on the screen. Choosing the external service shows a short notice: the text is written by a third party, it arrives in English and is translated, and you are responsible for checking that its terms allow publication on your site. Each reading also carries a source label, so you can see at a glance which sign was written by an editor, produced on the site, or fetched.
- One backup feed was removed. The module used to fall back to a second free feed whose text carried a known publication's editorial voice, which makes its copyright status unclear. It is gone. Sites using the external source now use the one documented free endpoint, and can fall back to producing text on the site.

### Fixed
- A weekly reading no longer overwrites the daily one. Readings were stored one row per day and sign, so any second reading for the same day replaced the first. Rows now also record which period they belong to, and existing readings are carried over as daily ones during the update.

---

## [2.116.8] - 2026-09-07  ·  _Patch_
**The site manifest is served correctly again, and the Minimal post header divider can be turned off**

### Improved
- Newspaper theme: the rules under headings are now yours to choose. The theme drew a line under the post title block and under every H2 inside the article, and neither could be turned off. Customize → Post page now has two switches for them. Both start off, so the lines are gone; turn either back on if you want the newspaper look.
- Newspaper footer: the legal texts moved to the bottom row. The KVKK notice and the disclaimer sat in the corporate column, away from the other legal pages. They now sit in the bottom legal row next to Privacy, Terms and Cookies, and no longer repeat higher up.
- Minimal post header: the divider line is now a setting. The shared Minimal design also drew a thin line under the title with no way to remove it. Customize → Post page → Post header now has a "Divider line under the title" switch. It stays on by default there, so nothing changes unless you turn it off.

### Fixed
- /manifest.json returned the wrong file. A leftover file from an old release sat in the site root under that name and shadowed the real manifest, so browsers could not read your app name and the SEO health check reported "name unreadable". The stale file is no longer shipped and is removed from existing sites on update. The real manifest is generated for you and carries your site name, colours and icons. The same file also exposed the package checksum, file count and upload details publicly; that is gone too.
- The health check now says what to do. When the manifest address returns something that is not a manifest, the check names the cause instead of only reporting that the name could not be read.

---

## [2.116.7] - 2026-09-07  ·  _Patch_
**License screen badges now match what your plan actually does**

### Fixed
- The feature badges on Settings → License described an older tiering. "White label" showed as off on the Personal and Standard plans even though those plans can already hide the footer credit from Settings → General → Branding. "Priority support" showed as on for Standard, which does not have it - the priority queue starts at Professional. Two badges promised things we do not sell at all, 24/7 support and a reseller right; both are gone.

---

## [2.116.6] - 2026-09-07  ·  _Patch_
**IndexNow engine list corrected and the API rate limit documented as it actually behaves**

### Fixed
- The Traffic plugin card listed three IndexNow search engines; Seznam also receives the ping and is now named.
- The bundled documentation still described a Settings → Payments screen with Stripe and iyzico keys. That vendor-side code has not shipped in the install package since 2.65.6, so the pages described something you could not find. Those two integration pages are gone, along with the Help links that pointed at them, and the licence page now states the real numbers: fourteen themes, and six months of support on every plan.
- The documented API rate limit did not match the code. It is 100 requests per hour counted per client IP, changed with API_RATE_LIMIT - not per API key per minute. The help page and the API reference also promised X-RateLimit and Retry-After response headers that the API does not send; that promise is gone.

---

## [2.116.5] - 2026-09-07  ·  _Patch_
**Newspaper footer without repeated links and editable from Menus, overlay cards with author avatars, and a sidebar newsletter fix**

### Fixed
- Newspaper footer: the same page (for example the KVKK notice) could appear three times - in the services column, the pages column and the corporate row. Each address is now printed once. If a menu is assigned to Menus → Footer, that menu becomes the Pages column, so the footer is editable from Menus; the corporate row only shows legal pages not already listed. The footer customizer explains where each column comes from.
- Cards Studio "Overlay" layout: when a card body contains an author avatar image, the body was not recognised as the text block and titles stayed dark on the dark panel (Newspaper related stories). Only a direct child image now counts as the card image.
- Newspaper sidebar: the newsletter widget lost its accent background under the boxed widget style, leaving white text on white; backgrounds are kept.
- Newspaper top strip: the video link no longer fails on a server that still runs the previous helper file for a few seconds after an update.

---

## [2.116.4] - 2026-09-07  ·  _Patch_
**Newspaper polish: sidebar and card styles from design packs render cleanly, the info strip never shows a cut-off rate, and the footer customizer can restore the theme default**

### Fixed
- Footer customizer: on a theme that ships its own footer (Newspaper) the picker showed "Classic 4 columns" as selected even though nothing was saved, and saving once replaced the theme footer with no way back. The theme default is now preselected and labelled, and a "Restore theme default" button removes the footer kit record so the theme footer returns.
- Newspaper info strip: rates that do not fit are hidden from the end instead of being cut in half under the city box; the strip re-measures when the window is resized.
- Newspaper with Sidebar Studio's "Pill" title (part of the Magazine design pack): the title was invisible or floated over the widget corner. In Newspaper the filled title now renders as a full-width header bar; the dark Trending widget keeps its own header; boxed widgets no longer get a double frame.
- Homepage newsletter band: the heading disappeared when the "Boxed" section title style was active; band headings are now immune to section title styles.

---

## [2.116.3] - 2026-09-06  ·  _Patch_
**Footer legal links now point to your real pages in every theme, Newspaper info-strip and sidebar fixes, and a job title field in Users**

### Fixed
- Footer corporate and legal links (About, Contact, Privacy, Terms, Cookies, Disclaimer, KVKK, Masthead, Advertise) in all 14 themes now resolve to the pages that actually exist on your site, with the page's own title and address. Turkish sites no longer link to English paths such as /privacy-policy or /terms that only worked through redirects, and a concept without a page (for example Advertise) is no longer shown as a dead link. A release check now fetches every footer link in every theme and fails on a 404 or a redirect chain.
- Newspaper info strip: when many rates are shown the city, prayer-time and weather boxes were pushed off the strip; the rates area now scrolls inside its own space.
- Newspaper with Sidebar Studio's "Pill" title style: the widget title was invisible (dark text on the dark pill) and the header wrapper was styled a second time; titles now take the pill's colour and nested wrappers stay plain. The same nested-wrapper fix applies to the underline, uppercase and centered styles.
- Newspaper with Cards Studio's "Overlay" layout: card titles and excerpts kept the dark text colour on the dark panel; they now inherit the layout's white text.
- Users: the dashboard "Author job titles" warning sent you to Users, but the job title could only be edited on your own Profile. The user editor now has a Job title field (author box, byline and Person schema jobTitle).
- Newspaper: the top-strip and footer "Video News" links are shown only when a video tag with posts exists; the Contact link goes to your real contact page.

---

## [2.116.2] - 2026-09-06  ·  _Patch_
**Newspaper theme: a stacked header with a full-width menu bar, currency and weather chips in the top strip, a "More" menu for long category lists, and a footer pages column that no longer depends on the main menu**

### Added
- Header layout choice (Customize → Homepage): "Logo row + separate full-width menu bar" (new default, built for news sites with many categories) or "Logo and menu on one row". The menu bar gets the whole page width, so category names are no longer cut off next to the logo and chips.
- Currency and weather chips now sit in the top strip next to the date and service links (Customize → Homepage → chip position); the menu row keeps only the logo, search and dark-mode buttons.
- "More" menu: when categories still do not fit, the trailing items move into a "More" dropdown instead of being clipped; it re-measures on resize and after fonts load.

### Fixed
- Newspaper footer: the pages column (privacy policy, KVKK notice, about, contact, masthead, disclaimer) is built from the published pages themselves, legal pages first, so removing a page from the main menu no longer removes it from the footer.
- Newspaper footer: the copyright text entered in Customize → Footer now wins over the footer kit's default line.

---

## [2.116.1] - 2026-09-06  ·  _Patch_
**Safe updates: post-update self-check with automatic rollback, an error log page in the panel, and Plesk/cPanel fixes (Themes page under open_basedir, Argon2 password hashing)**

### Added
- Post-update self-check: right after the files are copied, the site checks itself over HTTP (admin login page and homepage). If a server error persists, the backup taken before the update is restored automatically, the site keeps running on the previous version, the version is put on hold so the nightly auto-update does not retry it, and the real reason (the last line of the error log) is reported to the update server and shown in the panel.
- Update lock: while files are being copied and the self-check runs, visitors see a short "update in progress" page that refreshes itself instead of a half-copied site; the admin who started the update is not affected.
- Error log page (Updates → Error log): the last lines of the application, PHP and update logs with a one-click copy button, so a "Server Error" can be diagnosed without hosting file access.
- The licence heartbeat now carries the last logged exception, the number of errors in the last 24 hours, the OPcache configuration and any held update, so support can see what went wrong on a site without asking for screenshots.

### Fixed
- Themes page returned "Server Error" on Plesk and cPanel hosts with an open_basedir restriction: it looked for a shared theme folder two levels above the installation, the restricted host raised a warning and the page died. The lookup now only runs in the jekcms.com multi-site layout; customer installations never look above their own folder. A new release check runs the admin panel under an open_basedir restriction exactly like Plesk.
- Password hashing failed with "A thread value other than 1 is not supported" on PHP builds that use libsodium for Argon2 (Plesk PHP 8.4): changing a password or creating a user returned a server error. Hashing now uses a single thread (security comes from memory and time cost) and falls back to bcrypt where Argon2 is unavailable.
- Legal page generator could fail with a duplicate-slug database error when a page with the same address was in the trash; the trashed row is now restored and reused.
- Social callback routes (/social/callback, /pinterest-callback, /social/uninstall, /social/delete-data) returned a fatal error on installations without the Social plugin; they now answer 404.
- Updates → History could fail with "Call to undefined function format_bytes" on some installations; the helper is now always available.
- Themes page could return "Server Error" on hosts whose database does not listen on port 3306 or uses a socket: the page opened its own raw database connection without the configured port. It now uses the core connection (port, socket and options included).
- Stale-code guard after an update: the self-heal page is now shown on every fatal within the update window (previously the 60-second throttle let a raw "Server Error" through on the second hit), the pattern also covers type and argument errors, uncaught errors in the first 15 minutes after an update use the same auto-refresh page, and the refresh stops after three attempts so a real bug never loops.
- After a successful update the panel shows a short "preparing the site" page before returning to Updates, instead of loading new admin code in the same process that still had the old code cached.
- The update request no longer inherits the host's execution-time and memory limits and completes even if the browser tab is closed.

---

## [2.116.0] - 2026-09-06  ·  _Minor_
**New Newspaper theme for news sites, a story-type box in the editor, and the Astrology plugin**

### Added
- Newspaper theme (14th theme): an editorial news portal layout - top strip with date and service links, red breaking bar with timestamps, market strip (currencies, gold, Bitcoin, Ethereum) with city, weather and next-prayer countdown that follow the visitor's location, numbered hero slider, social video strip, category blocks, most-read list, two-column category boxes, Photo Focus panel, infographic strip, columnists row and daily horoscope. Grey page with boxed white cards, Rubik headlines, full dark mode. Every color, font, strip and section is editable in the customizer; the Newspaper footer template (Hürriyet-style five columns + social circles) is enabled by default.
- Story type box in the post editor: when the active theme declares content kinds, a "Story type" select (Standard / Video / Photo gallery / Infographic / Breaking) adds the matching tag on save and explains where the story will appear - no need to remember tag names.
- Astrology plugin: daily horoscopes for all twelve signs (free API, translated with the site AI key on Turkish sites, editable per day in the panel) with /burc and /burc/{sign} pages and a homepage strip.
- Recommended plugins card on Themes and Dashboard: a theme can list the plugins it works best with (one-click activate) and a "Where does this theme pull content from?" guide.
- Newspaper footer template for the footer kit: logo + copyright row, five bold link columns, corporate links row and legal text.

### Improved
- Layout engine: new homepage sections (info strip, video strip, category block, most-read, dual category, photo focus, infographic, columnists, astrology) with source settings (tag or category) shown on each card.

---

## [2.115.3] - 2026-09-05  ·  _Patch_
**Imported "&" names shown correctly, tidier excerpts, and a hero that fills its column in the News theme**

### Fixed
- WordPress import: category and tag names, titles and excerpts that WordPress stores as HTML entities ("Kültür & Sanat") were saved verbatim and escaped again on screen, so visitors saw "&amp;". Both import paths now decode them before saving; migration 10 repairs sites imported earlier (category and tag names, post titles and excerpts only, post bodies untouched).
- WordPress import: an excerpt generated from the body was cut at the 160th character in the middle of a word. It now ends at a word boundary with an ellipsis.
- News theme: when the two secondary hero cards were taller than the main card, a large blank area opened under the main story's excerpt. The main image now stretches to fill the column and the byline sits directly under the text.

---

## [2.115.2] - 2026-09-05  ·  _Patch_
**News theme: header buttons back in the navigation bar, no empty box next to a single headline**

### Fixed
- News theme: the search, dark-mode and mobile-menu buttons rendered as a lone row under the navigation bar on every install (the stylesheet expected them inside the bar). They now sit at the right end of the bar, white on the dark background, and follow the text colour in the inline header layout.
- News theme: a site with a single published post showed the headline card next to an empty grey box. The hero grid collapses to one column until a second story exists.

---

## [2.115.1] - 2026-09-05  ·  _Patch_
**English installs without Turkish leftovers, and one newsletter band instead of two**

### Fixed
- English sites and dashboards: the remaining Turkish strings are gone. Posts list "Date" column header, the membership price hint in Settings, the sidebar position options in the customizer (they showed both languages at once), the font preview sample, the support ticket error and delete confirmation, the image import confirmation, the Crypto theme's code-copy button and the Lifestyle theme's empty search results text now follow the site language.
- Lifestyle theme on a fresh install showed two full-width newsletter bands stacked above the footer, and two newsletter widgets in the post sidebar. The footer band now steps aside when the homepage layout already has a newsletter band, and the theme's own sidebar widget yields to the universal one.
- Customizer: select options declared with separate Turkish and English labels crashed the page ("Array to string"); they now render in the panel language. is_home() also recognises the homepage of a site installed in a subdirectory.
- Release gate: a new English-install check switches the test install to English, tours every theme across 11 page types plus every dashboard page, and fails on any Turkish word or a doubled newsletter band.

---

## [2.115.0] - 2026-09-05  ·  _Minor_
**A fresh install that looks finished: sample content, cover images and the themes checked on an empty site**

### Added
- Setup wizard: "Start with sample content" is on by default. It seeds three categories, nine short guide posts with generated cover images, tags and a main menu, so the theme you pick looks complete from the first minute. Everything is removed with one click under Posts; the option is hidden for WordPress migrations.
- The welcome post created by the wizard now ships with a cover image, and the site description is seeded in the site language (the schema's English text no longer leaks into footers and brand cards).
- Sample content is seeded through one implementation shared by the wizard and the admin button; covers are editorial two-tone compositions instead of flat gradients, and removal also clears the menu items, tags and cover files it created.
- Release gate: a fresh-install tour walks every theme in the wizard-only state and with sample content, checking eight page types for PHP errors, broken local images, empty grids, template leftovers and English strings on a Turkish site.

### Fixed
- Starter theme: the featured hero grid squeezed images into a 140px strip (a list-card width rule leaked into the hero); the header no longer appends a second "Home" link next to the menu and shows a fallback navigation when no menu is defined.
- Finance theme: the post page printed the cover path relative to the page (a 404 for uploaded covers); Travel theme: the post hero referenced a non-existent AVIF sibling and rendered black, and related cards stacked full-width because the grid rules only loaded on the homepage.
- News theme on Turkish sites: relative times ("3h ago"), dates, LIVE/NEW badges, comment and contact form labels, the search page and the 404 page were English; the default avatar pointed to a missing file. Trends theme: the "Videos" section presented ordinary posts as videos when no post contained a video.
- Turkish defaults for theme texts that shipped in English (Finance disclaimers, Health/Recipes/Travel footer and newsletter copy, Recipes home sections, Lifestyle newsletter note, Recipes e-mail placeholders); Crypto's trending box and Health's author list are hidden when they would be empty.

---

## [2.114.0] - 2026-09-05  ·  _Minor_
**Premium customizer: button studio, top bar pro, header and footer colours, one control per concept**

### Added
- Button studio (Layout → Buttons): style (solid, outline, soft tint, ghost), hover effect (darken, lift, glow, fade), shadow, plus background and text colour with light/dark pairs under Colors → Links and buttons. A live preview in the customizer mirrors every choice, including the theme's primary colour.
- Top bar pro: bar height (slim / normal / tall), content alignment for a single slot, announcement link shape (underlined text, pill button, text + arrow), scrolling announcement text that respects reduced-motion, and two new visibility options: post pages only, every page except the homepage. A live top-bar preview sits above the settings.
- Header and footer colours (Colors → Header and footer): background and text colour for the header and the footer, each with a dark-mode pair; empty fields keep the theme colour, and a dark-only value is scoped to dark mode so the light theme is untouched.
- Dead-setting detector: every customizer field is changed one by one and seven page types are compared; a field that leaves no trace fails the release gate. The full run covers every theme and about 270 fields per theme. A companion selector-coverage audit loads each theme in a headless browser and checks that the CSS a setting emits actually matches elements in that theme; it found the menu, button, sidebar, byline and tag gaps fixed in this release.

### Improved
- One control per concept: the theme's own "sticky header" switch and the universal "sticky behaviour" selector asked the same question twice. The selector is now the single control and drives the theme's header class as well ("Not sticky" makes the theme header static, "Always pinned" pins it).
- Themes that ship their own header social-icon row (Health, Personal) no longer also offer the universal "social icons in the header" switch, and the alias that could print two icon rows was removed.
- Customizer navigation: heading weight, letter case, letter spacing and article text width moved from Layout to Fonts → Size and shape; the Archive, Media and Mobile tabs now use named sections (Archive layout, List, Archive heading, In-content images, Text scale, Mobile layout) instead of a single "General" pile.

### Fixed
- Main menu design (link style, size, weight, letter case, spacing, active highlight, alignment) produced CSS that matched nothing in eight themes because their menus use different markup (crypto, tech, travel, personal, trends, health, entertainment and starter); the selector set now follows every built-in theme's real header navigation. The dropdown design option is only offered on themes that render submenus.
- Button size, weight and uppercase options targeted only .btn/.button classes and did nothing on six themes; they now reach the themes' real button classes (form submit, load-more, newsletter and header buttons) while leaving icon, share, reply and pagination buttons alone.
- "Hide the sidebar on mobile" missed several themes' sidebar wrappers; the rule now uses the same sidebar selector list as the Sidebar Studio. Byline separator / letter case and tag block design now cover the byline and tag markup of every theme.
- Starter and Finance themes never printed post tags (the template read a field the page loader does not fill), so the tag block design had no effect there. Lifestyle, Pets and Minimalist query tags but have no tag block; choosing a tag block design now prints one after the post on those themes.

---

## [2.113.2] - 2026-09-04  ·  _Patch_
**Footer flush with the page bottom, FAQ accordions survive editing**

### Fixed
- Health theme: article pages showed a white band below the footer. An older body padding rule was still applied on posts; the footer now sits flush with the bottom of the page on every template. A new release gate opens every theme's home, post, category and page in a real browser and fails if anything is left below the footer.
- Health theme: when imported content carried two FAQ sections under different headings (e.g. "FAQ" and "Sıkça sorulan sorular"), both were printed. The duplicate-FAQ collapse now recognizes Turkish headings as well and keeps only the last section.
- Editor: FAQ accordions and generic collapsible blocks that came from imports or older themes (details/summary markup) were dropped when a post was opened and saved, leaving plain paragraphs. They are now recognized and kept as FAQ and accordion blocks.
- Customizer defaults can now carry a Turkish text; the footer brand blurbs of the Health, Crypto and Recipes themes no longer fall back to English on Turkish sites.

---

## [2.113.1] - 2026-09-04  ·  _Patch_
**Personal theme footer shows every saved social account**

### Fixed
- In the Personal theme, social accounts saved in Settings (X, GitHub and the newer networks such as Threads or Bluesky) were missing from the footer kit even though they were ticked in the footer's network list; the theme kept its own short list of seven networks. The footer now reads the same social registry as Settings, every network gets its brand icon and label, and older "twitter" entries map to X.

---

## [2.113.0] - 2026-09-04  ·  _Minor_
**18 social networks, entered once, shown everywhere**

### Added
- Settings → Social Media now covers 18 networks: X, Instagram, Facebook, YouTube, TikTok, Threads, LinkedIn, Pinterest, WhatsApp (channel or number), Telegram, Bluesky, Mastodon, Discord, Reddit, Twitch, Spotify, Medium and GitHub. You may type a handle (@name) and the address is completed. Every network has a real brand icon.
- One registry feeds every surface: the footer kit's network list, the header action group, the "Follow us" strip, the sidebar social widget and the link-in-bio page all read the same accounts. The footer list now shows exactly the networks in Settings, in the same order, with old saved "twitter" entries mapped to X.

---

## [2.112.3] - 2026-09-04  ·  _Patch_
**Missing social icons, real share icons and archive card spacing**

### Fixed
- The "Follow us" strip showed an empty circle for GitHub because the icon set had no GitHub drawing. GitHub, Mastodon, Bluesky, Discord, Reddit, Twitch, Spotify and Medium icons were added; a network without an icon now shows its initial instead of an empty circle. A release gate checks that every network in Settings → Social has a real icon.
- The personal theme's own share card used the letters X / in / f in boxes; it now uses the real brand icons (X, LinkedIn, Facebook, WhatsApp) in round buttons.
- Archive list cards on the personal theme stacked the category chip, title and date with no breathing room; they now have proper spacing, a smaller chip, and a single-column layout with a wide image on phones.

---

## [2.112.2] - 2026-09-04  ·  _Patch_
**Sidebar widget spacing and the dark-mode reading progress circle**

### Fixed
- Sidebar widgets sat almost touching each other when the Sidebar Studio grouped sticky widgets, because the theme's spacing rule did not reach inside the sticky group. Spacing is now applied between every widget wrapper, inside and outside the group, and follows the Sidebar Studio gap setting (tight / normal / roomy).
- The circular reading-progress indicator drew its background and its percentage text from different colour tokens, so in dark mode on some themes the number was dark on a dark disc and unreadable. Both now come from the same token set; the percentage always contrasts with the disc.

---

## [2.112.1] - 2026-09-04  ·  _Patch_
**Sidebar widgets now match the theme's card look**

### Fixed
- Universal sidebar widgets (most read, recent posts, categories, tags, newsletter and the rest of the Sidebar Studio set) rendered without a box or padding next to the theme's own card widgets on entertainment, finance, lifestyle, minimalist, news, personal, pets, starter and travel, so lists looked glued to the edges on phones. They now take the theme's own widget card (background, border, corner, padding). Call-to-action and banner widgets keep their own designs.

---

## [2.112.0] - 2026-09-04  ·  _Minor_
**Spam protection 2.0 for comments - catches what slipped through, learns from your decisions**

### Added
- Language and script check: comments in Cyrillic, CJK or Arabic script on a Turkish/English site, and English-only text with a link on a Turkish site, now score as spam. Gambling, adult, pharma, loan/crypto and SEO phrase and brand lists in Turkish, English and Russian (1win, 1xbet, "deneme bonusu", "рабочее зеркало" and hundreds more).
- Links are now detected even without http: bare domains such as psee.io/xxxx count, and the URL-shortener list grew (psee.io, t.ly, cutt.us, clck.ru, vk.cc and more). Arrow-style calls to action before a link are a signal too.
- Classic flattery templates ("impressed with your writing skills", "do you offer guest writers", "paid theme or did you modify it") and homoglyph tricks (Latin words with Cyrillic or full-width letters) are recognised.
- Random-looking author names (Zenas6r, 1win_kbSi), disposable email domains, suspicious website fields, missing hidden timestamp, missing Referer or Accept-Language headers, and the same text posted again from another IP all add to the score.
- A learning model: every time you approve a comment or mark one as spam, the filter learns your site's own spam and genuine wording and joins the scoring after 10+10 examples.
- Optional external reputation: StopForumSpam (no key, cached, fails silently) is on by default; an Akismet API key can be added and is verified on save.
- Retroactive cleanup: pending comments are rescanned with the current filter every night, and Spam Protection has a "Rescan pending comments now" button (optionally including approved ones). Spam found this way moves to the spam folder, never deleted without you.

---

## [2.111.1] - 2026-09-03  ·  _Patch_
**Performance report moved under Settings → Server**

### Improved
- The Performance (real-user Core Web Vitals) report no longer sits in the Appearance menu; it lives under Settings → Server next to the SEO status, with a back link on the report page. The address is unchanged.

---

## [2.111.0] - 2026-09-03  ·  _Minor_
**Social Publishing 2.1: the Social Traffic Pack - link in bio, audio articles and podcast feed**

### Added
- Platform-specific copy written by AI: instead of one template for every network, each share gets its own text - a one-line hook on X, three to five lines and a question on LinkedIn, a conversational tone on Threads and Bluesky, caption plus hashtags and "link in bio" on Instagram, a keyword-rich description on Pinterest. Uses your existing AI key; without a key or a reply, the template is used as before. Generated once per post and stored.
- Smart timing: when enabled, each share is moved into the hours when that network's readers are most active (site time zone, weekdays for LinkedIn and Reddit); your gap and spread settings still apply.
- UTM tagging: every shared link now carries utm_source=network, utm_medium=social and a campaign name you choose, so ZeroTrack and GA4 show which network brings visits. Canonical links on Dev.to, Hashnode, WriteFreely and Micro.blog are left untouched. On by default; can be switched off.
- Link-in-bio page at /bio (alias /links): a fast, mobile-first page with your logo, tagline, custom buttons, the latest posts with thumbnails and social icons - one link for Instagram, TikTok and YouTube profiles. Its links are UTM-tagged as "bio".
- Audio articles: voice the whole post with the Video Studio speech engine (Gemini or OpenAI) from Studio → Audio article, or let new posts be voiced automatically. A "Listen to this article" player appears at the top of the post on every theme.
- Podcast feed at /podcast.xml: voiced posts become episodes in an Apple Podcasts and Spotify compatible RSS feed with title, author, email, cover image and category settings. MP3 when ffmpeg is available on the server, WAV otherwise (Apple requires MP3/M4A; Spotify accepts WAV).
- Evergreen re-sharing can now prefer the most-read posts instead of a random pick.
- ZeroTrack: a Social Media Traffic card shows visits per platform (from utm_source and referrer, including X's t.co, Instagram, Threads, Bluesky, Telegram, TikTok and more) and the share of all visits.
- TikTok appears in the connections list as "planned" with an honest note: TikTok's Content Posting API only allows public posts from audited apps; download the Video Studio MP4 and upload manually until then.

### Improved
- Google preferred source block redesigned: kicker, title and subtitle in one column next to the button, hairline top and bottom instead of a box, stacks on phones.

---

## [2.110.0] - 2026-09-03  ·  _Minor_
**Google preferred source button**

### Added
- Google preferred source button: readers can make your site a preferred source in Google Search with one tap, so your posts carry the "preferred" badge in Top Stories and AI Mode for them. Customize → Post → Google preferred source: Google's official button or a script-free link that opens Google's source preferences, placement at the start or end of the post (or both) and in the header action group, light or dark button, custom texts. Works on every theme.
- Privacy and performance: Google's script loads only on pages that show the button, once and asynchronously; when the cookie consent bar is enabled it loads only after consent, and the link is shown until then. Without JavaScript the link is always available.
- Measurement: Google does not report this feature, so button clicks are counted on your site. Admin → News Platforms shows whether the button is on, whether the install is at domain level (a Google requirement), the click total, a link to search for your site in Google's source tool and a link to the Google documentation.

---

## [2.109.0] - 2026-09-03  ·  _Minor_
**Share Studio and site width presets**

### Added
- Share Studio: the post share buttons are now fully designable on every theme - six styles (brand fill, soft brand tint, outlined, single colour, minimal, brand colour with the network name), four shapes (circle, rounded, square, pill), three sizes, real brand icons for X, Facebook, WhatsApp, Telegram, LinkedIn, Pinterest, Reddit and Bluesky plus email, copy link, print and the device share sheet, a network list you can order, a small label or a heading line, placement above the content, below it, both, or as a floating bar on the left or right edge, and a mobile behaviour of your choice (inline, sticky bottom bar, a single share button that opens the device share sheet, or hidden).
- Share counts: shares are measured from clicks on your own buttons (the networks no longer expose public counters) and shown as a total or per button, with a display threshold so a fresh post never shows zero. Counts load after the page, so full-page caching stays intact.
- Site width: Customize → Layout → Site width offers narrow (1000), standard (1200), wide (1400), extra wide (1600), full width and a custom value. The header, content, hero and footer wrappers follow the chosen width on every theme; health, travel, lifestyle, recipes and starter carried hard-coded wrappers that used to ignore it. The minimalist theme keeps its reading column and applies the preset to the site frame.
- A real-browser release gate loads every theme at two widths on the home, post and category pages and fails on any wrapper that renders wider than the chosen size or causes horizontal overflow.

---

## [2.108.0] - 2026-09-03  ·  _Minor_
**Reaction Studio 2.0: jekcms artwork set, meter cards and 16 reactions**

### Added
- A jekcms-drawn reaction artwork set replaces system emojis in the reaction bar: 16 flat vector faces and symbols (like, dislike, love, in love, fire, clap, haha, wow, cool, cute, thinking, mind blown, confused, sad, cry, angry) that look identical on every device and scale with the text. The standard bar, every studio design and the entertainment theme's own bar use it; Customize → Post → Emoji artwork switches back to system emojis.
- Meter cards design: each reaction is a card with the emoji floating above it, the count, a share bar that fills against the other reactions and an uppercase label pill that takes the accent colour when chosen. Labelled tiles were redrawn as soft, borderless tiles.
- Two new emoji sets (Social with 7, Magazine with 9 reactions) and seven new reaction types accepted by the reaction API; custom lists now take up to ten keys.

### Fixed
- Top bar / announcement strip: switched on with no announcement text and no link, the strip rendered nothing, so the toggle looked broken. It now shows the site tagline from Settings → General, or today's date, until you add text.
- Standard reaction bar: the chosen reaction no longer inverts the emoji colours; it is marked with a soft tint and a bold count.

---

## [2.107.0] - 2026-09-03  ·  _Minor_
**Reaction Studio: the emoji reaction bar is now designable on every theme**

### Added
- Customize → Post → Emoji reactions: five designs (boxed, pills, card with title, minimal, labelled), emoji sets built from the shared reaction system (classic, news, fun, trio or a custom list of up to eight), full-colour or monochrome emojis, three sizes, placement (end of content, before comments, start of content), alignment, bar title, count display, hover effect and an accent colour for the chosen reaction. Works on every theme; a theme's own reaction area is replaced when a design is chosen.

### Improved
- The standard reaction bar's harsh full-strength divider and button borders were softened; buttons expose their state to screen readers.

---

## [2.106.0] - 2026-09-03  ·  _Minor_
**Main Menu Studio with live preview and Top Bar 2.0 with a menu location**

### Added
- Customize → Layout → Main menu design: link style (plain, underline, pill, boxed), text size, weight, letter case, item spacing, active-page highlight (underline, pill, bold, dot), alignment and dropdown design (soft, sharp, dark), with a live mock preview inside the customizer. Works on every theme's header menu.
- Top Bar 2.0: the announcement strip now has left and right slots you fill with announcement text, a top-bar menu, social icons, today's date or a contact line, plus optional custom background and text colours. A new "Top bar" menu location in Admin → Menus feeds the strip; the customizer explains how to create it.

### Improved
- A theme's own header-tab switches (such as the scrolling trending strip) no longer sit next to the universal announcement bar; they moved under Advanced with the theme's heading, so the two are not mistaken for the same thing.

---

## [2.105.0] - 2026-09-03  ·  _Minor_
**Home Studio Pro: section heading pack, bands and spacing, per-section card options, and Palettes 2.0**

### Added
- Every post-list section on the homepage (latest, most read, recommended, opinion, videos, related, gallery) now has a subtitle, a "view all" label and target (empty = the chosen category or the next page), heading alignment, a section background band (soft, brand or dark) and vertical spacing.
- Per-section card options that override the Cards tab only for that section: image ratio (16:9, 4:3, 1:1, 3:4, 21:9), excerpt, meta row, category badge and title size. Category selection stays a one-click chip picker.
- Palettes 2.0: eight curated palettes (Ink, Ocean, Forest, Ember, Rose, Sand, Slate, Coral) that set all eight colour roles for light and dark mode at once, with AA text contrast. Clicking a palette also switches on optional colour roles, so it applies fully; the Default palette restores the theme colours.

---

## [2.104.0] - 2026-09-02  ·  _Minor_
**Search Studio: a theme-independent search experience opened by the header button**

### Added
- Customize → Layout → Search: choose what the search button opens - full-screen overlay, top panel, dropdown under the button, or the search page. Placeholder text, results as you type (first 8 hits inside the box), suggestions before typing (categories, most read, or both), keyboard shortcut (Ctrl+K and /), and an optional header button for themes that ship none.
- The theme's own search button is captured, so the experience works even when a theme's script is out of step with its template. Keyboard navigation in results, Esc to close, focus returned to the button, scroll lock; dark-mode safe colours and line icons.

### Fixed
- On two customer sites the header search button did nothing because the theme script looked for different element ids than the template printed; the script now falls back to the template's ids, and Search Studio bypasses the problem entirely.

---

## [2.103.1] - 2026-09-02  ·  _Patch_
**Customizer colours no longer override a theme's dark mode**

### Fixed
- On themes with a dark-mode toggle, the customizer wrote its light text, background, surface and border colours unconditionally, so switching to dark mode kept white cards and dark text in the new blocks, the quiz card and several theme areas. Those colours now apply to light mode only; the theme's own dark values take over in dark mode. Brand colours, fonts and sizes are unchanged in both modes.

---

## [2.103.0] - 2026-09-02  ·  _Minor_
**Dark-mode safe blocks, a cleaner sidebar table of contents, author card only on posts, quiz dark mode**

### Improved
- Sidebar table of contents redesigned: numbered entries with thin dividers, the active section in the brand colour, no side bar.
- A new release check activates the quiz plugin, builds a sample quiz, opens its standalone page and the shortcode embed, scores answers on the server and checks the instant-feedback guard and the dark-mode stylesheet.

### Fixed
- On dark themes whose colour variables use different names, the new post-page blocks (read this next, related, navigation, boxes, 404) could fall back to light-grey text that was unreadable. Every fallback now derives from the surrounding text colour, so the blocks read correctly in light and dark alike; the reading toolbar also follows the theme's own dark toggle.
- The sidebar author card printed on category, tag, author and search pages, where it repeated the page it was on and took space for nothing. It now appears on single posts only, whatever its visibility setting says.
- The quiz card stayed white on dark themes that switch mode with a toggle; it now follows the theme's surface, text and border colours in both modes.

---

## [2.102.1] - 2026-09-02  ·  _Patch_
**Cleaner, editorial look for the new post-page blocks: no coloured side stripes, gradients or emoji icons**

### Improved
- The in-article "read this next" box is now an editorial block with thin top and bottom rules, an uppercase label row, thumbnail, title and a circular arrow; the single-line strip keeps label and title on one line.
- Blockquote designs: "left colour bar" became "thin rules (top and bottom)" and the card design lost its side stripe. The members-only banner uses a solid brand colour, the author box cover band is solid, and the reading toolbar uses line icons instead of emoji.

---

## [2.102.0] - 2026-09-02  ·  _Minor_
**Error and empty-state pages: smarter 404, no-results and empty-category designs, maintenance / coming-soon page and members-only box designs**

### Added
- 404 page gained an image / illustration, background colour, extra HTML, "Did you mean?" suggestions (the closest posts matching the broken address) and an optional countdown redirect to the homepage with a "stay here" button.
- Empty-state designs for no-search-results and empty category / tag pages: friendly card, explore (search + categories + recent posts) or minimal, with custom heading and text; works on every theme's own empty block.
- Maintenance / coming-soon page designed from the customizer: dark, light or brand-colour style, heading, text, countdown, "notify me" email form (Newsletter plugin), social icons, logo and background. Maintenance answers 503 so search engines wait; coming-soon answers 200 with noindex. Signed-in admins keep seeing the site.
- Members-only content box designs (soft card, blurred preview + card, brand-colour banner) with custom heading and text; theme default keeps the current inline box.

---

## [2.101.0] - 2026-09-02  ·  _Minor_
**In-article "read this next" and newsletter / button boxes, byline separators and auto-loading the next post**

### Added
- In-article "read this next" box placed after a chosen paragraph: card with image, single-line strip or a small list of one to three posts; label and source are configurable. Works on every theme through the common content hook.
- In-article newsletter signup or text + button box after a chosen paragraph, in card, lined band or minimal designs. The signup posts to the Newsletter plugin with the same protection fields as the popup and tags subscribers with the "inline" source.
- Byline separators (dot, pipe, slash or stacked) and byline style (small caps, small and muted) for the post header design and the themes' common byline rows.
- Auto-load the next post (experimental): when the reader reaches the end, the next post opens below on the same page and the address updates; up to three posts, without ad or comment blocks.

---

## [2.100.0] - 2026-09-02  ·  _Minor_
**Reading Mode 2.0, share-selected-text bubble, last-updated badge, tag block designs and a follow-us strip**

### Added
- Customize → Post → Reading experience now controls the reading toolbar: on/off, corner, tool set (text tools, sepia, focus, listen, print), reading time and the resume reminder. The Settings → Advanced switch remains the site-wide default.
- Share-selected-text bubble: selecting a sentence shows X / WhatsApp / copy; the quote travels with the post link.
- "Last updated" badge at the start of the content, only when the content changed or always, with a custom label; the date matches the structured data.
- Tag block designs (filled pills, outlined, #hashtag, minimal, hide) and an end-of-post follow-us strip (named chips, icons only, thin line) fed by Settings → Social.

### Fixed
- Reading Mode loaded on every page and could appear over the first card on the homepage; on post pages its text size applied to the whole page and the reading time counted header and footer text. It now loads on single posts only, scales only the article content and counts only its words.
- Reading Mode labels were Turkish on every site and the voice was fixed to Turkish; labels now follow the site language and the voice matches it. The toolbar no longer overlaps the back-to-top button, the progress bubble or the up-next card in the same corner.

---

## [2.99.1] - 2026-09-02  ·  _Patch_
**Reading indicator placement is one clear choice; theme and universal table-of-contents switches merged**

### Fixed
- The reading progress indicator showed only an on/off switch and hid its placement options until toggled. It is now a single choice: theme default, off, the theme's own bar (where the theme ships one), top or bottom bar, left or right rail, percent bubble or minutes-left bubble. Thickness, colour, gradient and corner appear as soon as a universal placement is chosen.
- Themes with their own progress bar or table of contents no longer show a second switch next to the universal one; the single choice drives both, so a bar or contents box never prints twice.

---

## [2.99.0] - 2026-09-02  ·  _Minor_
**Customizer settings grouped into titled section cards**

### Improved
- Every customizer tab now lays its settings out in titled section cards instead of one flat grid: Post (header, reading experience, sharing, author box, comments, navigation, related posts), Sidebar (where it appears, position, widget design), Cards (design, category badge, content), Layout (announcement bar, call-to-action, header, footer, buttons, elements, colour mode) and Advanced (custom code, back-to-top, 404 page). Each card shows a short description and its setting count.
- Cards whose settings are all hidden by a parent switch hide themselves, and fixed multi-column rows collapse to two or one column when the panel is narrow (for example while the live preview is open).

---

## [2.98.0] - 2026-09-02  ·  _Minor_
**Post page pro: reading indicator placements, table of contents, universal related posts, new navigation designs and an up-next bubble**

### Added
- Reading progress indicator now has six placements: thin bar at the top or bottom, vertical rail on the left or right, a percent bubble, or a minutes-left bubble; plus thickness, colour, gradient fill and bubble corner.
- Table of contents generated from the post's H2/H3 subheadings: box, numbered, collapsible or floating on wide screens, with a custom heading, depth choice and active-section highlight while scrolling.
- Universal related posts block on every theme: grid, list, title-over-image, horizontal cards or numbered titles only; heading, count, source (tags/category), columns, excerpt and placement before or after the navigation. Hides the theme's own block and the studio section so nothing prints twice.
- Previous/next navigation gained two designs (arrow circles, split halves), a block heading and editable labels.
- Up-next bubble: once the reader passes 70% of the post a dismissible card for the next post appears in the corner; corner is selectable and it stacks cleanly with the back-to-top button and the progress bubble.

---

## [2.97.0] - 2026-09-02  ·  _Minor_
**Category badge styling on cards: seven looks, custom colours, size and letter case**

### Added
- Customize → Cards now styles the category label on every card: brand fill, soft tint, outline, dark, light, frosted glass over images, or custom background and text colours; plus four sizes and letter-case control. Works on every theme and on the universal card looks; theme default keeps the theme's own badge.

---

## [2.96.2] - 2026-09-02  ·  _Patch_
**Distinct icons for every customizer section and an end-to-end form check**

### Improved
- The customizer navigation showed the same bookmark icon for Header, Archive, Media and Mobile; each section now has its own icon.
- A new release check logs in, saves the real customizer form across seven sections, confirms each change on the homepage, a post and a category page, then resets and confirms nothing is left behind.

---

## [2.96.1] - 2026-09-02  ·  _Patch_
**Customizer audit close-out: forked themes get every universal panel, dead-setting sweep clean**

### Fixed
- Sites running a forked theme now see the same universal customizer panels as every stock theme (colours, typography, header, archive, elements, media, mobile); one fork was missing the post featured-image switch its template already read.
- A final dead-setting audit across every theme found no setting without a visible effect.

---

## [2.96.0] - 2026-09-02  ·  _Minor_
**Elements, media and mobile controls plus a default colour mode on every theme**

### Added
- Appearance: button size, weight and uppercase text; form field style (rounded, pill, underline, square); blockquote style (colour bar, large quote mark, card, centered); table style (striped, bordered, minimal); link hover effect. Each applies across the theme's own buttons, forms and article content.
- Media: corner radius and shadow for images inside posts, slight zoom on hover, caption style, and click-to-enlarge (a self-hosted lightbox with Esc and click-outside to close).
- Mobile: text scale for small screens, hide the sidebar on mobile, and a fixed bottom bar with Home, Search, Share (native share sheet where available) and Back to top in light, dark or brand style.
- Default colour mode - light, dark or follow the device - on every theme with a dark palette; a visitor's own toggle choice always wins.

---

## [2.95.0] - 2026-09-02  ·  _Minor_
**Archive Studio, hero content control and universal related posts on every theme**

### Added
- Archive Studio (Customize → Archive): switch category, tag and author pages to a universal layout while keeping the theme's header and footer - four header bands (minimal, colour band, cover using the category image, centered), card look (grid, list, masonry, title-over-image, horizontal), columns, posts per page, sort order, description and post count, and an optional sidebar fed by Sidebar Studio. Author pages get an avatar, bio and social links header.
- Hero content: choose what the homepage hero shows - featured posts, latest posts, chosen categories, or manual slides you write yourself (title, text, image, button, link) - plus image darkening, hero height and text alignment. Any choice other than Theme decides renders the universal rotating hero with the existing slide, speed and arrow controls.
- Related posts: a universal related section with post count, source (shared tags, same category, or mixed) and a card look, available under the post layout on every theme; themes with their own related block switch to it when a card look is chosen.
- Customizer fields that depend on a parent choice now stay hidden until that choice is made.

---

## [2.94.0] - 2026-09-02  ·  _Minor_
**Header Studio: announcement bar, header button and social icons, transparent and smart-sticky header on every theme**

### Added
- Announcement bar above the header: text plus an optional link, four styles (brand, dark, soft, outlined), shown on all pages or the homepage only, dismissible with the visitor's browser remembering the choice.
- Header button (subscribe, contact, shop…) in solid, outline or pill style, optionally opening in a new tab, and a social icon cluster fed by Settings → Social links - both placed inside the theme's own header on every theme.
- Header behaviour: transparent over the homepage hero (returns to normal on scroll), sticky mode (theme default, always pinned, smart hide-on-scroll-down, or not sticky) and a shadow choice.
- All of it is off by default; nothing changes until you turn it on under Customize → Header.

---

## [2.93.0] - 2026-09-02  ·  _Minor_
**One colour system and one typography panel on every theme, portable settings, and full export**

### Added
- Colours: every theme now exposes the same eight roles - primary, secondary, text, muted text, page background, card surface, border and link - each with a light and a dark value. Where a theme did not offer a role, an optional field appears: leave it off and the theme's own colour stays exactly as designed; tick Customize and your colour is written to every variable name the theme uses.
- Typography: heading and body font pickers on all themes (blank keeps the theme font), plus heading weight, letter case, letter spacing and an article text width preset. Everything is off until you choose it.
- Settings now travel between themes: fields that mean the same thing under different names (breadcrumb, share buttons, author box, colours, fonts) resolve to each other, so design packs and imported settings land correctly on every theme.
- Export includes homepage, post and sidebar layouts and the version history; import restores them.

### Fixed
- The personal theme's custom CSS and HTML fields used a plain text box; they now use the code editor like every other theme.

---

## [2.92.4] - 2026-09-02  ·  _Patch_
**Universal homepage cards: boxed surface, breathing room and a saner horizontal layout**

### Improved
- The universal card looks (grid, list, masonry, title-over-image, horizontal) now sit in a proper card: a surface background with a hairline border and soft shadow, the image seated flush into the card's corners, and a generous body padding so titles and meta no longer hug the image or the page background.
- The wide horizontal look uses at most two columns (one on narrow screens) instead of squeezing three thin cards side by side; list and showcase side cards got matching padding.

---

## [2.92.3] - 2026-09-02  ·  _Patch_
**Edge HTML caching is now opt-in, so saves are visible at once on every host**

### Fixed
- Hostinger's CDN (and similar edge caches) treated the s-maxage hint on HTML pages as a five-minute store that none of jekcms's purges could reach, so a saved customizer change, a new post or a menu edit kept showing the old page for up to five minutes. HTML responses no longer advertise an edge lifetime by default - jekcms's own page cache still keeps pages fast - and hosts with a working purge integration can turn edge caching back on with a single constant (JEK_EDGE_HTML_TTL).

---

## [2.92.2] - 2026-09-02  ·  _Patch_
**Changes show up immediately on LiteSpeed hosting**

### Fixed
- On LiteSpeed servers (most shared hosting, Hostinger included) the built-in server cache kept every HTML page for five minutes after any change, so a customizer save, a new post or a menu edit stayed invisible until the timer ran out - a switched card look on the homepage kept showing the old design. jekcms now tells LiteSpeed not to store its HTML (jekcms keeps its own page cache and clears it on every change), and admin saves also send a purge so anything already stored is dropped at once.

---

## [2.92.1] - 2026-09-02  ·  _Patch_
**Cleaner section settings panel with a live card-look preview**

### Improved
- The gear panel under each homepage section was re-laid out: every label now sits above its control at full width (no more clipped 'Card lo…' labels), the card-look picker shows a live miniature of the chosen look - grid, list, masonry, title-over-image, wide horizontal or the theme's own design - that updates the moment you change the selection, and settings the theme design does not read stay hidden until a universal look is chosen.
- The layout editor no longer squeezes into a 300-pixel column on laptop screens: the mini page preview now appears only on very wide displays, and section rows wrap their controls onto a second line when space is tight.

---

## [2.92.0] - 2026-09-02  ·  _Minor_
**Homepage section details: card look, title and count on every section, plus category picker with uploadable icons**

### Added
- Every post-list section on the homepage (latest, popular, recommended, opinion, videos) now offers a Card look setting on every theme: keep the theme design, or switch to grid, list, masonry, title-over-image or wide horizontal cards. The universal looks honour the Cards tab switches and add column count and a category filter; section title and post count are editable on every theme.
- Category band: pick exactly which categories to show and in what order, show a category icon or image in three sizes, and show post counts. Upload a square image per category under Admin → Categories (512×512 recommended); it is fitted into a fixed box whatever its source size, with the initial letter as fallback. On the travel theme, picking categories replaces the fixed continent map with category tiles.
- Section settings the theme's own design does not read (columns, category filter) stay hidden until a universal card look is chosen, so nothing looks like a dead switch.

### Fixed
- Several homepage sections ignored their title or count setting even though the customizer showed it: recommended blocks on travel, health and minimalist, and latest posts on pets and recipes now read them.

---

## [2.91.1] - 2026-09-02  ·  _Patch_
**Customizer saves now reach the CDN edge immediately**

### Fixed
- Saving, resetting, restoring or importing in the customizer cleared the local page cache but never told the CDN edge, so on sites behind Cloudflare the previous design kept being served for up to five minutes - a card template switched from Detailed to Clean still showed the author name and excerpt. Every customizer write now purges the edge as well (and sends a LiteSpeed purge header), so the new look is live on the very next visit.

---

## [2.91.0] - 2026-09-02  ·  _Minor_
**Post and archive extras: previous/next navigation, universal breadcrumbs, pagination styles and designed 404 pages on every theme**

### Added
- Previous / next post navigation on every theme: cards with thumbnails, a minimal line, or covers with the title over the image. Choose whether it follows the date order or stays inside the same category, and whether images show. It prints after sharing and before comments; a theme's own navigation is hidden once a universal design is chosen, and a Hide option removes it entirely.
- Universal breadcrumbs (Home › category › post) in four styles: chevron, slash, pill badges and small caps. Choosing a style hides the theme's own breadcrumb; with a post header design the trail prints inside the header, otherwise just above the theme's title.
- Pagination style for category, tag, author and search lists: pill buttons, outlined, bold square, or previous / next only - applied on top of the theme's pagination markup.
- 404 page designs under Customize → Advanced: Minimal, With search box, and Explore (search, most-read posts and category chips), each with an editable heading and description. The theme header and footer are kept; only the page body changes, and the theme's own 404 stays the default.

---

## [2.90.0] - 2026-09-02  ·  _Minor_
**Customizer Pro: version history with one-click restore, design packs, undo/redo and a seventy-font library**

### Added
- Version history: before every save the customizer captures the current state - all field settings plus the homepage, post and sidebar layouts - into a per-theme history of the last twenty-five saves. You can label a save, see who made it and when, and restore any earlier version in one click; the state you are leaving is captured first, so a restore can itself be undone.
- Design packs: Editorial, Magazine, Minimal and Bold apply a matching set in one click - heading and body fonts, card layout and hover, badge shape, section title style, sidebar design, button shape, post header style, share position, author box and reading extras - together with a fitting colour palette. Only fields your theme has are filled; nothing is stored until you save.
- Undo and redo inside the customizer: every change to a control is kept in an in-page history, reachable from the sidebar buttons or with Ctrl+Z and Ctrl+Shift+Z (Cmd on Mac). Text fields keep the browser's own undo.
- The font pickers now offer seventy Google Fonts across sans, serif, display, handwriting and monospace families, loaded on the site only when chosen.

### Fixed
- The dead-setting audit now skips fields that layout cards manage and seeds the fixture with every social link, which surfaced three real defects: the finance theme never printed the featured image on posts because it read the wrong array key; the lifestyle theme's header and footer social icons read an always-empty theme file instead of Settings → Social links; and the copyright suffix field on the recipes and travel themes was saved but never printed because the shared footer bar ignored it. All three are fixed.

---

## [2.89.0] - 2026-09-02  ·  _Minor_
**Homepage Studio: twelve universal sections on every theme, a layout-engine fix that had silently dropped sections, and a dead-setting sweep**

### Added
- Customize → Homepage now offers the full section set on every theme: latest posts (grid, list or masonry, with columns, category filter and paging), most read, category band (chips or tiles), category blocks, showcase (one lead + three), dual spotlight, newsletter band, call-to-action band, custom HTML block, headline strip, gallery strip and video row. Each section has its own heading, counts, columns, band style and category filter; sections are reordered, toggled and previewed live. Themes that ship their own design for a section keep it.

### Fixed
- The layout engine ran every section template in its own loop scope, so a template that assigned a variable named theme overwrote the engine's own - every section after it was dropped without an error. Sections now run in an isolated scope and one faulty section can no longer take the rest down. On the lifestyle theme this had disabled the homepage layout entirely.
- A new dead-setting audit changed every customizer field on every theme and compared the rendered pages: four travel options that no template read were removed, a date format switch on recipe cards that show no date is hidden, the excerpt-below-title switch is hidden on five themes whose header never printed it, and reading time now reaches all news cards when you turn it on.

---

## [2.88.2] - 2026-09-02  ·  _Patch_
**Sticky widgets that actually stick, one sidebar engine for every theme, and a sticky mode selector**

### Improved
- Customize → Sidebar gains a sticky mode: theme default plus sticky group, sticky group only, whole sidebar sticky, or nothing sticky. The per-widget default is now sticky only for the table of contents, so enabling widgets no longer turns the entire sidebar into a pinned block by surprise.

### Fixed
- Marking a widget (for example the table of contents) as sticky had no visible effect on most themes, and when it did, several sticky widgets overlapped each other while scrolling. every theme now share one sidebar renderer: from the first sticky widget on, the remaining widgets stay on screen together while the ones above scroll away; a group taller than the screen scrolls inside itself.
- Themes whose sidebar was designed as a screen-high box with inner scrolling clipped the studio widgets; that rule now steps aside whenever a sticky group is present.
- The customer sites running forked themes ignored the studio's widget rows and kept showing only their built-in table of contents; their sidebars now render the rows you enable.

---

## [2.88.0] - 2026-09-02  ·  _Minor_
**Sidebar Studio: sixteen widgets on every theme, page-by-page visibility, and six sidebar designs**

### Added
- Customize → Sidebar now offers the full widget set on every theme: search, about, author card, table of contents, recent posts, most read, trending, categories, tags, newsletter, social links, share, info box, image banner, call-to-action box and custom HTML. Each widget carries its own settings (headings, counts, thumbnails, look-back window, button label and link, sponsored banner, and more) and can be reordered, switched on or off and previewed live.
- Sidebar visibility per page family - homepage, post pages, category/tag/author/search pages and static pages - plus a per-widget rule that can also say 'everywhere except home'. Themes that never had a sidebar (starter, tech, entertainment post pages, travel's rail, recipes) gain one the moment you switch it on.
- Six sidebar designs - theme default, clean, boxed, cards, dark panel and centered rules - with width (narrow/normal/wide), left or right position, widget spacing and a whole-sidebar sticky mode. Everything is pure CSS applied only when chosen, so the theme default stays untouched.

### Improved
- A new release gate switches every theme to the studio's widgets, checks that they reach the post page and the homepage, that visibility rules hide them, that design rules land in the stylesheet, and that a reset restores the theme default.

---

## [2.87.0] - 2026-09-02  ·  _Minor_
**Reading experience controls, card layout variants, badge shapes, archive columns, a reading progress bar and a back-to-top button**

### Added
- Customize → Post gains reading controls on every theme: a drop cap on the first paragraph, left or justified text, three in-content link styles (underlined, brand color, highlight) and compact or relaxed paragraph spacing.
- A reading progress bar at the top of article pages and a back-to-top button (left or right corner), both in the brand color and both off by default.
- Customize → Cards gains a layout variant - title over the image, or horizontal with the image on the left - and a category badge shape (pill, rounded, square or text-only). Hero and featured cards keep the theme design.
- Customize → Layout gains the number of columns on category, tag, author and search lists (1–4), narrowing automatically on small screens, and Customize → Appearance gains a global button corner style (pill, rounded, square).

### Fixed
- The health and travel themes did not run the shared footer script hook, so custom footer scripts from Settings never reached those sites; the hook is now in place.

---

## [2.86.0] - 2026-09-02  ·  _Minor_
**Sidebar widget and title styles, and section heading styles across the homepage**

### Added
- Customize → Sidebar gains a widget box style (boxed, outlined or flat with dividers) and a widget title style (brand underline, uppercase rule, filled pill or centered rule) on the ten themes with a sidebar. One choice restyles every widget consistently.
- Customize → Homepage gains a section heading style - bold underline, centered with a short rule, spaced uppercase, or a filled label - applied to every section heading on the homepage and related-posts blocks of the twelve themes that print them.

### Improved
- These styles are pure CSS emitted only when chosen, so the theme default stays pixel-identical; a new release gate confirms the rule reaches the page and disappears when the choice is cleared, on every theme.

---

## [2.85.0] - 2026-09-02  ·  _Minor_
**Four post header designs on every theme: title over the image, centered, two-column, or minimal**

### Added
- Customize → Post opens with a header design selector on every theme. Pick the theme's own header, a full-width cover with the title over the image, a centered title with the image below, a two-column layout with the image beside the title, or a minimal header with no image. The category, excerpt, author and date switches from v2.82 apply to every design.

### Fixed
- On the tech theme, turning off the category badge also hid the ad slot at the top of the article; the two are now independent. The theme's own share box also steps aside when a shared share style or position is chosen.

---

## [2.84.0] - 2026-09-02  ·  _Minor_
**Post page freedom: share buttons where you want them, four comment designs, and three more author boxes**

### Added
- Customize → Post now controls where share buttons appear on every theme: above the content, below it, both, or as a floating side bar that becomes a bottom bar on phones. Themes that had no share buttons at all gain them with one selection.
- A comments design selector with four looks - classic avatar list, cards, chat bubbles and minimal rows - plus switches for avatars, newest-or-oldest order, form above or below the list, and the count in the heading. The shared block posts to the same moderation pipeline as before.
- Three more author box designs: a cover-strip card with social icons, a boxless byline row, and a dark spotlight panel.

### Improved
- A new release gate loads a real post on every theme and verifies that the chosen share position, comment design and author box actually reach the page, then confirms the theme default returns when the choice is cleared.

---

## [2.83.0] - 2026-09-02  ·  _Minor_
**A rotating homepage slider on every theme, card hover effects, and more editable section headings**

### Added
- Customize → Homepage → Hero now offers a rotating slider on every theme: choose the theme's own hero or the slider, then set the slide count (2–8), autoplay, slide duration in seconds, arrow buttons and dot indicators. Themes that already ship their own slider expose the same duration/autoplay/arrow switches on their native design.
- Customize → Cards gains a hover effect selector: lift with shadow, image zoom, both, or no motion - applied to every standard card across lists.
- Section headings on the health theme's Latest, Most Popular and Recommended blocks are now editable from the customizer, matching the other themes.

### Fixed
- The hero section's variant choice was locked on 13 themes, so the slider settings the layout engine already carried never reached the customizer. The lock is lifted and a new release gate drives the slider on every theme and measures slide count, arrows, dots and duration in the rendered page.

---

## [2.82.0] - 2026-09-01  ·  _Minor_
**Post header controls on every theme, card excerpts that always work, and complete social icons**

### Added
- The post page header is now yours to shape, on every theme: Customize → Post gains switches for the category badge, featured image, excerpt below the title, author row and date/reading-time line. Each theme only shows the switches its design actually has - and every one is verified on screen by the release-gate test.

### Fixed
- Turning card excerpts on now always shows them. Two silent failure modes were closed across themes: posts without a hand-written summary now derive one from the content (WordPress parity), and designs that restricted excerpts to only the large card now apply your explicit choice to every card.
- Pinterest, TikTok, X, Telegram and e-mail icons in the footer social row rendered as a question-mark glyph on some sites; the icon set now covers every supported platform.

---

## [2.81.1] - 2026-09-01  ·  _Patch_
**Header and footer styling restored on article pages, and a new Showcase author box with the author's latest posts**

### Improved
- The author box design lineup was reworked: the horizontal style is replaced by Showcase - a two-column box with the author's avatar, bio and a "View All Articles" button on the left, and their three latest posts with thumbnails on the right. Existing selections switch over automatically.

### Fixed
- On two themes, a performance optimization from late August loaded part of the stylesheet only on the homepage - but that file also carried the header and footer design, leaving article and archive pages with an unstyled header. The shared header/footer styles now live in their own always-loaded file, keeping the homepage speed gain without the breakage. A release-gate test now verifies the header is styled on every page type.

---

## [2.81.0] - 2026-09-01  ·  _Minor_
**Author box designs you can pick visually, and full sidebar control: position and per-widget page visibility**

### Added
- The author box under posts is now a design choice, on every theme. Customize → Post shows visual templates - Compass (horizontal card with socials), Card (centered), Banner (paneled with post count), Minimal (slim row) - as miniature mockups, the same picker language as the footer and menu designers. "Theme default" keeps each theme's own box untouched; picking a style previews instantly and applies on save. Verified on screen across every theme by a new release-gate test.
- Each sidebar widget can now say where it appears: all pages, home/archive only, or the post page only - set from the widget card's gear in Customize → Sidebar. Turn the trending list into a homepage-only widget and keep the table of contents just for articles.
- Sidebar position (left or right) is now available on more themes - crypto, entertainment, lifestyle and pets join the ones that already had it.

### Fixed
- A thin empty bar could appear under the settings search box in the customizer navigation; it no longer does.

---

## [2.80.1] - 2026-09-01  ·  _Patch_
**The active card template is now marked, and the preview jumps to what you are editing**

### Improved
- The Card Templates row now shows which template is active - derived from your current settings on page load, kept in sync as you tweak, and still marked after you save and return. Previously nothing was highlighted, which made a successful save look like it hadn't stuck.
- The live preview now follows your attention: change a card setting and it scrolls to the post cards; toggle the author box or another post-page block and it opens the article and scrolls to that block, briefly highlighting it.

---

## [2.80.0] - 2026-09-01  ·  _Minor_
**See every change live before saving, pick a card template visually, and a guarantee that saves actually show up**

### Added
- The customizer preview now shows everything, not just colors: flip a switch, hide the excerpt, reorder sections, change the category selection - the preview pane re-renders your real site with the unsaved draft within a second or two. The draft lives only in your admin session; visitors never see it and nothing is stored until you hit Save.
- The Cards section opens with visual templates - Detailed, Balanced, Clean, Minimal - shown as miniature card mockups, the same picker language as the footer and menu designers. One click sets the switches, the preview updates instantly, and you can still fine-tune every field below.

### Fixed
- Some card settings saved correctly but never showed on the site: certain homepage surfaces (featured cards, hero lists, magazine grids) drew their own markup and ignored the switches. Every card-rendering surface across every theme is now wired, and a new release-gate test drives a real browser flow on each theme - toggle off, save, and verify the element actually leaves the page - so this class of bug cannot ship again.
- The category picker on some themes saved your selection but kept showing the default categories; those sections now honor the selection, in the order you picked.

---

## [2.79.1] - 2026-09-01  ·  _Patch_
**Customized themes get the full customizer too**

### Improved
- A theme that has been customized at the file level (a child or forked theme) no longer loses the customizer's newer sections. With one line in theme.json (customizer.extend_default), such a theme keeps the universal Colors, Typography and Layout controls and adds its own tabs on top - Cards, share styles, presets and search all included. Sites running heavily customized themes previously saw only a minimal set of options.

---

## [2.79.0] - 2026-09-01  ·  _Minor_
**Search your settings, one-click color presets, per-field reset, and typography & width controls**

### Added
- The customizer now has a search box. Type "badge", "font" or "sidebar" and jump straight to the setting - including layout section cards - with the matching field highlighted when you land on it.
- Color presets: the Colors section offers ready-made palettes generated from your theme's own brand colors - Ocean, Forest, Violet, Ember - with the hue relationships between fields preserved, so every preset stays as coherent as the original design. One click fills the fields; nothing is saved until you hit Save.
- Typography controls on every theme: body font size and line height, with a content-width slider for the site's main column. These emit nothing until you actually change them, so existing sites keep their exact look.
- Every color, slider and switch now carries a small reset arrow that returns just that field to the theme default - no more resetting the whole theme to fix one value.
- Ctrl+S (Cmd+S) saves from anywhere in the customizer, and leaving the page with unsaved changes now asks first.

---

## [2.78.0] - 2026-09-01  ·  _Minor_
**A fresh install now looks like the demo, share buttons get styles, and every section heading is yours to name**

### Added
- Share buttons on the post page now come in styles: keep the theme's own design, or switch to round chips, brand-colored circles, or minimal icons - one dropdown in Customize → Post. Available on six themes (news, minimalist, lifestyle, entertainment, trends, travel); the default stays exactly what the theme ships today.
- Renaming homepage section headings now works across every theme that prints one - "Latest Articles", "Editor's Picks", "Most Read" and friends can all carry your own wording, set from the section's gear menu.

### Improved
- What you see on a theme's demo site is now what a fresh install gives you. We compared every live demo's saved settings against the theme's factory defaults and folded the differences in: the crypto theme ships with its demo's heading font, the personal theme with its demo's palette and calmer sidebar, and the pets and finance themes with the accent colors their demos actually wear. A release-gate test now keeps demo and defaults from drifting apart again.

---

## [2.77.0] - 2026-09-01  ·  _Minor_
**Card controls on every theme, and a real category picker for the homepage**

### Added
- The Cards section introduced in the previous release now covers every theme. Each theme exposes exactly the options its card design supports - from the full set (badge, excerpt and its length, author, date, reading time, view count, date style, image ratio, corner radius) down to the focused set of image-led themes like travel - so every switch you see genuinely does something. Defaults still match each theme's current look.
- Choosing which categories appear on the homepage no longer means typing slugs into a text box. The category blocks section now lists your real categories as tappable chips - tick the ones you want, in the customizer, and they are saved in the same format as before, so existing setups keep working.

---

## [2.76.0] - 2026-09-01  ·  _Minor_
**The theme customizer, rebuilt: one clear layout, a new Cards section, and renamable section titles**

### Added
- A new Cards section controls the anatomy of your post cards: show or hide the category badge (and pick its position), turn the excerpt on or off and set its length, choose which meta appears - author, date, reading time, view count - switch between relative ("3 hours ago") and full dates, and set the image ratio and corner radius with live preview. It ships on four themes first (news, minimalist, tech, lifestyle); defaults match each theme's current look, so nothing changes until you change it.
- Homepage section headings are now yours to name. Open a section's gear menu in the layout card and type your own title - "Latest Stories" can become whatever fits your site; leave it empty to keep the theme's wording.

### Improved
- The customizer now looks and works like General Settings: a vertical navigation on the left, your options in the middle, and the save/preview rail on the right. Every one of the every theme now presents the same order - Homepage, Post, Sidebar, Cards, Colors, Fonts, Layout, Advanced - with theme-specific extras at the end. Colors and fonts each have their own section instead of hiding inside "Branding", a dot marks sections with unsaved changes, and old deep links to the previous tabs still land in the right place.

### Fixed
- Switches that rendered inside another tab (for example a theme's disclosure or trip-details options merged into the Post tab) could not actually be changed - flipping them did nothing after save, because the form marked them under the wrong tab name. They now save correctly.

---

## [2.75.10] - 2026-08-31  ·  _Patch_
**A real author page, cleaner post cards, and a calmer "how this was made" box**

### Fixed
- The refund policy page laid its "term: explanation" points out as boxed rows, and the term column landed at a different width in every row - one wrapped over three lines, the next fitted on one. It now reads as a normal list with the term in bold, so every point lines up. The partner terms page shared those same class names but shipped no styling at all, and the styling that did exist was written for dark mode only, so on the site's default light theme the bullets and panels were invisible. All of it now lives in the site stylesheet and follows the light and dark palettes.
- The author page finally shows the author: their photo, name, bio, links and a real article count, in one card at the top of the page. Two themes (entertainment, tech) previously showed only a generic person icon, and on one of them the count was the whole site's post total rather than that author's. The header now comes from a single shared component, so every theme gets the same correct page.
- Category, tag, author and search listings no longer blow one card up to double size in the narrow column beside the sidebar - every card in a listing is the same size.
- Post cards on the entertainment theme were uneven and cluttered: cards in the same row ended at different heights, the author block sat at the bottom as a large square avatar, and the category badge could drift below the image. Cards now share one anatomy - image with the badge on its top-left corner, title, and a single meta line pinned to the bottom with a small round author avatar, the date and the counters.
- The featured card stretched its neighbour into a tall, mostly empty card. It now spans two rows as well, so two normal cards stack beside it and no card is left with a hole in it.
- The "How this content was made" box no longer draws a coloured bar down its left edge; it is now a single even outline in the theme's accent colour with the information icon carrying the emphasis.
- Posts could be unreadable in dark mode: text pasted from another page brings its own colour with it, so a paragraph saved as black stayed black on the dark background. Pasted black (and pasted white) text now follows the theme's own colour, while colours you chose on purpose are kept.

---

## [2.75.9] - 2026-08-31  ·  _Patch_
**Theme switches no longer turn themselves off; reaction cards and headline badges fixed**

### Fixed
- Post-page switches (reaction cards, star rating, share bar) could silently turn themselves off after saving the customizer: a switch that wasn't part of the submitted form was treated as "off". Saving now only changes the switches that were actually on screen, so features can no longer disappear on their own. If your emoji reaction cards vanished, they come back with this update.
- Some sites rendered two reaction bars on a post - a leftover theme bar plus the built-in one. Themes now declare their own bar so the built-in one steps aside.
- Headline cards showed generic labels ("HOT NOW", "VIRAL", "EXCLUSIVE") instead of the post's category. They now show the real category name in its own colour and link to that category.

---

## [2.75.8] - 2026-08-31  ·  _Patch_
**Homepage, card and sidebar fixes across all themes**

### Fixed
- Post cards lost their title, date and meta as soon as the post had a featured image - the image escaped its frame and pushed the text out of the card. Cards now keep a fixed 16:10 image frame whether or not there is an image.
- The homepage headline grid always had one empty slot: it reserves five cards but only four were fetched. It now fills all five, falling back to the newest posts when there aren't enough popular ones - so the grid is never patchy on a new site.
- Homepage category blocks only ever showed the alphabetically first categories, so sites with many categories saw the same two blocks no matter how much they published. Blocks (and the fallback menu on some themes) now pick categories that actually have posts, most recently updated first.
- Turning every sidebar widget off did nothing: an internal fallback switched them all back on. Your selection is now final - an empty sidebar stays empty. Fixed on six themes.
- The "How this content was made" box looked like a grey block pasted onto the page: it borrowed the theme's serif heading font and letter-spaced capitals. It now follows the theme palette with an accent bar, an icon and a readable label - on every theme.
- Share buttons under posts were washed out and hard to read; they now sit on a neutral surface with full-contrast icons and fill with the network's colour on hover.
- Very tall featured images no longer stretch the post page out of shape, and the editor now suggests the right size (1200 × 675).
- The old Twitter bird was replaced with the X logo everywhere it still appeared, including the footer builder's icon set.

---

## [2.75.7] - 2026-08-31  ·  _Patch_
**Layout saves no longer overwrite each other**

### Fixed
- Saving the customizer stores the layout of every page (homepage, post page, sidebar…) in one go - and those writes were silently overwriting each other, so homepage section changes (turning the hero or category band off) were lost and the switches snapped back on. Each save now builds on the previous one within the same request; section toggles finally stick everywhere.

---

## [2.75.6] - 2026-08-31  ·  _Patch_
**Two new layout section types**

### Added
- The layout engine's section dictionary gained two generic types that any theme (including customized forks) can adopt: "Dual Spotlight" - two wide image cards side by side - and "All Posts" - a paginated full-archive grid with a posts-per-page setting.

---

## [2.75.5] - 2026-08-31  ·  _Patch_
**Section toggles that always work, missing customizer tabs, footer icon outlines**

### Fixed
- Homepage and post-page section toggles (hero, category band, widgets…) are now real form controls: they save correctly even if a browser extension, an old browser or a script error breaks the page's JavaScript. Previously the layout travelled only through a script-filled hidden field, so a broken script made the save silently skip and toggles snapped back on.
- Themes that support layout sections but don't declare a matching customizer tab now get that tab automatically - for example the Sidebar tab appears on themes that were missing it, so widget stacks can be reordered and toggled everywhere.
- Footer Builder social icons rendered as solid blobs: a stylesheet rule filled the outline-style icon set. Icons now keep their stroke outlines in both light and dark mode.

---

## [2.75.4] - 2026-08-31  ·  _Patch_
**Media uploads with broken ICC profiles, footer social selection**

### Fixed
- PNG images exported from Photoshop or Canva with a broken ICC color profile (the classic "iCCP: known incorrect sRGB profile" warning) failed to upload to the Media Library. These images are perfectly loadable - harmless decoder warnings are now tolerated during image processing and the upload completes normally.
- In the Footer Builder, toggling social networks on or off did not stick: a script error silently swallowed checkbox changes, so the previous selection came back after saving. Selections now save exactly as chosen.

---

## [2.75.3] - 2026-08-31  ·  _Patch_
**Self-healing after updates on shared hosting**

### Fixed
- On some shared hosting stacks (notably LiteSpeed with aggressive OPcache settings) a core update could leave the server serving stale compiled code, breaking the site with a 500 error until PHP was restarted. The updater now invalidates the compiled-code cache file by file right after copying - before migrations run - and a new early watchdog detects this exact failure on any later request, clears the cache itself and auto-refreshes the visitor's page within seconds. No manual PHP restart needed anymore.

---

## [2.75.2] - 2026-08-31  ·  _Patch_
**Customizer save reliability fixes**

### Improved
- Tracking ID fields (GA4, Google Tag Manager, AdSense, Facebook Pixel) now accept a pasted full snippet: the ID is extracted automatically on save, so analytics starts working even if you paste the whole code block.

### Fixed
- Saving from Appearance → Customize no longer erases your Footer Builder configuration. The two screens stored data under the same key, so every customizer save silently reset the footer to the theme default.
- Homepage section toggles (hero, category band, etc.) now survive strict hosting firewalls: the layout payload is sent in an envelope some shared-hosting WAFs used to strip, which made the toggle snap back to "on" after saving.
- Saving the customizer or the Footer Builder now also refreshes the full-page cache, so visual changes appear on the site immediately.
- Media Library uploads now show the actual reason when a file fails, instead of a bare error mark - including server-side blocks and configuration limits.

---

## [2.75.1] - 2026-08-30  ·  _Patch_
**Paid licenses can remove the footer credit**

### Added
- "Powered by jekcms" is now optional on paid licenses: a new switch under Settings → General → Branding removes the credit line from your site footer. The copyright line and legal links stay untouched. On the free edition the switch stays locked and the credit remains - removing it is a paid-license benefit.

### Improved
- Saving settings now also refreshes the full-page cache, so site-wide changes (branding, footer, reading options) appear immediately instead of waiting for the cache to expire.

---

## [2.75.0] - 2026-08-29  ·  _Minor_
**Layout engine phase 4: live preview and per-device sections**

### Added
- Live layout preview: a new button next to every section group in the theme customizer opens your real site in a preview window and applies your unsaved changes to it as you work - reorder a section or flip a toggle and the preview refreshes by itself. Desktop, tablet and mobile width buttons are built in. Drafts live only in your admin session: visitors keep seeing the saved layout until you press Save, and the preview never enters the page cache.
- Per-device section visibility: every layout section can now be shown on all devices, desktop only, or mobile only - a heavy hero for desktop, a compact strip for phones. Hiding is pure CSS media query, so nothing shifts on the devices where the section does show, and the section cards wear a small badge so you always see which ones are device-limited.

---

## [2.74.1] - 2026-08-29  ·  _Patch_
**Audit follow-up: social queue repairs its own schema**

### Fixed
- Social auto-posting on installations carrying the old queue layout no longer loses the remote post ID and publish timestamps: when the queue table lacks the newer columns, the publisher now adds them on the spot and retries, instead of logging a database error on every publish. Posts were always delivered - what was lost was the permalink back to them; that record is now kept.

---

## [2.74.0] - 2026-08-29  ·  _Minor_
**Editorial approval flow: pending → review → approve**

### Added
- Optional editorial approval for multi-author sites: turn on "Author posts require editor approval" in Settings and authors can no longer publish or schedule directly - their save honestly lands as "Pending review", and editors or admins approve it with one click ("Approve & Publish" / "Send back to draft") right from the Posts list. Every approval records who approved and when in the post's audit trail, editing an already-live post never unpublishes it, and automated pipelines keep their own quality gate. Off by default - single-author sites notice nothing.

---

## [2.73.0] - 2026-08-29  ·  _Minor_
**Media folders: organize the library without touching URLs**

### Added
- Media library folders: create, rename and delete folders from a new folder bar above the grid, filter the library by folder (including an "Unfiled" view with live counts), move files in bulk via the bulk-actions menu or one by one from the file's detail page, and have new uploads land in whichever folder is open. Deleting a folder never deletes its files - they simply return to Unfiled - and moving files never changes their URLs, so nothing published breaks. Existing installations pick up the schema automatically; no migration step needed.

---

## [2.72.3] - 2026-08-29  ·  _Patch_
**Documentation: migrating from Ghost, Substack, Medium and Blogger**

### Added
- New documentation page "Migrating from Ghost, Substack, Medium & Blogger" (in English and Turkish): which export file each platform gives you, exactly what each importer carries across - publish states, dates, tags, paid/member visibility, image localization - and, just as importantly, what does not come across (comments, authors, subscriber lists) plus how to handle redirects afterwards. The offline documentation bundled with the installation package includes it too.

---

## [2.72.2] - 2026-08-29  ·  _Patch_
**Audit follow-up: quieter logs and a cache race fix**

### Improved
- Error logs got quieter and more trustworthy: the contact-form's schema self-repair no longer probes by triggering database errors (it now checks columns directly), and deleting an already-deleted cache entry no longer logs a warning when two requests race. Version stamps across managed copies are also kept in sync automatically.

---

## [2.72.1] - 2026-08-29  ·  _Patch_
**Audit hardening: recipe filters, reaction schema, webhook brakes**

### Improved
- Membership payment bridge (released earlier today) hardened after an adversarial pass: unverified webhook requests can no longer grow the database or log files (flood brake), the delivery log rotates itself, and Stripe checkouts completed with a free trial or a 100% discount now correctly open Premium.

### Fixed
- Recipes theme: the archive's time and difficulty filters (and the "quickest" sort) now actually work - they queried post columns that never existed, so every filtered visit logged a database error and returned nothing. Filters now read the Recipe plugin's real data.
- Post reactions: installations carrying the old reaction table layout repair themselves on first use - previously every post view on such a site logged a database error and reaction counts stayed frozen. Existing reactions are preserved during the repair.
- Recipes theme: posts without recipe data no longer show invented "15 min prep · 30 min cook · 4 servings · easy" badges - the badges now read the Recipe plugin's real values and simply stay hidden when there are none.

---

## [2.72.0] - 2026-08-29  ·  _Minor_
**Membership payment bridge: automatic Premium via Stripe / Lemon Squeezy webhooks**

### Added
- Paid memberships no longer need manual bookkeeping: connect your own Stripe or Lemon Squeezy account's webhook to your site and members are marked Premium the moment their payment completes - and downgraded automatically on full refunds and subscription expiry. Matching uses the member's registration e-mail, and the provider's customer reference is remembered so subscription-end events match even when they carry no e-mail.
- Set-up lives in Settings under the membership section: paste the signing secret, copy the ready-made webhook address, and watch the "last webhook" line confirm deliveries. Secrets are stored encrypted, never echoed back into the form, and every notification is verified against its signature - unsigned or tampered requests are rejected. Money still flows entirely through your own provider account: jekcms never sees card data.

---

## [2.71.0] - 2026-08-29  ·  _Minor_
**Migrate from Medium and Blogger + new Security & Trust pages**

### Added
- Migrate from Medium: upload the ZIP from Medium's "Download your information" as-is and your stories arrive with their full body, subtitle (kept as the excerpt), publish date and URL slug - drafts stay drafts, and re-running the import safely skips what is already there. With image localization on, Medium-hosted images are pulled into your media library and converted to AVIF/WebP.
- Migrate from Blogger: upload the XML backup from Blogger's "Back up content" (a Google Takeout ZIP works too) and posts, pages and drafts import with their labels mapped to tags, publish dates and URL slugs preserved. Settings and comment entries in the backup are recognized and left out instead of turning into broken posts.
- jekcms.com now has a Security page listing the concrete protections in the product - two-factor sign-in, Argon2id password hashing, encrypted stored secrets, signed webhooks, update integrity checks - plus a responsible-disclosure channel, and a Trust Center explaining data ownership, the perpetual license model and our honesty principles. Both pages exist in English and Turkish.

### Improved
- The API reference now documents all five outgoing webhook events - new-comment and new-member notifications had shipped earlier but were missing from the docs, so integrations could not discover them.

---

## [2.70.3] - 2026-08-28  ·  _Patch_
**SEO core: multilingual sitemap discovery + consistency fixes**

### Added
- Multilingual sites are now fully discoverable: the posts sitemap lists published posts in EVERY public language (previously only the site language, which left translated posts - and any post in another language without a pair - invisible to crawlers), and translation pairs are announced with xhtml:link hreflang alternates including x-default, the format Google recommends.

### Fixed
- Category and tag sitemap entries no longer count future-dated scheduled-style posts: that mismatch could announce an archive in the sitemap while the page itself said noindex (a "submitted but noindex" contradiction in Search Console) and could even emit a future lastmod date.
- A parent category whose posts all live in child categories is now announced in the sitemap index consistently with the category sitemap itself.
- Posts embedding YouTube via iframe embed URLs now get VideoObject structured data on the page, matching what the video sitemap already announced.
- /feed.xml and /rss.xml now 301-redirect to the canonical /feed instead of serving duplicate copies of the feed.
- The installer's sample welcome post is now marked noindex - identical text across thousands of installs should not enter search indexes, and deleting it leaves no index residue.

---

## [2.70.2] - 2026-08-28  ·  _Patch_
**First-install experience polish + plugin management fix**

### Added
- New sites start friendlier: the installer now localizes the default category to your site language (Genel/General instead of "Uncategorized") and seeds an editable welcome post with first-step tips - so the homepage is alive from minute one instead of empty. WordPress migrations remove the sample post automatically once real content arrives.
- /rss now 301-redirects to the canonical /feed, so readers and tools typing the WordPress-style address no longer hit a 404.

### Fixed
- Activating or deactivating a plugin from the admin panel works again: a token-name mismatch introduced by an earlier security hardening made every plugin toggle fail with "Invalid security token" on fresh installs. The page now validates the token explicitly, and the shared helper accepts both token field names so the same class of mismatch cannot recur.

---

## [2.70.1] - 2026-08-28  ·  _Patch_
**Ad A/B, RUM and Critical CSS: measurement accuracy and hardening**

### Fixed
- Ad A/B click counting is now much more accurate: starting a scroll gesture on an ad box no longer registers as a click on touch devices, switching tabs while hovering an ad is no longer mistaken for an ad click, and an empty ad container (ad blocker or unfilled ad) no longer counts as an impression - so CTR comparisons between variants reflect real behavior.
- The Ad A/B panel no longer shows "Test ACTIVE" when the ad slot itself is disabled (which silently produced zero data); it now shows a clear "slot disabled" warning. Variant changes also flush the full-page cache immediately, so old variants stop being served the moment you edit the test.
- RUM now records a perfect CLS score of 0 correctly. Previously only visits with some layout shift were counted, which made the CLS p75 look worse than reality; browsers without layout-shift support are recorded as "no data" instead of a fake perfect score.
- Posts whose slug merely starts with "ara", "api" or "admin" (e.g. /araba-bakimi, /api-design) are no longer misclassified in RUM page types or silently excluded from analytics collection.
- Critical CSS extraction keeps more valid selectors: :is()/:not() lists with commas, escaped class names and non-ASCII class names are no longer dropped (which could cause a brief unstyled flash), a stylesheet link inside an HTML comment can no longer confuse the transform, and a single unusually small page can no longer permanently disable critical CSS for the whole site.

---

## [2.70.0] - 2026-08-28  ·  _Minor_
**Critical CSS: inline above-the-fold styles with async theme stylesheets**

### Added
- Pages now render faster: the CSS needed for the visible part of the page is inlined into the document head, and the theme's full stylesheets load asynchronously in the background (with a no-JavaScript fallback). This removes render-blocking CSS from the critical path and improves LCP and FCP.
- The critical subset is generated automatically per theme from your site's real pages - no configuration, no theme edits, and it refreshes itself whenever the theme's CSS changes. Works on every theme.
- Built-in safety rails: if the generated subset looks too small or too large, the page is served exactly as before; original stylesheet links are kept in a noscript fallback; and the feature can be switched off from the Performance panel (the RUM p75 numbers there will show you the effect).

---

## [2.69.0] - 2026-08-27  ·  _Minor_
**Performance (RUM): real-visitor Core Web Vitals panel**

### Added
- A new Performance panel shows how fast your site really is for visitors: LCP, CLS, INP, FCP and TTFB are collected from real page views and reported as 75th-percentile values - the same method Google uses for Core Web Vitals - overall, by device, by page type, and as a "slowest pages" list that tells you exactly where optimization pays off.
- The collector is a tiny inline script (no external CDN, no cookies) that sends a single measurement as the visitor leaves the page. It respects Do Not Track, skips logged-in users and bots, and works on every theme.
- Privacy-first by design: only the page path, the metric values and a coarse device class are stored - no IP address, no session, no fingerprint. Collection can be switched off in the panel, and the switch is enforced on the server, not just in the page.
- Data is kept for 90 days and old rows are cleaned up automatically.

---

## [2.68.0] - 2026-08-27  ·  _Minor_
**Ad A/B testing: placement and size variants with impression/click measurement**

### Added
- Ad slots can now run A/B tests: define two or more code variants (different sizes, formats or layouts) for any slot under Ads → Ad A/B Testing, with per-variant traffic weights. Each visitor gets a sticky, cookieless variant assignment, so the same person always sees the same variant.
- Impressions (counted when the ad is at least half visible) and clicks are now measured per variant, with bots filtered out. The panel shows 30-day impressions, clicks and CTR per variant, plus an estimated revenue column driven by a manually entered RPM.
- The variant is chosen in the browser, so full-page caching keeps working at full speed - the cached HTML is identical for every visitor and no cache page needs to be bypassed for the test.
- A lightweight standalone beacon endpoint records the events: it accepts only same-site requests, validates that the reported variant belongs to the reported slot, rate-limits per visitor, and stores only a salted daily hash - never the raw IP address.

---

## [2.67.1] - 2026-08-27  ·  _Patch_
**Link health checker: SSRF hardening**

### Security
- The outbound link-health checker (used by SEO and affiliate link monitoring) now validates the FINAL connection address, not just the originally saved URL: if a link redirects or its DNS resolves to an internal or cloud-metadata address (localhost, 127.x, 169.254.169.254, private ranges, IPv6 loopback/ULA), the probe reports it as unverifiable instead of revealing the internal service's status. This closes a server-side request forgery (SSRF) avenue where a crafted redirect could have been used to probe internal infrastructure.
- Literal IPv6 URLs (e.g. http://[::1]/) are now correctly recognized and blocked by the safety gate.

---

## [2.67.0] - 2026-08-27  ·  _Patch_
**Affiliate + Search Console Insights: reliability hardening**

### Fixed
- Search Console Insights no longer shows misleading trends when Google's API partially fails: if any part of a scheduled fetch errors out, the previous snapshot is kept and a retry is scheduled, instead of rebuilding the panel from incomplete data (which could have made every page look like it was rising or falling).
- Insights comparison windows are now exact 28-day / previous-28-day ranges (ending yesterday, since today's data is always incomplete), so the totals and the per-page changes always agree.
- Scheduled Search Console fetches now backfill any gap since the last successful run and are protected against overlapping runs, so a slow day or a missed cron no longer leaves holes in the daily trend.
- Affiliate links keep working when a link is paused: a paused link's existing in-content links and /go/ clicks still resolve (pausing only removes it from new auto-cloaking) - previously a paused link 404'd and its [aff] shortcode vanished from the post.
- An [aff] shortcode with a slug that no longer exists now preserves your custom anchor text as plain words instead of deleting it from the sentence.
- Affiliate targets are validated harder on save: over-length URLs (which MySQL would silently truncate) and links that point back at your own /go/ cloak (a redirect loop) are now rejected with a clear error.

### Security
- Hardened the affiliate link-health monitor against SSRF: a target pointing at an internal or cloud-metadata address (localhost, 169.254.169.254, private ranges) is no longer added to server-side health probing.

---

## [2.66.99] - 2026-08-27  ·  _Patch_
**Affiliate + Search Console Insights: polish and fixes**

### Improved
- Small polish: the Search Console Insights "new" badge is now localized for English sites, the affiliate panel and schema check are lighter (one fewer query per request), and a couple of dead code paths were removed.

### Fixed
- Affiliate cloak links now use only temporary redirects (302/307): a permanent 301 could be cached indefinitely by browsers and CDNs, which would stop counting clicks and prevent you from repointing a link - the two things the feature is for. Any existing 301 link is served as 302 from now on.
- Affiliate targets containing control characters (a pasted URL with hidden line breaks) are now rejected on save instead of producing a broken, destination-less redirect.
- Auto-cloak matching now lowercases only the host, not the path - case-sensitive affiliate paths (e.g. Amazon product IDs) can no longer collide and cloak a link to the wrong destination.

---

## [2.66.98] - 2026-08-27  ·  _Minor_
**Affiliate Links: a new revenue channel**

### Added
- New "Affiliate Links" plugin to manage affiliate and outbound links in one place - a new revenue channel alongside ads. Each link gets a clean cloaked URL (yoursite.com/go/slug) that records the click server-side (bot-filtered, privacy-safe: no raw IP stored) and redirects to the target, so you can rename, disable or repoint a link without touching any post.
- Automatic SEO safety: a content filter adds rel="sponsored nofollow noopener" to affiliate links (Google requires "sponsored" for paid links, and the wrong markup can cost you rankings) and can auto-nofollow all other outbound links. It can also auto-cloak any raw link in your content whose destination you've registered - existing posts are covered without editing them.
- Drop a tracked link anywhere with [aff slug] (uses the link's name as anchor) or [aff slug]custom text[/aff]. Code blocks are left untouched.
- A dashboard shows clicks per link (human vs bot separated), a 30-day click trend, and link status. Dead affiliate targets surface in the existing SEO → Broken Links checker, so you catch expired offers before they cost you.

---

## [2.66.97] - 2026-08-27  ·  _Minor_
**Search Console Insights: data-driven SEO**

### Added
- New "Insights" tab in Google Console that turns your real Search Console history into an action list - no more guessing which post to update. It keeps a daily history (previously the panel only showed a live snapshot) and every day highlights: Declining pages (clicks dropped ≥30% - top refresh priority), Striking-distance keywords (ranking 8–20 with high impressions - a small push lands them on page one), Keyword cannibalization (multiple pages competing for the same query), and Rising pages (what's working - make more like them).
- Each page row links straight to the post editor, so you go from "this is declining" to editing it in one click.
- The history is fetched automatically once a day in the background; a "Fetch now" button pulls it on demand. Insights keep showing even if the Google connection later expires (your history stays valuable), with a clear "reconnect to keep updating" notice.
- Built entirely on the existing Google connection - no new setup, no extra permissions. Reuses the same one-click OAuth and encrypted token storage.

---

## [2.66.96] - 2026-08-26  ·  _Patch_
**Advanced SEO: second deep pass (contracts + content-torture)**

### Improved
- On installs without the Advanced SEO plugin (or with it disabled), the SEO Overview page now shows a "More SEO tools" strip linking Heading Fixer, Auto Internal Links, Featured Images, Orphan Content, Year Updater, Slug Repair and the redirect manager - previously those shipped but were unreachable.
- The auto-linker progress log is now fully bilingual for English admins.
- The two SEO score engines (editor dial vs SEO panel) now use the same title/description length thresholds, so a post no longer shows two different scores in the two places.
- Meta text truncation is multibyte-safe (an em-dash at the cut boundary can no longer produce a broken character), and the AI image generator now stores featured images as an uploads-relative path so size variants and AVIF/WebP negotiation work and no dev URL leaks into social cards or the sitemap.
- The auto-link ledger is no longer age-pruned, so posts linked months ago don't revert to "orphan" and get a duplicate link.

### Fixed
- The editor's "Canonical URL", "OG Title/Description" and "Twitter Title/Description" fields now actually take effect on the live page - they were saved and shown in the admin preview but no theme ever emitted them, so republished/syndicated posts could not point search engines at the original source and social cards ignored your custom titles.
- Auto-generated focus keywords are Turkish-correct: a title containing İ (İstanbul, İş…) no longer produces a keyword with an invisible combining character that failed the analyzer's own "keyword in title" check and silently cost score points.
- The image alt-text fixer no longer corrupts alt values containing a dollar sign (deal/price titles) and no longer stamps the wrong description onto a different image whose filename ends with the same name ("a.jpg" vs "data-a.jpg"); it also stops mistaking a "data-alt" attribute for a real alt.
- Heading Fixer and Content Optimizer now leave headings inside HTML comments and code samples untouched, so a commented-out heading can no longer skew the fix and code examples are never rewritten.
- Renaming a post's slug and then renaming it back no longer creates an infinite redirect loop that made the post unreachable (the same loop-hygiene the year tool already had is now in the core rename path and slug-repair tool).
- SEO CSV import now maps columns by their header names instead of fixed positions, so a file built from the on-screen help no longer writes values into the wrong fields; it enforces the character limits, only touches non-empty cells (an empty cell no longer erases an existing value), validates robots/schema values, recomputes the score, and reports per-row errors.
- SEO Health Check no longer hides real "missing core file" errors as "could not be measured" when the site can't reach itself, and it no longer pulls the entire post corpus into memory when scanning for numbered lists.
- Redirect targets keep their query string, and a legacy protocol-relative redirect can no longer become an open redirect on the marketing site.
- SERP Identity Check reads values containing an apostrophe correctly ("Maggie's Kitchen" no longer reports a false mismatch).

---

## [2.66.95] - 2026-08-26  ·  _Patch_
**Advanced SEO panel: deep audit of all 16 tools**

### Improved
- SEO Health Check is faster and more honest: on hosts where the site cannot reach itself it stops after one connection attempt instead of blocking for a minute, marks the affected checks as "could not be measured" instead of inventing phantom schema errors, and category/author/content-quality counts now use the same visibility rules as the real sitemap.
- SERP Identity Check never certifies "clean" when the live chain could not be measured, failing checks now show the expected-vs-actual values, and its HTML parsing tolerates attribute order and single quotes (fewer false alarms with custom themes).
- Generated image alt text is Turkish-aware (İstanbul stays İstanbul), media-library fallbacks no longer keep the file extension, and the alt fixer no longer produces a duplicate alt attribute when the image tag lists alt before src.
- The SEO tools' heavy statistics scans now run only on the tabs that display them, making the other tabs noticeably faster on large sites.

### Fixed
- Heading Fixer no longer flattens sub-headings: content starting at H3 keeps its H4/H5 structure when shifted up (previously every heading could end up as H2, which also broke theme-generated tables of contents).
- "Send All Posts to IndexNow" now submits only publicly visible, indexable posts - member-only, private and noindex posts are excluded from the batch and from the counter.
- The single-post "Fix" button on the Content SEO tab now fills only the missing meta fields, matching "Fix All" - a hand-written meta title is no longer replaced when only the description was missing.
- The inline meta editor caps titles and descriptions at the real database budget (70/160 characters), so very long entries save cleanly instead of failing with a generic error.
- "Ping Sitemap" reports the real result: the retired Google/Bing ping endpoints no longer produce a false green success - the button now submits the sitemap via IndexNow and shows what actually happened.
- Slug Repair keeps its promise: repaired slugs now create automatic 301 redirects, only genuinely broken slugs are touched by default (hand-tuned slugs stay), and a new opt-in mode regenerates everything from titles when you really want that.
- Year Updater now also updates the SEO title used in Google results (previously only the on-page heading changed while the search snippet kept the old year), and running it back and forth can no longer create redirect loops.
- Redirect manager refuses rules that would loop (A→B while B→A exists, or a redirect pointing at itself via the full site URL) - these previously took the page down with an endless redirect.
- The "fix old URLs" scanner and fixer now share one pattern list built from your own site address, so the banner count and the actual fix always agree (the fixer previously used a stale fixed list and fixed nothing on most sites).
- Batch scans (strip links, fix URLs) use cursor paging so a row the transform cannot change no longer makes the progress loop run forever.
- Auto-linker and Orphan Content now handle Turkish İ/ı correctly - titles containing İ (İstanbul, İş...) can finally receive automatic internal links - and only publicly visible posts are suggested or linked.
- Content Optimizer preserves code blocks: cleanup no longer collapses indentation inside pre/code samples, keeps intentionally empty anchor/placeholder elements, and "reset" no longer deletes the content backups that make revert possible.
- Several admin listing screens in the SEO tools now escape post titles and scan results before rendering, and a few tool endpoints that write content are now administrator-only.

---

## [2.66.94] - 2026-08-26  ·  _Patch_
**Post SEO analyzer: accuracy fixes and new checks**

### Improved
- Two new writing checks in the SEO analyzer: a transition-word check (are your sentences connected for flow?) and a long-section check (a stretch of 300+ words with no subheading is now suggested for a subheading) - both work in Turkish and English.

### Fixed
- The live SEO score now judges the title by its full rendered length (your title plus the " | Site Name" the theme adds), so a title that looked fine but gets cut off in Google is now flagged - and the SERP preview's length number matches what is actually shown.
- Internal vs external link counting is corrected: a protocol-relative link to another site ("//example.com/…") is no longer miscounted as an internal link.

---

## [2.66.93] - 2026-08-26  ·  _Patch_
**Migration/import and support module hardening**

### Improved
- The WordPress migrator plugin (for exporting a WordPress site) now writes its export into a private, per-run randomized folder and deletes the intermediate data files right after packaging, so an export can't be pulled from a predictable URL on servers where directory rules aren't enforced.

### Fixed
- Imported content from every WordPress path (CSV, package and REST) now passes through the same content-cleaning step the editor uses, so a hand-edited export or a compromised source site can no longer smuggle active markup into your published posts.
- The REST and wizard migration tools are now administrator-only (they create posts and users and fetch remote content), and the wizard's per-post import step now requires a valid security token - matching the rest of the admin panel.
- Imported posts with an unknown status now land as drafts (in the review queue) instead of going straight live.
- Support ticket attachments can be downloaded again - the download link pointed at a page that did not exist, so staff could attach files but never open them; downloads are now served admin-only through a path-checked handler.
- Support ticket status and priority updates are validated against the allowed set, and the average-resolution-time metric now uses the real resolved/closed timestamps.

---

## [2.66.92] - 2026-08-26  ·  _Patch_
**SEO plugins audit: social, distribution, Google, recipe**

### Improved
- Hardening across the SEO surface: social share links now use the canonical URL (so shared and syndicated links never point at a redirect), recipe structured-data text fields are stripped to plain text as Google expects, the browser-push subscribe endpoint is restricted to real push services (SSRF hardening) with a proper per-IP rate limit, and shipped recipe/quiz scripts and push fallback text no longer leak Turkish onto English sites.

### Fixed
- Auto-publishing to social networks no longer broadcasts private, members-only, paid or password-protected posts - only fully public posts are shared, and a gated post's social description can never fall back to its full body (which also protected the Dev.to/Hashnode full-body syndication).
- The Google panel's GA4 / Tag Manager / AdSense settings actually take effect now - they were wired to a hook the themes never call, so enabling analytics in that panel injected nothing. They now flow through the site's single, consent-aware analytics injector, so there is one tag set (no double-counting) and cookie-consent is respected.
- The IndexNow "ping on publish" switch is now a real switch - instant indexing could not actually be turned off before, and the panel's "last submit" status was always blank; it now reflects real submissions.

---

## [2.66.91] - 2026-08-26  ·  _Patch_
**Quiz plugin: premium polish and reliability**

### Improved
- Result sharing is steadier: X, WhatsApp and Facebook buttons always appear (previously the whole share row vanished on some browsers), a native share sheet is offered on mobile, and copy-link stays where the clipboard is available.
- Keyboard support: press 1–9 to pick an answer and Enter to advance - faster and more accessible play.
- The public play endpoints are now rate-limited against flooding, the instant-feedback endpoint too, and answer keys are returned only for the questions actually answered (no leaking a whole question bank).
- Completion IP addresses in the stats screen are now masked for privacy, and the standalone quiz page no longer shows its title twice.

### Fixed
- Embedded quizzes could render with no styling and never start on themes that build a table of contents (they parse the post twice) - the quiz's stylesheet and script are now emitted on every embed, so quizzes always work wherever [quiz] is placed.
- The question/answer image picker stored an absolute URL that the front-end then prefixed again, producing broken images; picked images are now stored correctly and existing broken paths are healed automatically.
- Deleting a quiz now removes its questions, answers, result bands and play records instead of leaving them orphaned, and editing a quiz no longer accumulates dead answer rows; a one-time cleanup clears any leftovers on upgrade.
- Typing a slug that already belongs to another quiz no longer errors and loses your edit - it is made unique automatically.
- Personality quizzes ignore the question-bank subset setting so every result band stays reachable and two identical answer sets always give the same result.

---

## [2.66.90] - 2026-08-26  ·  _Patch_
**Theme customizer: numeric dropdowns now save correctly**

### Fixed
- In the theme customizer, dropdown fields whose choices are numbers (for example the Recipes and Travel themes' "Grid columns" 2/3/4 selector) silently reverted to the default whenever you picked a different value - the saved value now sticks. every theme' customizer fields were verified end to end (513 fields across colors, fonts, ranges, toggles, selects, code and image inputs) and theme switching, preview and one-click rollback were confirmed to keep a single clean settings row.

---

## [2.66.89] - 2026-08-26  ·  _Patch_
**Newer-plugin audit: audience, editorial, edge & forms**

### Improved
- The editorial kanban board now supports real drag & drop between stages (the card's owner, date and note are preserved), overdue due-dates are highlighted, and editors - not just administrators - can use the board; plugin shortcuts in the admin sidebar are shown only to roles that can open them.
- CRM quality-of-life: a per-contact delete button (for erasure requests), segments show how many members are actually e-mailable, the contact list says when it is truncated, and the activity timeline no longer mixes in other people's form submissions for addresses containing wildcard characters.
- A/B tests: editing, activating or deleting an experiment now clears the page cache immediately (a just-activated test could look dead for the cache lifetime), the winner trophy waits for a sufficient sample, and equal conversion rates are compared exactly.
- Digital downloads and form autoresponders now throttle outgoing e-mail per recipient/site-wide, form values have a sane length cap, and the Cloudflare panel explains that HTML is only edge-cached if you add a Cache Rule.

### Fixed
- Audience (CRM): unsubscribed and bounced newsletter contacts are no longer pulled into the audience or its CSV export, the export now carries a newsletter-consent column and streams any list size, contacts deleted at their source are removed on the next refresh, and the audience is refreshed automatically right before a segment broadcast so late subscribers are included.
- Editorial calendar: scheduled posts now actually appear on the calendar on their scheduled day (they were invisible before), a post set to pending elsewhere shows in the Review column, moving a card can no longer race a simultaneous publish, and permanently deleting a post cleans up its planning card.
- Web push: the plugin's settings no longer share storage keys with other plugins (toggling ZeroTrack could silently switch push off and vice versa - existing settings migrate automatically and VAPID keys are preserved so subscribers stay valid), the click counter only accepts clicks for real recent broadcasts with sane limits, and clearly-rejected fake subscriptions are pruned faster.
- Cloudflare: turning "I'm Under Attack" on now reports an error if the API call failed instead of a false success, edge cache purges no longer block post/settings saves (they are queued and sent once per request, also removing duplicate purge calls), scheduled posts published by a real system cron now purge the edge too, and a failed reconnect no longer leaves the panel in a half-connected demo state.
- Analytics real-IP: on sites directly behind Cloudflare, visitor IPs are now resolved from the edge header (validated against Cloudflare's official ranges), so unique-visitor counts, IP exclusions and the flood limiter work correctly instead of collapsing onto a handful of edge IPs.
- Form Builder: renaming a field's label no longer silently detaches historical submissions from their CSV/archive column (machine names are now persisted), field names can't collide with the hidden system fields, and forms embedded on cached pages no longer double-submit with a failed first attempt.

---

## [2.66.88] - 2026-08-26  ·  _Patch_
**API authorization & content hardening**

### Fixed
- The automation/REST API now enforces the same role permissions everywhere: creating or deleting posts through the webhook endpoints, and managing categories, tags or comment moderation, now require the proper role - previously any valid API token could do these regardless of the account's role.
- Automation endpoints can no longer edit or delete another author's post, reassign a post's author, or save unsanitized HTML through the bulk publish/import paths (which could inject scripts) - ownership, byline and content cleaning now apply on those paths too.
- The bulk AI analysis job (which sends every post to the AI provider) now requires an administrator, and the per-post AI analysis is rate-limited, so a lower-privileged account can't burn through the site's AI key or quota.
- Search result pages on three themes now count matches the same way the list is built, so the pagination total is accurate and no empty "phantom" pages are produced.
- The marketing newsletter sign-up rate limit is now server-side (it could previously be reset by clearing cookies), the blog RSS feed pins its URLs to the real domain, and a saved post with an unparseable status value defaults safely instead of erroring.

---

## [2.66.87] - 2026-08-25  ·  _Patch_
**Concurrency, scale & integrity deep-audit**

### Fixed
- A scheduled post is now published exactly once even if two schedulers happen to run at the same moment, so it can no longer fire duplicate auto-shares, duplicate newsletter sends or duplicate push notifications.
- Deleting a category through the API now refuses when posts are still attached (matching the admin panel), instead of silently stripping those posts of their category.
- Newsletter open and click counts are now counted atomically, so inbox pre-fetching (Gmail/Apple Mail) can no longer inflate the numbers with duplicate counts.
- Comment threads with thousands of replies now build in milliseconds instead of seconds - the threading was rebuilt to scale linearly.
- Dates that can't be parsed (e.g. a malformed or empty value from an old import) now render as blank instead of "1 January 1970", and a post scheduled with an unparseable date is held as scheduled instead of quietly going live immediately.
- Hardening & cleanup: the analytics beacon now ignores spoofed forwarded-IP headers and is flood-limited; the A/B conversion link only counts same-site clicks; saving a site-wide OG image now requires an admin; permanently deleting a post cleans up its view/reaction/rating rows; and login-link tokens plus old newsletter queue rows are now pruned so they don't grow forever.

---

## [2.66.86] - 2026-08-25  ·  _Patch_
**Search, ads, quiz & security sweep**

### Fixed
- Instant search now actually uses the fast full-text index instead of silently falling back to a slow full-table scan on every keystroke, and the endpoint is rate-limited so it can't be hammered.
- Device-targeted ads are no longer frozen across devices by the page cache: the cache now keeps a separate copy per device class, so mobile visitors get mobile ads and desktop visitors get desktop ads instead of whichever device loaded the page first.
- Members/paid posts no longer leak their in-body images and embedded videos through the image and video sitemaps - only genuinely public posts contribute body media there (the cover image still appears, as before).
- Two-factor setup now refuses to enable if the secret can't be stored encrypted, instead of quietly saving it in plain text.
- Deleting a media file that's still used in posts now warns you it was in use (so broken image links aren't a silent surprise), and the download store limits how often the same email address can be sent a link (stops link-spam to someone else's inbox).
- Contact/lead forms: the form-builder honeypot no longer uses a field name that browsers autofill, which was silently dropping some genuine submissions; the quiz block now prints its stylesheet/script once per page even with multiple quizzes.

---

## [2.66.85] - 2026-08-25  ·  _Patch_
**Editor, cache & membership audit**

### Fixed
- Autosave no longer touches a published post's live body: while you edit a post that's already online, the background save keeps your draft in the revisions list instead of pushing half-finished edits to the live page - nothing goes public until you press Update. New pages also keep their type instead of turning into blog posts.
- Members/paid recipe posts now keep the ingredient list, steps and structured recipe data behind the paywall - the card, the FAQ and the page's recipe schema are shown only to signed-in members, matching how the article body is gated.
- The page cache now refreshes correctly when you trash or restore a post or add a redirect, so removed content and new redirects take effect immediately instead of lingering for the cache lifetime. Cookie-free visitors also always get the site's default language, ending a case where the first visitor's language could stick for others.
- Editor hardening: the button block now rejects javascript:/data: links like the other blocks, content saved by non-admin authors is cleaned server-side, the SEO panel escapes check text, and restoring a revision keeps your hand-picked URL instead of regenerating it from the title.
- Importing images from another site is bounded and hardened further - a per-image size ceiling, certificate verification, and a pinned resolved address stop an oversized or tampered image from stalling the import.
- Storefront: the checkout success page now shows the license key only in a short window right after payment (it's always in your email and portal too), and the update-check endpoint is rate-limited and no longer reflects arbitrary origins.

---

## [2.66.84] - 2026-08-25  ·  _Patch_
**Full-session audit hardening**

### Fixed
- For members/paid posts, the page meta description, social share tags and RSS fallback now stay inside the free teaser, so the summary shown to search engines and shared links never draws on gated text.
- Importing images from Ghost/Substack is now SSRF-hardened: image URLs from the uploaded file are checked to be public addresses (internal/cloud-metadata hosts are refused), redirects aren't followed, and oversized images are skipped so one bad file can't stall the import.
- Outgoing webhooks are bounded so an unreachable endpoint can't slow down publishing; deliveries that don't fit the window are logged as deferred and can be re-sent, and a webhook is refused rather than created if its secret can't be stored securely.
- Editor links now reject javascript:/data: URLs like the other card blocks, the snippet endpoint always returns clean JSON, reaction counts are shown only for public posts, and fast double-clicks on a reaction no longer error.

---

## [2.66.83] - 2026-08-25  ·  _Minor_
**Webhook delivery log & one-click re-send**

### Improved
- Each outgoing webhook now shows its recent deliveries right under it - the event, the response status (success or the exact HTTP error), and when it happened. If one failed because your endpoint was momentarily down, a single "Re-send" button replays that exact payload with a fresh signature. The log keeps the last 100 deliveries per webhook and never stores your signing secret.

---

## [2.66.82] - 2026-08-25  ·  _Minor_
**Ghost/Substack import now brings your images too**

### Improved
- When you import from Ghost or Substack, the images in your posts (and each post's cover) are now pulled into your own media library and converted to AVIF/WebP, and the post is rewritten to point at the local copies. Your migrated content keeps working even after the old site goes offline - no more hotlinked images that break later. It's a single checkbox on the import screen (on by default), matching the WordPress importer.

---

## [2.66.81] - 2026-08-25  ·  _Patch_
**Multilingual archives & API stability**

### Fixed
- On multilingual sites, category, tag and author pages, related lists and widgets now show only your site-language posts again; translated posts stay reachable at their own address and are still discovered through their hreflang links.
- The REST API and magic-link sign-in now work reliably on every install, including brand-new ones, and importing from Ghost/Substack cleans up correctly even if the file has an error.

---

## [2.66.80] - 2026-08-25  ·  _Patch_
**Deep audit hardening across membership, webhooks, editor & multilingual**

### Fixed
- Content gating is now consistent everywhere: /llms-full.txt, instant search and the About/Contact/FAQ/legal/homepage page routes all apply the same members/paid/private visibility gate as the rest of the site.
- Outgoing webhook signatures are now verifiable: the HMAC was being computed with the encrypted secret instead of the plaintext (a column length also truncated it), so every signature failed on the receiver - fixed end to end.
- A webhook signing secret can no longer be used as an admin API key.
- Newsletter segment sending can no longer silently fall back to the entire subscriber list when the CRM is unavailable or errors - it sends to nobody rather than everybody.
- Reply notifications no longer fire for unapproved/spam comments, so moderation-pending replies can't spray the whole thread by email.
- The paywall teaser is now safely capped even on very short posts, and the reaction bar can now be un-clicked and switched correctly with counts always coming from the server.
- Editor hardening: the snippet library and the bookmark fetcher are now restricted to content roles (not read-only subscribers); the bookmark fetcher pins the validated IP (DNS-rebinding), enforces a hard size cap, and resolves relative images correctly; product/bookmark/gallery/embed card links reject javascript:/data: URLs; the gallery block is now clickable and the four new blocks have their edit/delete toolbar.
- Magic-link sign-in/registration is now rate-limited (anti email-bombing), tokens are single-use under concurrency, and the new-member webhook fires only after the email is verified.
- Ghost/Substack import no longer triggers per-post newsletter/push/social/ping storms, survives BOM and malformed CSV rows, only raises the memory limit, maps Ghost visibility, and skips empty lexical-only posts.
- Multilingual: the language filter no longer breaks reactions, comments, pages, comment feeds or legacy-URL rescue on translated posts - it now applies only to genuine listing surfaces (archives, sitemap, feeds, search) while every translated post stays reachable at its own URL.

---

## [2.66.79] - 2026-08-25  ·  _Minor_
**Multilingual content v1 + Ghost/Substack migration**

### Improved
- Multilingual content v1: give any post a language and link it to its translated counterpart from the editor's new Translation box. Linked pairs automatically emit hreflang alternate tags (plus x-default) so search engines serve the right language; archives, sitemap and feeds keep showing only the site language while translated posts live at their own URLs.
- A practical translation workflow ships with it: Duplicate the post, switch the copy's language, link it back by ID - done. No plugin, no separate site.
- Migrate from Ghost: upload the JSON export from Ghost admin and posts, pages, drafts, tags, publish dates and feature images come across - safe to re-run, existing slugs are skipped.
- Migrate from Substack: upload the export ZIP as-is and newsletter posts import with their full body and subtitle; "paid-only" posts automatically arrive with Premium (paid) visibility, matching the membership system one-to-one.

---

## [2.66.78] - 2026-08-25  ·  _Minor_
**Integrations & engagement: webhooks, segments, reactions**

### Improved
- Outgoing webhooks are now real: pick events (post published/updated/deleted, new comment, new member), add an HTTPS URL, and jekcms sends signed JSON (HMAC signature header) the moment they happen - Zapier/n8n/Make ready, with a one-click test button.
- Newsletter campaigns can target CRM segments: choose a saved audience filter when sending and only matching active subscribers receive it - the "coming soon" broadcast gap is closed.
- Comment conversations now notify the whole thread: everyone above a new reply is emailed once (deduped), and every notification carries a one-click, tamper-proof opt-out link.
- Emoji reactions arrived on every theme: a theme-independent reaction bar appears under posts with live counts served from the API - fully compatible with the full-page cache; themes with their own reaction UI are automatically skipped.

### Fixed
- A leftover placeholder in the cron was silently marking the social-media queue as completed without doing any work - removed; the social plugin's queue is no longer swallowed.

---

## [2.66.77] - 2026-08-25  ·  _Minor_
**Editor: monetization cards, gallery, social embeds and snippets**

### Improved
- A Product/Affiliate card joined the editor: image, price, description and a call-to-action button whose link automatically carries rel="sponsored nofollow" - Google-compliant affiliate monetization in two clicks.
- Bookmark cards turn any URL into a rich preview: paste a link, hit Fetch, and the title, description, image and site name are pulled server-side (with strict SSRF protection) into an editable card.
- Gallery grids (2-4 columns) and social embeds arrived: Twitter/X, Instagram, TikTok and Vimeo links become real embeds on the page - the editor stores a neutral placeholder and the site hydrates it, so provider scripts load once and only where used.
- Snippets make repeated content one click: select anything in the editor, save it under a name, and insert it into any future post from the snippet library.

---

## [2.66.76] - 2026-08-25  ·  _Minor_
**Premium (paid) membership tier**

### Improved
- Posts can now be marked "Paid members only": anonymous readers get a premium teaser with a join call, signed-in free members see an Upgrade card with your price and payment link, and premium members read everything.
- Selling is friction-free by design: paste any payment link (iyzico or Stripe payment page) plus an optional bank-transfer note in Settings, and when a payment arrives, one click on the Users screen upgrades the member - no gateway integration to configure.
- The member account page shows premium status and the upgrade offer; staff accounts always see full content, and paid posts stay in sitemaps and feeds as leak-proof teasers with correct paywall structured data.

---

## [2.66.75] - 2026-08-25  ·  _Minor_
**Memberships: members-only content and passwordless sign-in**

### Improved
- Ghost-style memberships arrived: mark any post "Members only" and anonymous readers see a clean teaser with a join call-to-action while signed-in members read the full piece - on every theme, with zero theme changes.
- Readers join and sign in without passwords: a one-time magic link lands in their inbox (30-minute, single-use), a minimal account page lets them manage their name and newsletter subscription, and joining doubles as newsletter double opt-in.
- Members-only posts stay fully SEO-correct: they remain in sitemaps and feeds as teasers, never leak the gated body anywhere, and carry Google's official paywalled-content structured data so gating is not mistaken for cloaking.
- One-click post duplication (content, categories, tags and metadata copied into a fresh draft) joined the post list actions.
- Your content is never locked in: a new Export panel downloads everything as WordPress WXR, Ghost JSON or jekcms JSON - categories, tags and SEO fields included.

---

## [2.66.74] - 2026-08-25  ·  _Patch_
**Full-page cache: millisecond pages for visitors**

### Improved
- A textbook full-page cache now serves the homepage, single posts, category, tag, author and date archives to anonymous visitors straight from disk - measured locally, pages dropped from 60-200ms to 4-9ms.
- Cached copies are invalidated exactly when content changes: saving a post, moderating a comment, editing categories/tags/menus/users, changing settings or the theme all clear the right copies immediately; a small share of requests still runs the full engine so scheduled tasks keep ticking.
- Comment and contact forms became cache-safe: the security token is no longer baked into the page - it is fetched the moment a visitor actually starts filling a form, so anonymous browsing stays completely cookie-free.

### Fixed
- Every single visit was silently receiving a session cookie because the user loader started a session even when there was nothing to load - this broke the lazy-session design site-wide and made pages personally-addressed for no reason.
- Two themes' view counters opened a session per article view; they now use the cookie-free central counter, and A/B-test pages, dark-mode/language-cookie visitors and search results are correctly excluded from the cache.

---

## [2.66.73] - 2026-08-25  ·  _Patch_
**Deep performance pass: queries, caching and page weight**

### Improved
- Repeated database work was eliminated across the board: prepared statements are reused, per-image lookups are memoized, sidebar aggregations are cached, empty results now cache correctly, and hot columns gained indexes.
- Theme pages got lighter: template-specific stylesheets load only on their own template, mobile-only CSS no longer blocks desktop rendering, fonts load from the page head instead of a chained CSS import, and analytics/ad hosts get an early connection.
- Saving a post now runs its category/tag/meta writes in a single transaction, and archive pages batch-load categories instead of querying once per card.

### Fixed
- Six plugins were silently re-running their entire installation schema on every single page view due to a settings-key collision - the single biggest hidden cost on every site; pages now run dramatically fewer queries and zero writes.
- The featured-image helper returned the full-size original instead of the 1600px variant, so every theme preloaded multi-megabyte camera files as the hero image; the preload also now matches exactly what the browser will render.
- Browsers were told to keep HTML pages for a full hour with no way to refresh them - edits stayed invisible to returning visitors; pages are now edge-cached and browser-validated, and category/tag edits and new posts invalidate the right caches immediately.
- Sitemaps and feeds are written atomically with a generation lock - parallel crawler hits could previously read half-written XML or trigger simultaneous full regenerations.

---

## [2.66.72] - 2026-08-24  ·  _Patch_
**Categories, archives and search: deep SEO pass**

### Improved
- Categories gained their own SEO title and SEO description fields in the admin panel, and parent categories now count and list their child categories' posts everywhere - archive pages, indexing rules and the sitemap agree.
- Site search now ranks results by relevance instead of date on every theme, search page titles are capped against keyword-injection spam, and paginated search links finally carry the query along.
- Date archives (old /archive/2026 style addresses) now get a descriptive page title, paginated archive pages carry a page number in their description, and every theme reports its real page size in structured data.
- The site description used by feeds and previews became editable in Settings - until now every installation shipped the same boilerplate sentence - and the homepage title can carry the site tagline.

### Fixed
- Address-case variants of category, tag and author pages now redirect to the single canonical address instead of serving duplicate self-canonical copies, and deleted tags leave a proper "gone" record so search engines drop them quickly.
- Two themes silently lost every category description from search snippets over a variable-name mismatch, one theme pinned paginated archives' canonical to page one, and tag pages on two themes either listed the whole site or rendered without a title.
- Tag feeds became real: following a tag's feed used to silently hand subscribers the site-wide stream; category and tag feeds also stopped claiming to be the main feed, and feed images now declare their true format.
- Homepages that paginate now return an honest not-found beyond the last page and give page two and onward their own title and canonical; the theme demo search-blocking robots rule that hid the blog search's noindex from Google was lifted.

---

## [2.66.71] - 2026-08-24  ·  _Patch_
**Single posts and author pages: deep SEO pass**

### Improved
- Author pages now carry a full social-profile card: stable identity across paginated pages, a real profile picture in link previews, richer profile structured data, and each author's own posts listed correctly on every theme.
- Article structured data now reports the approved comment count, and social share cards gained an image description, a reading-time line and the post's topic tags.
- Every theme's post page now shows the publish date in a machine-readable form, and the "Updated" stamp only appears when the content genuinely changed.

### Fixed
- Bylines no longer invent a writer: when a post has no real author profile the name is shown as plain text instead of linking to an author page that never existed.
- The table of contents on the news theme now works on markdown-written posts, previous/next links on the starter theme point at the real post address, and the pets theme no longer emits a half-finished second copy of article metadata that contradicted the main one.
- Author boxes that were silently invisible now render: one theme queried profile fields under their old names, another never received the author's biography from the page at all.

---

## [2.66.70] - 2026-08-24  ·  _Patch_
**SEO verification pass: second-round hardening**

### Fixed
- Database sessions now share the site's timezone, so a freshly published post appears in sitemaps immediately on every host instead of hours later on servers whose database clock runs in UTC.
- Sitemap index announcements now use exactly the same filters as the sitemap files themselves - no more announced-but-empty news/video maps, and trashed marketing posts finally disappear from the public blog, feed and sitemap.
- Old WordPress-style category/post addresses now hop straight to the real post, and every remaining "redirect to somewhere that 404s" chain (authors, categories, attachments, feeds, year archives) returns an honest not-found instead.
- The maintenance page now sends proper no-cache headers, uses the active theme's template, and error pages exist for every status the error route accepts.
- The theme demo gallery moved to a stable address (/demos) - its old address was shadowed on the server and had been unreachable from the navigation.
- Upload-folder protection files are written Apache-2.4-safe everywhere; on hosts without the legacy compatibility module they used to turn whole media folders into server errors. A permanent release-gate check now guards this class.

---

## [2.66.69] - 2026-08-24  ·  _Patch_
**Deep SEO audit: crawling, presentation and media layer**

### Improved
- Crawlers can now fetch core stylesheet/script assets and search pages, so pages are rendered and evaluated with their real design and noindex hints are actually readable.
- Sitemaps got stricter: entry dates no longer drift on every visit, image entries always point at working files, scheduled/future content never appears early, and news/video sitemaps respect per-post indexing choices.
- Titles across all themes now follow the configured separator, add a page number on paginated archives, and no longer repeat the site name twice; archive descriptions can come from the tag or author's own text.
- Structured data is more consistent: language, titles and image formats now match across the page's tags, FAQ/HowTo blocks can no longer be emitted twice, and the publisher logo is a raster image with its true dimensions.
- Modern-format (AVIF/WebP) image sources are only offered when the file really exists - on hosts without those formats the browser now always gets a working image instead of a blank box.
- More images carry explicit dimensions and descriptive alt text, the correct hero image gets load priority on every theme, and automatic internal links open in the same tab as expected.

### Fixed
- Addresses that do not exist now return a real "not found" status everywhere instead of silently redirecting to the homepage, so search consoles report them correctly and they drop out of indexes.
- Error responses are never cached as healthy pages anymore, and error/410 pages are proper, readable pages with charset, language and a link home.
- Duplicate-address cleanups: uppercase blog links, retired tag aliases, alternate sitemap/robots/feed addresses and www+http visits each collapse to a single canonical address in one redirect hop.
- Date archives are validated (invalid years return "not found") and marked not-to-be-indexed, closing a duplicate-content surface.

---

## [2.66.68] - 2026-08-24  ·  _Patch_
**Verification pass: admin panel fixes**

### Fixed
- Some admin confirmation and validation messages (for example the new password-policy warning when adding a user) were saved but never shown on screen; the panel now displays messages from both internal channels.
- On installations whose database was missing two optional pieces, the settings page could cut off mid-render and adding a user could fail with a server error; the missing pieces are now provisioned and both flows were verified end-to-end.

### Security
- Saved AI keys in the multi-key list are no longer written into admin page HTML; rows show a masked “saved” state and each key only changes when you type a new value - leaving a row untouched keeps the stored key.

---

## [2.66.67] - 2026-08-24  ·  _Patch_
**Security hardening: broad audit across the product and site**

### Security
- Uploaded files are kept strictly non-executable everywhere: the upload-folder protection is now stronger and self-maintaining, and the blocked-extension list covers disguised double-extension names.
- Content upload endpoints now require an explicit upload permission tied to the account's role.
- Editor/API secrets (AI provider keys, SMTP password, webhook secrets) are no longer written into admin page HTML; fields show a “saved” state and only change when you type a new value.
- Order pages are tightened: cancelling an order requires the owner and a confirmed action, and guest checkout is scoped to the buyer’s own account.
- Anti-abuse limits are now enforced server-side on the contact form, verification-email resend, comment likes, newsletter signup and article voting.
- Payment confirmation now verifies the paid amount and currency against the order before completing it.
- The one-click Google connection now only works from a licensed customer domain, and several login/authorization edge cases were closed.
- Error responses no longer include internal technical details, and internal maintenance/report files are kept out of public deployments.

---

## [2.66.66] - 2026-08-24  ·  _Patch_
**Compatibility: deep sweep for PHP 8.0 servers and lean setups**

### Fixed
- On servers running PHP 8.0 (the minimum supported version), several areas used a function that only exists in newer PHP: the site footer, the Personal theme and - most critically - the auto-update engine could crash. These now work on every supported PHP version.
- Publishing a post no longer depends on optional server pieces: the search-engine ping, encoding repair tools and the RSS import endpoint all degrade gracefully when a server component is missing, instead of stopping the whole operation.
- The installer now tells the truth about requirements: the cURL component (needed by updates, licensing and integrations) is checked as required rather than merely recommended, so problems surface at install time instead of weeks later.
- The pre-release safety check was deepened: it now also blocks any new code that would require a newer PHP than the product promises, alongside the existing optional-component guard.

---

## [2.66.65] - 2026-08-24  ·  _Patch_
**Resilience: missing server components can no longer crash any operation**

### Fixed
- Following yesterday's upload fix, the entire product was swept for the same class of failure - features assuming an optional PHP server component is present. On lean hosting setups this could crash: WebP image reading during WordPress import, migration and Pinterest image generation; AVIF/WebP saving in thumbnail regeneration and the media optimizer; image processing entirely on servers without the GD component (the upload now keeps the original file instead of failing); and update, backup and package operations if the zip component is disabled. Every path now checks first and degrades gracefully with a clear message instead of a server error.
- This protection is now permanent: an automated check runs before every release and blocks any new code that uses an optional server component without a safety check.

---

## [2.66.64] - 2026-08-24  ·  _Patch_
**Critical: image uploads were completely broken on some servers**

### Fixed
- On hosting where PHP's optional "fileinfo" extension is disabled, every image upload failed with a "mime_content_type" error - the editor's image dialog, the Pinterest image and the media library were all affected. The file type is now detected through a chain of safe fallbacks (including reading the image header directly), so uploads work on every hosting configuration. If your uploads were failing, update and try again - no other action needed.

---

## [2.66.63] - 2026-08-23  ·  _Minor_
**Google Console: weekly email digest + rising/declining queries + opportunity list + cache fix**

### Added
- Weekly performance digest by e-mail: every week the plugin compares the last 7 days of Search Console, Analytics and AdSense with the previous week and sends a compact summary (with ▲▼ trends and the week's top queries) in the site language. Enable it in Settings; runs on the server cron, retries gracefully and never double-sends.
- Rising / declining queries: the Search Console tab now compares the selected period with the previous one and lists the queries that gained and lost the most clicks - including queries that disappeared entirely.
- Opportunity queries: keywords that show often in Google (ranking 4-20) but get few clicks - the fastest wins for title/description improvements, sorted by impressions.
- Pages losing traffic: content-refresh candidates ranked by click loss versus the previous period.

### Fixed
- The API response cache effectively never worked on servers where PHP and MySQL run in different time zones: expiry times were written with the PHP clock but checked against the MySQL clock, so every cached entry was born already expired (by the zone offset) and every panel visit hit Google's APIs live - this is why the panel could feel slow or unstable. Expiry is now computed on the database clock.

---

## [2.66.62] - 2026-08-23  ·  _Minor_
**Contact Form: reply from the panel + bulk actions + CSV export + phone field**

### Added
- Reply from the inbox: write your reply under the message and send it by e-mail without leaving the panel - the visitor receives it with their original message quoted, and the message is marked "replied" with the reply stored on the record. (The "replied" status existed but nothing ever set it; the old Reply button just opened your mail app.)
- Bulk actions: select multiple messages and mark read / spam / archive / delete in one go, plus one-click CSV export of the inbox (Excel-ready, with spreadsheet-formula injection neutralized).
- Optional phone field: enable it in settings and the form shows a phone input (validated loosely for international formats); the number appears under the sender in the panel and in the notification e-mail. Themes that pass their own field list are unaffected.
- Auto-reply personalization: the {name} tag in the auto-reply subject and body is replaced with the sender's name.
- Field-level error display on the form: validation errors now appear under the exact field and the first one is focused - the styling for this existed but was never used; visitors only saw a generic "check the form".

### Fixed
- Spam-flagged messages were stored without any cap - a bot flood could grow the table indefinitely (the "no message is ever lost" design kept everything). The newest 300 spam records are now kept and older ones pruned, matching the Form Builder's protection.

---

## [2.66.61] - 2026-08-23  ·  _Minor_
**Form Builder: conditional logic + multi-step forms + smarter validation**

### Added
- Conditional logic: any field can be shown only when another field meets a condition (equals / does not equal / is empty / is not empty / contains). Hidden fields are skipped by validation and never stored - the server re-evaluates every condition itself, so hand-crafted requests can't smuggle values in.
- Multi-step forms: drop a "page break" between fields and the form turns into steps with a progress indicator and back/next buttons; each step validates before advancing, and with JavaScript off everything gracefully falls back to a single long form.
- Per-field error display: validation errors now appear under the exact field (with the wizard jumping back to the right step and focusing it) instead of a single generic message.
- Multi-checkbox groups: a checkbox field with options now renders one checkbox per option, with "at least one required" enforced in the browser and on the server. Previously the options were validated but never rendered - the form always showed a single box.
- Duplicate form action in the list, and "redirect after submit" now actually redirects in the no-page-reload (AJAX) flow too.

### Fixed
- A field saved without a width value (via the API or programmatically) crashed the save with an "Undefined array key" error; the admin form always sent a width, which masked it.
- The confirmation redirect URL is now validated when saving - non-http(s) addresses are rejected instead of being passed to the browser.

---

## [2.66.60] - 2026-08-23  ·  _Minor_
**Web Push: campaign composer + click statistics + welcome notification + background secret-decryption fix**

### Added
- Campaign composer: write and send any notification (title, message, target URL, large image) to all subscribers from the admin panel - until now the panel could only send a fixed test message.
- Broadcast history with click tracking: every send (new post, campaign, test) is logged with delivered/failed counts, clicks and CTR. Clicks are counted by a lightweight beacon from the notification itself - no third-party service, no personal data.
- Welcome notification: optionally greet each new subscriber with a one-time, customizable notification the moment they subscribe - they immediately see that notifications work.
- Configurable opt-in button: position (bottom left/right), custom label, show delay, and a dismiss (✕) that snoozes the prompt for a configurable number of days. Previously the button was fixed, undismissable and shown forever.
- Rich notifications: new-post pushes now carry the post's featured image as a large picture on supported platforms; campaigns can attach one too.
- Subscriber analytics on the panel: growth in the last 7/30 days and a browser breakdown.

### Fixed
- Background jobs (cron, deferred sending after the page is delivered) could silently fail to decrypt stored secrets: if any output had already been produced when the security layer initialised, session setup threw and decryption returned empty - for Web Push this meant the whole broadcast was silently skipped with an unusable VAPID key. Session configuration now degrades gracefully after output has started, so encrypted secrets remain readable in every background context.

---

## [2.66.59] - 2026-08-22  ·  _Minor_
**Quiz: premium engine (timer, instant feedback, question bank, weighted personality) + fixes**

### Added
- Time limit per quiz: a countdown runs while playing and the quiz auto-submits with the answers picked so far when time runs out.
- Instant feedback mode: as soon as the reader picks an answer, right/wrong (and the explanation, if enabled) is shown before moving on. Correct answers still never appear in the page source - each check is answered by the server, and the endpoint only responds for quizzes that opted in.
- Question bank: shuffle question order and/or serve a fixed number of questions from the pool on every run - each play gets a different quiz. Scoring uses the served count, not the pool size.
- Weighted personality engine: every answer can carry points and the result card is chosen by the point total - the standard model of premium personality quizzes. Trivia scoring is unchanged.
- Result sharing: copy link, X, WhatsApp and Facebook buttons on the result screen, with the score or personality result in the share text.
- Duplicate quiz action in the admin list, drag-to-reorder questions in the editor, and a working media picker for quiz, question and answer images (the old "Browse" button always fell back to "enter the URL manually").
- The standalone quiz page now emits Quiz schema (JSON-LD) - deliberately without questions or answers, so correct answers stay out of the page source.

### Fixed
- On themes that pre-parse content (e.g. to build a table of contents), the embedded quiz lost its stylesheet and script - questions never rendered. The assets now travel with every embed, and the view counter no longer double-counts on those themes.
- When editing an existing quiz, the field labels showed raw template code ("${QI18N.qText}") instead of text.
- The admin quiz screens mixed Turkish and English ("No quiz plays yet yok.", untranslated settings and buttons); the share image URL of the standalone quiz page was relative, so social preview cards came out empty.

---

## [2.66.58] - 2026-08-22  ·  _Minor_
**Recipe Cards: visual recipe editor in the post editor + premium card features**

### Added
- The post editor gained a full Recipe panel: structured ingredient rows (quantity, unit, name, note) with group headings ("For the sauce"), drag-to-reorder steps with optional step photos, minute-based time fields with automatic total, servings, difficulty, course/cuisine suggestions, nutrition facts and an FAQ builder. Until now this rich recipe data could only be produced by the AI content pipeline - writing a recipe by hand meant raw ISO-8601 duration codes in the SEO schema panel.
- Bulk paste: paste a plain ingredient list ("200 g flour") or numbered steps and the panel splits quantity, unit and name into rows automatically.
- Recipe video support: paste a YouTube, Vimeo or mp4 link - the card embeds the player and YouTube videos are added to the Recipe schema as a VideoObject (eligible for video rich results).
- Cook mode on the recipe card: one tap keeps the phone screen awake while cooking (on supported browsers; the button hides itself elsewhere).
- "Copy list" button on the card copies the ingredient list - including scaled quantities when the reader changed the serving count.
- Printing now prints only the recipe card, not the whole page; a Notes/tips box and step photos are shown on the card as well.
- The [recipe] shortcode places the card wherever you want inside the content - and works on every theme, not just the recipes theme.

### Fixed
- On a recipe post without a usable image, the plugin correctly skipped the Recipe schema node but silently dropped the FAQ schema with it - FAQ rich results were lost on exactly the posts that needed them. The FAQ schema is now emitted independently.
- Recipe difficulty was displayed in raw English data tokens ("easy") on Turkish sites; known values are now shown in the site language.
- Step photos were included in the schema but never shown to readers on the card; they now appear under their step.

---

## [2.66.57] - 2026-08-22  ·  _Patch_
**Stories audit: "Latest Posts" statistics + navigation fix**

### Improved
- The whole plugin was re-verified live: poll vote integrity, per-visitor replay windows, reaction-switch accounting, slide ownership checks and the sanity of the new virtual-story validation (unknown posts rejected, polls not accepted on the automatic story).

### Fixed
- Views, link clicks and emoji reactions on the automatic "Latest Posts" story were silently discarded by the server - visitors saw the reaction animation but nothing was ever counted, and the statistics page had no trace of the story most sites use the most. These events are now recorded (with the same replay protection as manual stories), reactions show up in the ambient emoji stream, and the statistics page gained a dedicated "Latest Posts" card breaking performance down per post.
- With "auto-advance to next story" turned off, swiping or tapping to the next story closed the viewer entirely instead of advancing. That setting now only controls what happens when a story finishes on its own - manual navigation always moves to the next story.

---

## [2.66.56] - 2026-08-22  ·  _Patch_
**Web Push audit: no subscriber misses a notification + dead-subscription cleanup**

### Improved
- When the browser rotates a push subscription, the service worker now re-subscribes automatically instead of silently going quiet. Sending got faster on large lists (the signed authorization is computed once per push service instead of per subscriber) and the delivery connection is explicitly TLS-verified with redirects refused. The whole plugin was re-verified live against a mock push service: crypto self-test, dead-endpoint pruning, budget cursor, tick lock and intake validation all confirmed.

### Fixed
- On sites with many push subscribers, publishing a post only notified as many browsers as fit into the sending time window - the rest simply never received that notification. Sending now remembers exactly where it stopped and continues in the background (server cron and page-triggered fallback, with a lock so no browser is ever notified twice) until every subscriber has been reached.
- Subscriptions that kept failing without properly expiring (persistent errors, unreachable endpoints) were retried forever on every publish, eating the sending window. After 8 consecutive failures a subscription is now cleaned up automatically.
- A subscription registered with a valid push service but corrupt encryption keys was accepted and then failed on every send; keys are now validated byte-for-byte at registration.

---

## [2.66.55] - 2026-08-22  ·  _Patch_
**AI Images audit: pin domain fixed + scaling and provider improvements**

### Improved
- The visual-concept helper now uses the same hardened network settings as image generation (strict TLS, no redirects, response size cap), and the generation log cleans up entries older than 180 days by itself. The whole plugin was re-verified live: concurrency lock, daily cap, image validation, oversized-response cut-off and redirect refusal all confirmed working.

### Fixed
- The "Pinterest / Recipes pin" style rendered a fixed website address into the bottom strip of every generated pin - regardless of which site generated it. The pin now carries the site's own domain automatically.
- The "posts with missing images" list loaded the full content of every published post into memory to count images; on a site with thousands of posts that could exhaust memory. Counting now happens inside the database and the screen stays fast at any size.
- With OpenRouter selected as provider, the settings screen still warned "no Gemini API key" and style-preview generation insisted on a Gemini key. Both now follow the selected provider.

---

## [2.66.54] - 2026-08-22  ·  _Patch_
**jekcms.com audit: contact form repaired + language redirect fixed**

### Improved
- The marketing site was audited top to bottom: 38 pages in both languages (render integrity, silent log noise, titles, canonical and hreflang tags, single H1), all 88 internal links, sitemap/robots/feeds/docs search, payment checkout links and both forms - everything else came back healthy. The "Try the admin panel live" band on the themes page now sits below the theme list, and a new automated suite guards the form pipeline against regressions.

### Fixed
- The jekcms.com contact form rejected every single submission with a "security token mismatch" error: the page stored its security token in one session while the receiving endpoint checked a different one, so the two could never match. The form now fetches a fresh token at the moment of submission - messages actually arrive and open a support ticket. The footer newsletter form carried a lighter version of the same risk and now uses the same always-fresh-token pattern.
- Opening a jekcms.com page with the ?lang=tr shortcut on a direct .php address redirected to a dead URL (for example /blog.php?lang=tr landed on a 404). The Turkish redirect target is now normalized to the clean address, and subdirectory installs no longer produce doubled paths.

---

## [2.66.53] - 2026-08-22  ·  _Patch_
**General audit: post reactions/ratings completed + silent error floods ended**

### Improved
- The whole automated test battery was run end to end - 65+ suites, 2,000+ checks, all green - covering plugins, themes, mail, licensing, installers, customer portal and admin access controls.

### Fixed
- The Entertainment theme's reaction buttons (🔥 ❤️ 😮) and star ratings were half-built: the interface was drawn and clicks were sent to the server, but the receiving endpoint never existed and the database tables were never created - counts always showed zero, reverted on reload, and every page view silently wrote errors to the log. The feature is now real end to end: one reaction and one rating per visitor (updatable), public-published posts only, rate-limited, and the tables create themselves on first use.
- The settings-change timeline (who changed which setting, with undo) had never worked: its query joined a table name that doesn't exist in the product, so the history always came back empty and every dashboard load added another silent error to the log. The audit found 1,600+ recorded changes that are now actually visible.
- Small persistent warnings cleaned up across jekcms.com: the admin invoice list read a wrong column name for due dates (overdue highlighting never fired), 404 pages warned about a missing canonical URL, the blog listing warned on every load, and two 2.65-era changelog entries had no title and rendered a warning on the public changelog page.

---

## [2.66.52] - 2026-08-22  ·  _Patch_
**Customer accounts: clear verification flow + session security**

### Improved
- One password policy across the whole customer portal (register, reset, profile, sign-up modal): at least 8 characters with a letter and a digit, and obvious passwords are rejected - "12345678" is no longer a valid password for an account that holds licenses and purchase history. Both blog-site user management and the customer portal were audited end to end on a live environment: brute-force lockouts, role whitelists, IDOR scoping on orders/tickets/invoices/licenses, OAuth account-linking protections and 2FA flows all verified working.

### Fixed
- An unverified customer account was silently bounced back to the sign-in page in an endless loop with no explanation - right after registering, after signing in with the correct password, and after changing the email address on file. Every entry point now explains what happened and links to "resend verification email"; registration no longer opens a session that gets dropped one request later, and changing your email signs you out cleanly with a clear note instead of appearing to crash.
- Profile password changes and admin-side password resets now bump the session version, so every other signed-in device is signed out immediately - only the device that changed the password stays in.

---

## [2.66.51] - 2026-08-22  ·  _Patch_
**Editor SEO assistant: score verified live + 4 new checks**

### Added
- The post editor's SEO assistant gained four new checks, shown only when the issue actually exists: a stale year in the title (e.g. "2024 guide" in 2026), heading sections with no content under them, generic link text like "click here", and long articles (1000+ words) with fewer than two images.

### Improved
- The SEO score engine was verified end to end in a real browser: a blank draft scores exactly 0, Turkish dotted-İ keyword matching and inflected-word density counting work, over-density and readability warnings fire correctly, and on every scenario the dial score matches the sum of the per-category points exactly. The computed score is also confirmed to be saved with the post and shown in the post list.

---

## [2.66.50] - 2026-08-21  ·  _Patch_
**Newsletter: campaigns now send themselves**

### Improved
- The whole subscription pipeline was audited end to end on a live site: sign-up protections (honeypot, rate limit, spam filter, mail-bomb cap, address-disclosure parity), double opt-in with token rotation, one-click unsubscribe headers, open/click counters with signed links, and bounce pre-flight all verified working.

### Fixed
- Newsletter campaigns only went out while an admin kept clicking "send next batch", or on servers with a manually configured cron job; on a typical installation a campaign larger than one batch - and every automatic new-post notification - sat in the queue forever. The queue is now processed automatically: the built-in scheduler drains it in small batches as the site gets visits, and the server cron (where present) drains it in full - with row-level locking so the two never send the same email twice, and nothing is sent while the newsletter is disabled or the plugin is deactivated.

---

## [2.66.49] - 2026-08-21  ·  _Patch_
**Visual theme audit: readability and dark-mode fixes**

### Fixed
- Every theme was rendered in a real browser in both light and dark mode and measured for text readability; unreadable spots were corrected across nine themes - badge and button text on bright brand colors, faded date/muted text, table-of-contents boxes and post cards that stayed white in dark mode, a newsletter band whose white text vanished on its yellow gradient, and an oversized content image that forced horizontal scrolling.
- When you pick a light brand color in the customizer, badge/button text on that color now switches to dark automatically (and link-style brand text is deepened just enough to stay readable) instead of staying white and disappearing.
- The travel theme's default menu no longer links to pages that don't exist on the site; "Destinations/Tips" entries appear only when a matching category exists and point straight to it.
- The shared sidebar widgets (tags, categories, recent posts) now stay readable in dark mode on every theme, even when a theme doesn't define its own dark palette for them.

---

## [2.66.48] - 2026-08-21  ·  _Patch_
**Theme audit: broken-image safety net + graceful demo-media fallback**

### Added
- A new deep theme audit exercises all 13 themes across eight page types each - checking rendering, single H1, canonical tags, encoding, leaked shortcodes, layout-section contracts and every referenced asset. All 517 checks pass on both an English and a Turkish site.

### Improved
- The travel theme's showcase images (front-page slider, about page, archive banners) now appear only when the files actually exist on the installation; sites without the demo media pack get a clean dark banner instead of broken image icons.

### Fixed
- Content written on a development machine could carry "localhost" image addresses into the live site, showing readers broken images (one live post was affected and has been repaired). Rendering now silently rewrites such development addresses to the site's real address - only inside image and link attributes, so articles that mention localhost in their text or code samples are untouched.
- The finance theme linked an apple-touch icon file that doesn't ship with the theme, producing a broken request on every page; the icon already comes from the site's central favicon pipeline, so the stray link was removed.

---

## [2.66.47] - 2026-08-21  ·  _Patch_
**Site Versions screen + lasting analytics history + cleanup**

### Added
- License server: a new "Site Versions" screen lists every licensed installation that checks in with the update server - its domain, last reported version, PHP version and last-seen time - and flags at a glance which sites are up to date, which are running behind, and which have gone silent for two weeks. Check-ins are recorded only for valid licenses actively bound to the reporting domain.

### Improved
- Analytics: the daily trend chart now also reads the permanent daily summaries, so date ranges older than the raw-data retention window (90 days by default) show real history instead of an empty chart. The summaries had been collected all along but were never displayed.
- The demo site now applies updates automatically every day and its nightly reset preserves that setting, so the public demo always showcases the current release.

### Fixed
- Eight plugins registered an admin-menu hook that the panel never fires; the dead registrations were removed (menu entries continue to come from the panel's own list, nothing visible changes).
- The internal schema check misread SQL comments and nested data blocks, hiding real columns and reporting phantom ones; with the parser fixed and three schema reference files brought up to date, the known-issues backlog dropped from twelve to zero.

---

## [2.66.46] - 2026-08-21  ·  _Patch_
**General audit: silent log flood stopped + plugin registration repair**

### Improved
- Four plugin distribution tools were missing two installations from their target lists, so future fixes for those plugins would silently skip them; the lists were completed (the same gap was fixed for the SEO panel earlier).

### Fixed
- The admin dashboard queried social and push-notification tables even on installations where those plugins were never activated; the page rendered fine, but every single dashboard visit silently appended errors to the database log (one installation had accumulated 47,000 lines). The dashboard now checks the schema first and simply shows zeros, and it also adapts to older social-queue schemas instead of failing.
- The Google Console plugin's activation script used a wrong column name when registering itself, so it logged an error on every update and could fail to register on a fresh site; the column name was corrected.
- Two internal quality checks had fallen out of date after recent changes (quiz answer response and content-filter wiring) and reported false alarms; they now verify the actual behaviour instead of exact source text, and five already-resolved records were cleaned out of the schema check's known-issues list.

---

## [2.66.45] - 2026-08-21  ·  _Patch_
**Both languages everywhere: 10 themes + admin panel fully TR/EN**

### Added
- A live bilingual audit tool now logs into the panel and crawls the critical admin screens and public pages of every site in BOTH languages, catching raw dictionary keys, Turkish text in English mode and English text in Turkish mode - 140 fleet checks and 45 deep checks all pass.

### Fixed
- Around 1,100 hard-coded interface strings across ten themes (travel, pets, finance, minimalist, recipes, crypto, tech, entertainment, health, starter) now follow the site language: comment forms, newsletter boxes, search, 404 pages, pagination, reading time, share labels and screen-reader labels all render in Turkish on Turkish sites and English on English sites.
- The admin panel now honours the admin language setting consistently: the login screen tagline, every date (month names were printed in Turkish even in the English admin), the media upload box and the license screen no longer mix languages.
- Thirteen dictionary entries that displayed their internal key instead of text (e.g. the date filters on the Posts screen) and nine English dictionary entries that contained broken Turkish text (e.g. the login subtitle) were repaired in both languages.
- A site language saved as a regional code like "en-US" was silently falling back to Turkish; regional codes are now normalised, so an English site no longer renders a Turkish interface.
- Two sites were running theme copies months behind the product (missing every rollout since the layout engine); all fleet theme copies are now byte-identical with the product and a new sync tool keeps them that way.

---

## [2.66.44] - 2026-08-21  ·  _Patch_
**SEO: AI visibility audit (llms.txt + AI crawler policy)**

### Added
- SEO Health Check gained an "AI Visibility" group: it now verifies that llms.txt and llms-full.txt (the site summaries ChatGPT, Claude and Perplexity read) are actually being served, summarises your AI crawler policy (how many of the 13 known AI bots are allowed), and confirms the live robots.txt really reflects that policy - so a stray static robots.txt file can no longer silently override your choice.

### Fixed
- Advanced SEO propagation lists were completed: the plugin's activation file joined the fleet sync list and two installations missing from the dedicated sync tool's target list were added, so future panel fixes reach every site instead of silently skipping some.

---

## [2.66.43] - 2026-08-21  ·  _Patch_
**Audience (CRM): export a segment, faster counters, tighter access**

### Added
- Each saved segment now has its own "Export CSV" button, so you can download exactly the contacts a segment covers in one click - not just the whole list.

### Improved
- The audience summary counters (total plus one per source) are now computed in a single database pass instead of five separate scans, so the Audience screen stays fast on large contact lists.

### Fixed
- The admin-only access check on the Audience screen is now unconditional, closing a theoretical gap where the contact list (personal e-mail addresses) could have been reachable by a lower-privileged user if the code were loaded differently.

---

## [2.66.42] - 2026-08-21  ·  _Patch_
**Social: non-blocking Instagram/Threads publishing + Pinterest image fix**

### Fixed
- The per-post Pinterest image field in the editor now saves. It was posting to an address that had no route, so the value was silently dropped - the pin image you set was never stored.
- Publishing a photo, story or carousel to Instagram - and a post to Threads - no longer holds a worker busy waiting for the platform to finish processing. Ready posts go out immediately; ones still processing are picked up on the next pass, the same way Reels already worked. Before, a single post could tie up a worker for up to half a minute.
- When a social post succeeds, its remote post id and publish time are now recorded on the queue entry itself (not only in the log), so the published-at time and a link back to the post are available.

---

## [2.66.41] - 2026-08-21  ·  _Minor_
**Recipe card: servings scaler, card image fix, sturdier rich results**

### Added
- Recipe cards now have a servings adjuster: readers tap − / + to change the number of servings and the ingredient amounts scale automatically. Whole numbers, decimals and fractions (½, 1½, 1/2) are all handled and shown back as neat fractions; anything that isn't a plain amount ("a pinch", "2–3") is left untouched.

### Fixed
- A recipe with only a cover image (no separate step photo) now shows that image on the card. Before, the card's image was computed but never displayed unless a separate process photo was set, so many cards appeared with no picture.
- The recipe's star-rating rich result is now emitted only when the rating is a real number within range and has at least one vote - a stray or out-of-range value could previously invalidate the whole recipe rich result in Google.
- A recipe with an unreadable publish/update date no longer stamps the structured data with a 1970 date; the field is simply left out instead.
- Prep/cook/total times written with a day component (for long-rested recipes) are now counted correctly instead of reading as zero.

---

## [2.66.40] - 2026-08-20  ·  _Patch_
**Quizzes: fairer scoring, answer explanations, cleaner personality results**

### Fixed
- A question with more than one correct answer is now scored fairly: picking any of the correct answers counts as right. Before, only one of them was accepted and a reader choosing an equally-correct answer was marked wrong.
- The "Show explanation" option now actually works - when it's on, each question's explanation appears in the results review after finishing. It had no effect before.
- The "Auto-scroll" option now works too: moving to the next question gently scrolls the quiz back into view, which helps on phones. It was also previously inactive.
- Personality quizzes no longer show a "3/10 correct" score or right/wrong marks - those don't apply to result-based quizzes, so now only the result card is shown.

---

## [2.66.39] - 2026-08-20  ·  _Patch_
**Plugin review, round four: social, forms, CRM, analytics**

### Improved
- Social & Video: YouTube uploads use a tighter per-chunk timeout so a single slow chunk can no longer tie up a worker; the upload simply resumes where it left off.
- Analytics: the tracking beacon no longer re-checks the database structure on every single page view - it only sets things up if something is actually missing.
- Audience (CRM): segment sizes are now counted directly in the database instead of loading every matching contact into memory, so the Segments screen stays fast on large lists.
- A/B tests: a winner is now declared only once every variant has reached the full sample size, matching what the screen tells you to wait for.
- Forms: spam submissions can no longer grow without bound - only the most recent are kept per form.

### Fixed
- Social: the connected app's client secret is now stored encrypted, matching how access tokens are already protected.
- Video Studio: the 90-second limit is now enforced on the server too, so an over-long video can't slip through and be rejected by Instagram - you're asked to shorten the script and re-render instead.
- Contact form: on older installs, clicking "Spam" on a message could silently lose it; the message list now repairs the underlying field first so the message is safely kept.
- Forms: dropdown / radio / checkbox answers are now validated on the server against the defined options, so a made-up value can't be slipped past the form.

---

## [2.66.38] - 2026-08-20  ·  _Patch_
**Plugin review, round three: push notifications, downloads, AdSense checker**

### Improved
- AdSense readiness checker: the scan no longer loads every post into memory at once, so it runs reliably on sites with thousands of posts.

### Fixed
- Push notifications: the list of trusted push services is now matched strictly, so a look-alike address (a domain merely ending in a trusted name) can no longer register and receive your notifications, and only secure addresses are accepted.
- Push notifications: publishing a post no longer waits for every subscriber to be notified before the save completes - the save finishes at once and notifications are sent right after, within a time budget so a large subscriber list can never stall or crash the publish.
- Downloads: a download link with a set limit can no longer be pushed past its limit by firing several downloads at the exact same moment.
- Editorial calendar & recipes: the admin permission check on these screens is now unconditional, closing a theoretical gap where it could have weakened if the code were loaded differently.

---

## [2.66.37] - 2026-08-20  ·  _Patch_
**Plugin review, round two: quizzes, Google, recipes, Cloudflare**

### Improved
- Google: the plugin no longer re-checks its database structure on every admin page load - it does so only once per version.
- Cloudflare: clearing the cache after you publish or edit a post no longer holds up the save while Cloudflare responds - the save finishes immediately and the purge runs right after.

### Fixed
- Quizzes: a page containing an embedded quiz could fail to load because the view counter had nowhere to record to. The counter now has its place, is added automatically to older sites, and can never take a page down again.
- Quizzes: a published quiz now has its own shareable page, so the "View" link in the admin opens the quiz instead of a "not found" error.
- Quizzes: the WordPress importer now refuses image and page addresses that point back into the server's own network, and verifies the remote site's certificate.
- Google: the "automatically notify Google when new content is published" checkbox now genuinely turns the feature on - before, it looked enabled but every submission was quietly refused.
- Google: the manual "submit for indexing" action now only accepts addresses on your own site.
- Recipes: a recipe with no usable image no longer publishes structured data that Google would reject - the recipe rich-result is emitted only when it will actually validate.
- Cloudflare: applying the recommended security rules can no longer wipe your own custom firewall rules if reading the current rules momentarily fails - the change is aborted instead.

---

## [2.66.36] - 2026-08-20  ·  _Patch_
**Plugin review, round one: safer AI images, newsletter and notifications**

### Improved
- Web notifications: subscriber records are handled more efficiently, without needless database work on every visit.

### Fixed
- AI images: a picture returned by the image provider is now downloaded only from a safe public address; an address that points back into the server's own private network is refused.
- AI images: when generation fails, the error message no longer risks showing your API key - the key is now hidden.
- AI images: if the daily image limit can't be read for a moment, the system now stops generating rather than continuing without a limit, so you are never billed past your cap by accident.
- Newsletter: an email template you edited by hand is no longer overwritten by an update - only templates you never touched are refreshed.
- Newsletter: the weekly digest is now sent only once even if two runs happen to start at the same moment.
- Newsletter: the sign-up form no longer reveals whether an address is already on the list - the reply is the same either way.
- Web notifications: the subscribe endpoint is now protected against being flooded with fake entries.
- Stories: reaction counts now change only from a genuine visitor tap, and a reaction sent from another site is ignored.

---

## [2.66.35] - 2026-08-20  ·  _Patch_
**Video Studio: 90-second cap so videos stay Reels-eligible**

### Improved
- Studio videos are now capped at 90 seconds. Instagram only places videos of 90 seconds or less in the Reels tab; a longer one would post as an ordinary video instead. The narration is already about a minute, so this only affects manually lengthened scripts - and when it does, both the picture and the sound are trimmed at the same point, so the file really stays within the limit. The script step notes the limit as you type.

---

## [2.66.34] - 2026-08-20  ·  _Patch_
**Video Studio: sturdier YouTube and Instagram publishing**

### Fixed
- A Reels or Shorts upload that got stuck while the platform was still processing it could keep polling for up to a day. Such a job now gives up after a reasonable window and is marked failed, so one stuck upload no longer ties up the publishing queue or the daily quota.
- A video scheduled for a future time is no longer mistakenly timed out because of the wait before its scheduled moment - the timeout window now starts from the scheduled time, not from when the job was created.
- The full multi-step publishing flow for both platforms - Instagram's create / wait / publish sequence and YouTube's resumable upload that continues after an interruption - was verified end to end, including recovery when a connection drops or a session expires.

---

## [2.66.33] - 2026-08-20  ·  _Patch_
**License security hardening**

### Fixed
- The admin license screen now shows only a masked version of the license key instead of the full value.
- License activation and deactivation now require an admin login on every install, including freshly installed sites that do not yet have an active license.
- Demo-license validation now relies on the site's configured address rather than a value taken from the request, so activation stays tied to the real domain.
- Premium features, plugins and themes now follow the installed edition: a paid package (already purchased to download) keeps everything unlocked even if its token lapses, while the free package is correctly limited.
- The update-download endpoint now rate-limits per address and only responds to expected origins.

---

## [2.66.32] - 2026-08-20  ·  _Minor_
**New: Video Studio - turn posts into narrated Shorts and Reels**

### Added
- Video Studio (in the Social plugin): pick a post and the studio writes a ~60-second narration script in your site's language, reads it aloud with a natural AI voice (30 voices, Turkish included - uses your existing Gemini key's free tier, so it costs nothing), and renders a 1080×1920 vertical video with your post's images, animated captions and your site's name - right in your browser. No server video software is needed, so it works on ordinary shared hosting; rendering requires Chrome or Edge.
- One-click publishing to YouTube Shorts and Instagram Reels through the existing social queue, with retries and rate limiting handled for you. Instagram connects with your own Meta app in development mode - publishing to your own account needs no app review. For YouTube, connect your own Google Cloud app; note Google locks videos from unverified API projects to private, so until you complete Google's verification the studio's "Download + open YouTube Studio" button is the recommended path - it saves the video, copies the title and description to your clipboard and opens YouTube Studio, making manual upload a 30-second task.
- Every text the studio produces - narration, YouTube title and description, Instagram caption, hashtags - is fully editable before anything is voiced, rendered or published. A "draft job" can be opened automatically whenever you publish a post, so fresh posts wait for you in the studio.

---

## [2.66.31] - 2026-08-20  ·  _Patch_
**Comments and the contact form: lost messages found their way back**

### Fixed
- On the Personal theme the contact form posted to an address that did not exist: every message a visitor sent ended in a 404 and was never stored anywhere. The address now reaches the protected handler, and when JavaScript is off the visitor is brought back to the page with a clear "received" or "failed" notice instead of a raw code screen.
- On the Entertainment theme comments were broken twice over: approved comments were never shown (the list pulled in a file that did not exist), and a signed-in reader's comment was always rejected asking for a name the form never collects. The list renders again and the handler now fills in the reader's name and email from their account.
- On eight of fourteen sites the spam capture log still had an old table layout, so every catch failed silently: blocked bots left no trace, the admin screen showed zero blocks, and the "repeat offender" signal never fired. The table now completes its own missing columns on first use.
- Thirteen themes' comment forms used a spam-trap field literally named "website" (one theme even added "phone"). Browsers recognise those names and auto-fill them - and a real reader whose browser did so had their comment silently thrown away. The trap fields now use a neutral name browsers ignore.
- Every comment and contact submission was counted twice against the flood limits, so the caps the admin configured were effectively halved.
- All three settings on the contact form panel were dead: the recipient address was saved but notifications kept going to the general address, the custom success message was never shown, and the auto-reply was never sent at all. All three now do what the screen says - auto-replies also carry a once-per-hour-per-address brake.
- The site-wide comments feed now includes only comments from published, public posts. It is also reachable now: the feed advertised its own address but the address had no route and bounced to the home page.
- The comment moderation screen and the panel reply endpoint now require full moderation permission, not just any signed-in account.
- A reply written from the panel did not update the post's comment counter, and the person being replied to never got the "someone replied to you" email even when that notification was switched on.
- Comment notification emails were always in Turkish, even on English sites; they now follow the site language. The contact form's success and error notices also had no colour in themes without their own styling.

---

## [2.66.30] - 2026-08-19  ·  _Patch_
**A/B tests: the numbers are now real visitors' numbers**

### Fixed
- A/B test results counted search engines and automated crawlers as if they were readers: every crawl added impressions, and a crawler following the conversion link added conversions. A test could crown the wrong winner on traffic no human ever saw. Crawlers still see the page content as before, but they no longer touch the statistics.
- On a site installed in a subfolder, a conversion goal written as a plain path ("/contact") redirected the visitor to the server's root instead of the site's own page - usually a 404. Plain paths now resolve against the site's own address.
- Behind services like Cloudflare, every visitor appeared to arrive from the same address, so which variant a visitor saw depended almost entirely on their browser make - most people got the same variant and the split was badly lopsided. The variant assignment now uses the visitor's real address when a trusted proxy provides it; sites not behind a proxy are unaffected.
- Turning a plugin off left its placement codes ("[ab id=3]", "[form id=5]"…) sitting in the middle of published posts as raw text for every reader. Leftover placement codes from an inactive plugin are now removed from the page.
- Plugin placement codes also leaked as raw text into the RSS, Atom and JSON feeds, because feeds deliberately skip the plugin rendering step. Feeds now clean them out at the source.

---

## [2.66.29] - 2026-08-19  ·  _Patch_
**Analytics: the settings on the screen now actually do something**

### Improved
- Every page of every site ran three table-creation statements and nine setting inserts before rendering, on every single request. That check now happens once and remembers the answer; the admin screens still repair themselves on demand.

### Fixed
- The analytics master switch did nothing. Turning tracking off left the counting script on every page and the receiving endpoint still wrote every visit to the database, even though the screen said no data would be collected. The endpoint that receives visits now reads the settings before it stores anything, so off means off. The excluded-IP and excluded-path lists were dead in the same way and now work too.
- The free edition collected visitor data with no way to see it and no way to stop it: the analytics screens are not part of that package, but the counting script and the receiving endpoint were. Neither runs now unless the analytics module is installed.
- Any other website could post fake visits to the receiving endpoint from a visitor's browser and skew the reports. Requests that identify themselves as coming from somewhere else are now refused.
- Every comparison figure was biased upward. "7 days" actually measured eight calendar days and compared them against a seven-day span, so the up-and-down badges on the cards flattered the current period on every range. Both windows are now the same length.
- The same page was counted several times over: an address with "?page=2" or a campaign tag on the end became its own row in the most-viewed list. Addresses are now reduced to the page itself, for existing history as well as new visits, and web-encoded characters in Turkish addresses are decoded so they read normally and match the right article.
- Daily totals were being lost for good. The receiving endpoint and the housekeeping task both rotate the daily privacy key, and whichever got there first made the other skip that day's summary - one site had summaries for only 42 of its 83 days. Summarising no longer depends on the key, and missing days are recomputed from the raw records that are still within the retention window.
- Analytics silently collected nothing on installations where the first database file the endpoint found was not the one in use - it gave up instead of trying the next one. It now uses the first connection that actually works.
- The bounce rate loaded every visit session of the selected period into memory to count them; on ninety days of a busy site that is tens of thousands of rows for a single percentage. The database does the counting now.
- A malformed address in the browser bar ("?range[]=x") crashed the analytics screen with a server error.
- Saving the analytics settings and then refreshing the page submitted the form again.

---

## [2.66.28] - 2026-08-19  ·  _Patch_
**Advanced SEO panel: tools that had quietly disappeared are back**

### Improved
- Long tool tables no longer scroll inside their own frame. The panel measures the tool it is showing and grows to fit, so the slug repair and content SEO lists - hundreds of rows - scroll with the page instead of trapping a second scrollbar inside it.

### Fixed
- The heading hierarchy screen could not be opened from anywhere in the panel. It lists every published article whose headings start at the wrong level and fixes them in one click - on a test site it had findings for two hundred articles - but when the SEO tools were gathered into a single panel, this one screen was left off the menu, and the panel hides each tool's own tabs. It is now a module of its own, under Content.
- On installations where the Advanced SEO plugin is switched off, eight tools became unreachable: the SEO overview, heading fixer, content optimiser, internal linking, featured images, slug repair, orphan content and the year updater. They were removed from the main menu when the panel took over as their single entry point, so switching the panel off left the files installed and invisible. Five sites were in exactly that state. The menu now falls back to an "SEO Tools" entry whenever the panel is unavailable.
- The panel listed every tool it knows about, whether or not that screen exists in the installation at hand. A missing screen produced an empty white frame with no explanation, because a page that is not found says nothing inside a frame. The panel now lists only the tools it can actually open.
- Fixes to the panel screen itself never reached existing sites: the update tool carried the plugin's code but not the page that draws it. It is now on the list.

---

## [2.66.27] - 2026-08-18  ·  _Patch_
**Critical: the installer failed on its final step**

### Fixed
- New installations failed at the last step of the wizard. The installer carries its own copy of a small helper for reading PHP size limits, and the core gained a function with the same name on 7 August - so the moment the wizard loaded the core to finish setting up, PHP refused the duplicate and the install stopped with a server error. The installer's copy now has its own name, which also keeps its behaviour independent of the core's version. Anyone who downloaded the package between 7 and 18 August should download it again.
- The end-to-end install test that would have caught this now runs against the packaged installer, and its error detection no longer trips over the words "server error" appearing inside a script comment - a false alarm that masked whether the page was actually broken.

---

## [2.66.26] - 2026-08-18  ·  _Minor_
**Article pages stop being dead ends, and the ad-readiness panel now sees template repetition**

### Added
- Shared sidebar modules - categories, topics and recent posts - that any theme can use without carrying its own copy. A theme that ships its own version keeps it; the shared one only fills the gap.
- Three new checks in the ad-readiness panel, covering what it could not see before: how much of the site shares one title pattern or one section skeleton, how many posts run without a single image in the body, and whether a large batch of posts was published on one day. These are the traits that make a site read as machine-produced regardless of how well each article is written.

### Fixed
- One theme had its tag list switched off in code. The line dated back to when tag pages returned “gone”, and it was never revisited after those pages started serving again - so a site whose every post carried tags published not a single tag link. The list is back.
- Three themes never printed tags at all, although most of their posts were tagged. An article that ends without a single onward link is a dead end for the reader and for a crawler alike.
- The personal theme shipped its category, tag and recent-post modules switched off, so the sidebar of an article carried three links in total. The same article rendered by the theme that did get ad approval carries thirty-nine. The modules are on by default now.
- The travel theme's article rail held only a table of contents, share buttons and a back-to-top button; the theme's own richer sidebar was never included on article pages. Category, tag and recent-post navigation now sits in the rail.

---

## [2.66.25] - 2026-08-18  ·  _Patch_
**Image dimensions everywhere, and archives now list their posts in structured data**

### Added
- Category, tag and author archives now publish the list of posts they show as structured data. The page already declared itself a collection, but never said what was in it; the list is built from the same query the theme uses, so it cannot drift from what a visitor sees.

### Fixed
- Resized image variants never received width and height. The lookup stripped the size suffix from the filename but removed the file extension along with it, so the name it searched for could never match a stored one - a comparison that could not succeed by construction. Every related-post card and listing thumbnail was therefore published without dimensions, and those are the most numerous images on a page: each one shifted the layout while it loaded. Sizes now come from the file itself, so the variant reports its own true dimensions.
- Author avatars and site logos were skipped entirely. They are not stored in the media library, so no size was ever known for them, and an avatar can appear half a dozen times on a single article. They are measured now - layout treatment for them stays unchanged, only the dimensions are added.
- The featured image went into the structured data without dimensions on sites whose images predate the media library, even though the in-content images had them. That is the one image search engines look at first.
- The single post page now declares its author and section to social networks as well. Publication and modification times were already sent; the author was only in the structured data, so shared links carried no author attribution.

---

## [2.66.24] - 2026-08-17  ·  _Patch_
**API settings: quotas now apply to content generation, and usage statistics finally count it**

### Added
- The API tab now opens with the automation entry points it is named after: a link to the REST API keys used by n8n, Zapier or your own script, and one to the ready-made n8n workflows. Both had moved to other screens with no way back from here.
- Each AI setting now states what it governs - which calls a quota covers, that the token limit applies to analysis rather than article length, and what the cache window actually caches.

### Fixed
- The daily and per-account AI quotas were only applied to SEO analysis. Article generation - the path that actually spends most of the tokens - ignored them completely, so a site set to 200 calls a day could make thousands, and on a paid provider that lands straight on the owner's bill. Both quotas now cover every AI call, and the screen shows how much is left.
- The usage statistics counted the same narrow path, so most sites saw zeros no matter how much they generated. Every generation call is now recorded with its provider, model, token count and duration.
- The temperature slider did not reach article generation either: that code carried a fixed value and the setting only affected analysis. The configured value now applies everywhere it is accepted.
- The API key test endpoints now require an administrator account, matching the screen that calls them.
- The model field accepted an empty value and stored it, which left every later request pointing at no model at all - generation failed with nothing on screen to explain why. Empty and malformed values now fall back to the saved model.
- The default provider field accepted any text. An unrecognised value made the site report "no AI key connected" while the key sat there saved.
- Choosing a provider hid the other providers' key fields, and they could not be reached again without reloading - even though keys are stored per provider and several can be filled in. Nothing is hidden now; the default provider is marked instead.
- With a provider other than Gemini selected, the panel claimed the integration was off and asked for a Gemini key although generation was working. The status now follows the provider actually in use.

---

## [2.66.23] - 2026-08-17  ·  _Patch_
**User management: lockout protection, account status and a single password rule**

### Added
- Accounts can now be deactivated instead of deleted. The account status was stored and enforced everywhere - an inactive account cannot sign in and is hidden from author pages - but there was no way to set it from the panel, so the only way to stop someone from signing in was to delete their account along with everything attached to it.
- Locked accounts can be released from the user's edit screen. After five failed sign-in attempts an account locks for fifteen minutes, and the counter only cleared on a successful sign-in - so someone who could not remember their password stayed locked out with no way for an administrator to help. The current lock state and the failed-attempt counter are now shown, with a control to clear both.
- The user list now marks inactive, banned and locked accounts, so "why can't I sign in?" has a visible answer.

### Fixed
- The last administrator could lock themselves out of their own site. Changing your own role to subscriber, deactivating your own account or deleting the only administrator was accepted without a word - and afterwards nobody could reach user management again, with no way back except editing the database by hand. All three paths are now refused while no other active administrator remains.
- The role field accepted any value that was posted. A value outside the four known roles silently emptied the role - leaving an account that could sign in but had no permissions at all - and on databases in strict mode it broke the save outright. Role and status are now checked against their allowed values.
- Usernames were stored exactly as typed, including spaces and slashes, even though the username is also the author page address. A username can no longer be set to an e-mail address either: the sign-in screen accepts both a username and an e-mail, so the two would collide.
- Changing a username left the old author page as a dead address; it now redirects to the new one, the same way category addresses already did.
- The user screen enforced no password rule at all - "123" was accepted. Both the user screen and My Profile now apply one shared rule: at least eight characters with a letter and a digit, and obvious passwords are refused.
- Changing a password now also ends that account's "remember me" session on both screens, so older browser cookies stop working immediately.
- With a role filter active, the "All" tab showed the filtered number rather than the total, and paging through search results silently dropped the search.
- Deleting a user left their avatar file behind on disk.

---

## [2.66.22] - 2026-08-17  ·  _Patch_
**Spam Protection screen rebuilt, and its settings now save reliably**

### Fixed
- The Spam Protection screen was built with a layout system the admin panel does not use, so none of its structure applied: the four summary figures stacked into four full-width bands down the page, the settings sat in a single narrow column, and the icons never appeared. The screen is rebuilt with the panel's own components and now reads as one page: summary cards across the top, settings in the main column, quick actions and blocked addresses alongside.
- A status line at the top now states plainly whether protection is on. Every threshold on the page is meaningless while the master switch is off, and nothing on the old screen said so.
- Turning protection off was never saved: the screen decided the switch's state from the presence of the field rather than its value, so the setting stayed on no matter what was chosen.
- Turning the master switch off also erased the thresholds underneath it - link limit, submit time, flood caps all fell back to factory numbers, because disabled fields are not submitted by the browser and the screen treated a missing field as a request to reset. A missing field now keeps the saved value.
- Out-of-range values were stored as typed; they are now kept within the limits the screen advertises.
- The minimum submit time was an admin setting the guard did not read: the screen could say five seconds while the server decided at three. The configured value is now the one that applies.
- Spam catches were being written to a table that some installs never had. The repair routine existed but was never called from anywhere, so on those sites every caught bot vanished without trace and the screen reported nothing. The table is now created on demand and the write is retried.
- Several English labels on this screen showed placeholder text generated from their internal names; they have been written properly. Two Turkish descriptions described the wrong thing.

---

## [2.66.21] - 2026-08-17  ·  _Patch_
**Spam protection: one shared surface for every public form**

### Added
- Public forms now share a single anti-spam surface. Comments, the contact form, the newsletter box and the form builder each had their own hand-built protection, and they had drifted apart. One component now renders the hidden protection fields and one function runs the shared checks, so a new form is protected by construction rather than by remembering to repeat the work.

### Improved
- Bot catches are now recorded. Honeypot hits, instant submissions and flood blocks were silently discarded on the comment channel, so there was no way to tell working protection from absent protection; they are logged now.

### Fixed
- The timing check that catches instant bot submissions was inactive on five themes and the newsletter box, because the field it reads was never rendered there; one theme's comment form had no honeypot at all. Every public form now carries all three protection fields.
- The newsletter box never sent its hidden fields at all: the script assembled its own payload from just the e-mail address, so the honeypot on that form could never trip. The whole form is submitted now.
- Messages flagged as spam by the contact form were stored with an invalid status, because the column had never been extended with a spam value. They appeared in no folder - including the ones caught by mistake, which is exactly what the spam folder exists to prevent. The column is repaired automatically and previously mis-stored messages are recovered.
- One theme's comment form posted to an address that does not exist, so signed-in readers' comments went nowhere.
- Comment length limits counted bytes rather than characters, so Turkish text was measured incorrectly - a long comment could be refused while a single-letter name passed. Both channels now measure the same way.
- Names and subjects accepted line breaks, which single-line fields should never carry; the value is now cleaned on the way in.

---

## [2.66.20] - 2026-08-16  ·  _Patch_
**Tags no longer lead nowhere, and images declare their size**

### Fixed
- Tag links led to a bare “410 Gone” screen. Themes show tags in several places - under the article, in the sidebar cloud, on archive and search pages - but tag pages were only served when tag archives were switched on, which they are not by default. Every tagged article therefore carried several dead internal links, and a reader who clicked one landed on an unstyled error page. Tag pages are now always served with the site's own design; the setting decides only whether search engines may index them. With it off they are shown to readers but marked noindex and left out of the sitemap, exactly as before.
- Images inside articles were rendered without their dimensions, so the page reflowed as they loaded - the layout shift that Core Web Vitals measures. Both the article's main image and images inside the text now declare their size, taken from the media library, across every theme. In-text images also load lazily while the leading image stays eager, which is what browsers need for the largest element to appear quickly.

---

## [2.66.19] - 2026-08-16  ·  _Patch_
**Legal pages: updated details now apply, duplicate date and mangled e-mail fixed**

### Fixed
- Correcting your contact e-mail, address or business name and generating the legal pages again left the pages unchanged, still showing the details from installation. The generator kept any page that was long enough, to avoid overwriting text you had written yourself - but that also protected the untouched pages that shipped with the install. The generator now recognises a page you have never edited and refreshes it with your new details, while a page you edited by hand is still kept, and now says so and points to the overwrite option.
- Legal pages showed the last-updated line twice, with two different dates: the generator wrote one into the page text while the theme printed its own. The line now comes from the theme only, and pages that were never edited have the leftover line removed automatically when the Pages screen is opened and during maintenance.
- The last-updated date always showed today, on every theme, even for a page that had not changed in months - a misleading claim on a legal page. It now reflects when the page was actually last saved.
- Turkish spelling correction in the generated text ran across the whole page, including e-mail addresses and links, so an address such as iletisim@example.com could be rewritten into an invalid one. Addresses and links are now left untouched while the surrounding text is still corrected.

---

## [2.66.18] - 2026-08-16  ·  _Patch_
**Media: half-rendered screen on an empty library, and file types**

### Fixed
- The media library stopped rendering half-way down the page whenever the library was empty - which is exactly the state of a brand-new site. The file counters are produced with SQL sums, and a sum over zero rows is empty rather than zero; feeding that empty value into the counter text raised an error that ended the response early, so the page arrived without its grid, upload button or closing markup. The counters are now normalised to zero, and the translation layer no longer lets an empty value end a page.
- Every uploaded file was recorded as an image, whatever it was: PDFs, documents, spreadsheets, archives and text files all carried the image type in the library records. The type is now derived from the file itself, and existing records are corrected once during routine maintenance.
- The Video tab listed the entire library instead of videos, because that tab had no filter of its own. Video and audio now filter correctly, the Documents tab no longer mixes media files in, and the item count matches what the tab actually shows.

---

## [2.66.17] - 2026-08-16  ·  _Patch_
**Built-in pages: stable dates instead of a false freshness signal**

### Fixed
- Pages served from a theme template rather than a stored record announced the current moment as their publish and modification date, so the structured data changed on every single request - two requests three seconds apart reported two different timestamps. Search engines were told the page had just been edited every time they fetched it. These pages now carry a stable date taken from the template that produces their text, so the date only moves when the text actually changes.
- The same pages were listed in the sitemap with today's date every day, the same "permanently fresh" signal the homepage and category listings were corrected for earlier. Their sitemap entry now uses the same stable date.

---

## [2.66.16] - 2026-08-16  ·  _Patch_
**Pages: duplicate legal URLs, sitemap gaps and SEO visibility**

### Improved
- The legal page status table now shows how each page actually appears to search engines: its canonical address, whether it is indexable, whether it is in the sitemap, and its meta description length - with a plain-language note when something needs attention.

### Fixed
- Legal pages served from the theme template - the default state of a fresh site - answered on both their Turkish and English addresses with identical content, and each address declared itself canonical. Measured: /privacy and /gizlilik returned the same page byte for byte as two indexable URLs. Every alias now collapses onto one address per document, chosen by the site language, exactly as it already did once a page existed in the CMS.
- Those same pages were missing from the sitemap: live, indexable, but never submitted, because the sitemap only listed pages stored in the database. Privacy, terms, cookie policy, disclaimer, about and contact are now listed whenever they are served, and a page stored in the CMS replaces the built-in entry instead of being listed twice.
- Legal, about and contact pages served from a theme template carried the site-wide meta description - the same sentence as the homepage - because the route never handed the page's identity to the theme. Each now carries its own description; verified across every theme.
- The legal page editor screen answered with a server error on every install: it queried a table that belongs to the jekcms.com marketing site and does not exist in the CMS. The address now redirects to the page it was meant to open.
- Generated legal pages calculated reading time with a counter that splits Turkish words, inflating the estimate by roughly 40%.

### Security
- The Pages hub now requires the page-editing capability. It previously checked only that someone was signed in, which gave accounts holding lesser roles more reach over published legal text than intended.

---

## [2.66.15] - 2026-08-16  ·  _Patch_
**Menus: second menu could not be created, plus icon support**

### Added
- Menu items can carry an icon (emoji), set next to the title in the menu editor and shown in every theme's navigation.
- Menu items whose parent was removed used to vanish from the navigation; they are now shown at the top level instead of being silently dropped.

### Fixed
- Creating a second menu failed with a server error. Menus carry a unique slug, but the create/update code never wrote one: the first new menu was stored with an empty slug and every menu after it collided with it. Menus now get a unique slug derived from their name, and existing rows with an empty slug are repaired automatically. Renaming a menu keeps its slug, so nothing that points at it breaks.
- The Tech theme ignored the menu module completely - its header always printed the first five categories, so nothing configured under Menus ever appeared. It now publishes the assigned menu and falls back to categories only when no menu exists.
- A menu assigned to the "Main" location was invisible on every theme, because themes read the "Header" location. "Main" is now treated as an alias of the header location, so existing menus start working without being touched, and the location list only offers what themes actually render.
- When two menus shared one location, which of them appeared was left to chance. The site now consistently shows the older one, and the Menus screen warns that the others stay hidden.

### Security
- Menu links are now restricted to safe schemes: a `javascript:` or `data:` link saved into a menu is stored and rendered as an inert "#".

---

## [2.66.14] - 2026-08-16  ·  _Patch_
**SERP site name: save defect fixed, end-to-end identity checks**

### Added
- SERP Identity Check now verifies the whole live chain Google reads for the site name - homepage reachability and indexability, the title, og:site_name, the WebSite schema name/url/alternateName, the canonical, the favicon, and whether the www variant consolidates onto one host - so a broken link in the chain shows up without waiting for a re-crawl.
- Settings → General now flags a site name that is empty, generic, or a literal copy of the domain right next to the field, since Google falls back to showing the domain in those cases, plus a direct link to the identity check.

### Improved
- The identity check no longer reports internal state rows (plugin schema markers, heal flags, cached audit payloads) as autoload defects - they are excluded by design, so the check can now actually report a clean install and a real defect stands out.

### Fixed
- A setting could fail to save entirely when its stored row lived under a different group label: the settings table keeps `key` globally unique, but the shared save helper looked the row up by group plus key, found nothing, and then tried to insert - hitting a duplicate-key error. The value silently never applied, which for the site name meant search results kept showing the domain. The save path now resolves by key (as the read path already did) and moves the row to the requested group.
- Breadcrumbs on Turkish sites announced the root as "Home" even though the site declared itself Turkish. Google shows breadcrumbs in search results, so the trail now uses the site's own language ("Ana Sayfa").

---

## [2.66.13] - 2026-08-16  ·  _Patch_
**SEO audit: pagination signals and robots consistency**

### Improved
- rel=prev/next pagination links are now emitted centrally for every theme - including the four themes whose headers never passed pagination context.
- Page 2+ of the home/blog feed now carries the page number in its title instead of duplicating page 1's title.

### Fixed
- Out-of-range pagination URLs (?page=N beyond the last page) returned an empty archive with HTTP 200 and a self-referencing canonical - an infinite, indexable space of thin duplicate pages. Every paginated list (home feeds, category/tag archives, author pages, every theme) now returns a real 404.
- The personal theme stamped paginated archive pages with an extra "noindex, follow" robots tag next to the core's "index, follow" - conflicting directives, and search engines pick the restrictive one, silently dropping page 2+ from the index. Paginated archive pages are all indexable again with a single robots tag.
- A per-post robots value saved as plain "index, follow" wiped the core defaults' max-image-preview:large directive, costing those posts large-thumbnail eligibility in Google Discover. Indexable robots values without max-* directives now get the default set appended.
- URLs of non-paginated pages (a single post, a fixed homepage) with a stray ?page=999 served identical content that declared itself canonical - the canonical now keeps ?page only on genuinely paginated templates and consolidates everything else onto the clean URL.

---

## [2.66.12] - 2026-08-16  ·  _Patch_
**AdSense readiness: aligned with current approval criteria**

### Added
- New audit check: the privacy policy is now scanned for Google's "Required content" disclosures - cookie use, the third-party (Google) advertising-cookie statement and the personalized-ads opt-out link. If you rewrote the generated legal pages and dropped these sections, the audit catches it.
- New audit group: ad-click encouragement phrases ("click the ads", "reklamlara tıklayın") are now scanned in titles, slugs and bodies - the clearest program-policy violation there is.
- New sidebar card: applicant requirements (18+ age rule, the 6-month site-ownership rule that applies in some countries, HTML source access).

### Improved
- The consent-banner check now explains the certified-CMP rule accurately: since January 2024, serving ads to EEA/UK/Switzerland visitors requires a Google-certified CMP (IAB TCF) - the built-in banner covers the GDPR baseline but does not replace it; enabling Google's own consent message under AdSense → Privacy & messaging after approval satisfies the rule. The application-day checklist gained the same step.
- The policy-scan pass message now states its honest scope: Google's prohibited-content list is broader (hate speech, misleading health/election claims, deceptive practices) than what pattern scanning can detect.

### Fixed
- Policy patterns containing the Turkish dotless "ı" (e.g. "şifre kırma", "sızma testi") were silently missed in ALL-CAPS titles because uppercase "I" lowercases to "i", not "ı". The scanner now folds both the text and the patterns to a shared canonical form, so case no longer hides a match.

---

## [2.66.11] - 2026-08-16  ·  _Patch_
**Settings audit: SVG hardening in the branding preview**

### Security
- The generated-logo and favicon SVG fields are now sanitized before they are stored and before they are rendered in the branding preview. These are hidden form fields, so a tampered value could previously carry an event handler (e.g. onload) or script into the admin branding screen; the old check only rejected literal <script> tags and the preview printed the markup raw. Legitimate generated logos are unaffected.

---

## [2.66.10] - 2026-08-16  ·  _Patch_
**License & update audit: free-tier update channel repaired**

### Fixed
- Free-tier installations could not install core updates: the server correctly serves the free package, but the signed update manifest only listed the full package's checksum, so the client's tamper check rejected the legitimate free download as a mismatch. The manifest now carries a signed entry for the free package too, and the client accepts either signed checksum - the tamper protection itself is unchanged.
- The update manifest no longer embeds full internal catalog rows (IDs, file paths, changelog text); it now carries exactly the fields clients verify, which also makes the signed payload much smaller.

### Security
- Update availability queries without a license key are now treated as the lowest tier and only see the core release, matching the existing rule for unknown keys.
- The license heartbeat endpoint no longer includes internal error details in its 500 responses outside debug mode.
- The tripwire reporting endpoint now has an IP rate limit, closing an unbounded-log disk-fill vector.
- Expired one-time download tokens are now swept opportunistically instead of accumulating forever.

---

## [2.66.9] - 2026-08-16  ·  _Patch_
**Redirect manager overhaul: 404 suggestion engine revived, URL matching fixed**

### Improved
- Pasting a full URL of your own site as the redirect source now works - the domain is stripped and the path is stored canonically; foreign-domain sources are rejected with a clear message.
- Static-asset 404s (missing images, fonts, bot .env scans) are excluded from the suggestion log so real page URLs aren't buried in noise.
- The redirects table is now self-healing on older installations where it never existed - adding a redirect no longer fails with a generic error, and automatic 301s on slug changes work there too.

### Fixed
- The "Orphan 404s" suggestion engine never received any data: the 404 logger existed but nothing ever called it, so the tab read from a table nothing wrote to. 404s (including theme-rendered ones) are now logged centrally, so the one-click "create 301" suggestions finally appear.
- Redirects with Turkish or other non-ASCII characters in the slug never fired: the browser sends the URL percent-encoded while the redirect was stored decoded, and the two were compared as raw strings. Requests are now normalized exactly like the router normalizes them (decoding, trailing slash, subfolder base path), so /eski-yazı style redirects work.
- Redirects were completely dead on subfolder installations (e.g. example.com/blog): the incoming path carried the folder prefix while the rule was stored without it, and relative targets redirected to the domain root instead of the subfolder.
- Saving a redirect whose target equals its source is now rejected - previously it created an infinite redirect loop in the browser.
- Form resubmission on refresh is gone: actions now follow the POST→redirect→GET pattern, so pressing F5 after toggling a redirect no longer silently toggles it back.
- The "Hits (30 days)" stat actually showed the lifetime hit total of recently-hit rules; it is now split into an honest "Total hits" and "rules hit in the last 30 days".

---

## [2.66.8] - 2026-08-16  ·  _Patch_
**SEO tab: archive indexing controls and Pinterest verification**

### Added
- Archive Indexing panel in Settings → SEO: the thin-content engine that decides whether author and category archives are indexable was always running, but its knobs were hidden. You can now turn author-archive indexing on/off and tune the minimum-post thresholds for author and category archives - meta robots and the sitemap follow the same values, so Google never gets conflicting signals.
- Pinterest site verification field: the meta tag output has supported Pinterest verification all along, but the form only offered Google, Bing and Yandex. The fourth field is now there.

### Fixed
- The “AI bot access” shortcut in the SEO checklist pointed at an anchor that didn't exist on the page, so the click landed at the top instead of the AI bot panel. The anchor now exists and the link scrolls to the right place.
- Archive threshold values are clamped to a sane 1–50 range on save; previously a 0 or negative value silently fell back to a different number than the one shown in the form.

---

## [2.66.7] - 2026-08-16  ·  _Minor_
**Security hardening: 2FA replay protection, backup codes, secret handling**

### Added
- Backup recovery codes: enabling 2FA now generates ten single-use codes shown once. If you lose your authenticator device you can still sign in - no more lockout requiring server access. Codes can be regenerated with a current code.
- Mandatory 2FA policy: a new toggle can require every administrator to use two-factor authentication; admins without it are guided to set it up at login and can't disable it while the policy is on.
- The File Integrity Monitor now shows a distinct “monitoring inactive” state when no manifest has been created yet, instead of falsely reporting “clean”.

### Security
- Two-factor codes can no longer be reused: each 6-digit code is now single-use within its time window (a captured code can't be replayed on another session).
- The reCAPTCHA secret key is now encrypted at rest and is no longer written back into the settings form's HTML.
- Two-factor secrets are now stored encrypted (same protection as mail/API secrets).
- reCAPTCHA on the admin login now fails closed: if Google's verification service is unreachable, login is blocked (comment/contact forms still fail open so real visitors aren't blocked; this is configurable).
- Re-keying an already-enabled 2FA now requires the current code.

---

## [2.66.6] - 2026-08-15  ·  _Patch_
**Mail overhaul: honest delivery status, diagnostic errors, deliverability tools**

### Added
- Every core e-mail (sent or failed) is now logged, and the Mail tab shows a “Recent Sends” panel with per-message errors - failures are finally visible instead of dying silently.
- One-click Deliverability (DNS) check on the Mail tab: verifies the sender domain's MX, SPF and DMARC records - the three most common reasons mail lands in spam.
- A clear warning appears when the sender address and the SMTP account are on different domains (the classic setup that providers treat as spoofing).

### Fixed
- The core SMTP client never checked the server's replies - a rejected recipient (550) or rejected message (554) was still reported as “sent”, so failed contact-form, comment and download-delivery e-mails vanished without a trace. Every SMTP step is now verified and failures carry the server's exact response.
- The “Send test” button used a different mail engine than real notifications - a passing test could hide a broken production path. The test now exercises the same engine your notifications use (and no longer depends on the newsletter plugin being present).
- The admin's PHP mail() / SMTP method choice was ignored by core notifications; it is now honored everywhere, and authless SMTP relays (no username) work.
- Scheduled-task e-mails were sent raw with an empty From header due to a settings-lookup bug; they now go through the same configured engine.
- E-mails now include Date and Message-ID headers, a plain-text alternative part and base64 body encoding (all common spam-score factors), attachments finally work over SMTP, and connections have proper timeouts.

---

## [2.66.5] - 2026-08-15  ·  _Minor_
**Ad manager overhaul: every slot now works, new revenue placements, premium controls**

### Added
- New “End of Article” slot - the ideal spot for an AdSense Multiplex unit, monetizing readers who finish a post. Works in every theme automatically.
- Four previously dead slots now work in every theme with zero theme edits: mobile bottom anchor (with a dismiss button), mobile top banner, sidebar top and sticky sidebar - the core injects them universally.
- Revenue Settings panel: in-content ad interval (every N paragraphs, following the 300–500 word rule) with a per-page cap, lazy loading for below-fold ads (protects Core Web Vitals), a GDPR consent gate that holds custom ad codes until the visitor accepts cookies, and an editor for extra ads.txt lines (non-Google networks/resellers).
- The Banner Manager's [banner id=N] shortcode finally renders on the site - it previously appeared as plain text because no frontend handler existed.
- Slots in the admin are now ordered and badged by earning power (in-article and above-the-fold first), and slots the active theme can't print are labeled clearly.

### Fixed
- In-article ads no longer appear in 3-paragraph posts (a counting quirk made the threshold more aggressive than documented) and never land right before the article-end ads (no stacking).
- The Pets theme printed the in-article ad at the very end of the post, stacked on top of the bottom ad - it now flows between paragraphs like every other theme.
- Ad styles were emitted up to three times per page; now exactly once.
- List ads (in-feed) filled their gaps: Travel archives, search results in five themes and homepages in seven themes now show the between-posts slot.
- Post descriptions in structured data no longer leak raw shortcodes like [banner id=3].
- Deleting a banner now uses a POST request (the CSRF token no longer travels in the URL).
- Side discovery: the spam settings save path called a function that did not exist anywhere - saving spam settings or the auto-blacklist would have crashed. Defined properly.

---

## [2.66.4] - 2026-08-15  ·  _Patch_
**Maintenance cleanup is now actually scheduled**

### Fixed
- A re-audit found that the daily maintenance cleanup (expired cache, rate counters, stale feed/sitemap files, old sessions, log trimming) lived only in a legacy cron script that nothing ever invoked - so in practice none of it ran. It is now wired into the real scheduler body that both server cron and the visitor-triggered fallback execute, with its own 24-hour interval guard. Verified end-to-end: planted stale files were swept, fresh files and still-valid caches were left untouched.

---

## [2.66.3] - 2026-08-15  ·  _Patch_
**Disk hygiene: every cache now cleans up after itself**

### Fixed
- Rate-limit counter files (one tiny file per visitor IP) could pile up indefinitely on hosts where daily maintenance never runs - a real concern on shared hosting with inode quotas. The limiter now sweeps stale counters opportunistically on a small fraction of requests (the same pattern PHP uses for session cleanup), and the daily maintenance covers both counter formats instead of one.
- The daily cleanup used to delete rate counters after just one hour, silently resetting live 24-hour limits; it now waits until a counter can no longer be active.
- Requesting a comments feed for a non-existent post ID now returns 404 without writing a cache file.
- Feeds requested with a custom ?limit are now generated fresh instead of each size writing its own cache file (up to 100 files per feed).
- Stale feed and sitemap cache files left behind by key changes were never deleted; the daily maintenance now sweeps them.
- Expired session files could linger for months on quiet sites (PHP's own cleanup is probabilistic); maintenance now removes sessions past their 30-day lifetime deterministically.

---

## [2.66.2] - 2026-08-15  ·  _Patch_
**Comments in four more themes + newsletter popup fixed to once a day**

### Added
- The Lifestyle, Minimalist and Tech themes now have a full comment section (list with replies, moderation-aware form, spam protection) designed in each theme's own visual language; the Starter theme's dormant comment code was wired up and completed. All four respect the global comments setting and the per-post comment status.

### Fixed
- The newsletter signup popup could reappear on every page: the Finance theme only remembered the popup after the visitor clicked the close button, and the plugin popup reset at midnight. Both now remember the moment the popup is shown and stay quiet for a full 24 hours; subscribers never see it again.
- The Finance popup's subscribe form pointed to a root-absolute address that broke on subdirectory installs.

---

## [2.66.1] - 2026-08-15  ·  _Patch_
**System-wide audit: privacy, SEO and reliability fixes**

### Improved
- Duplicate structured data removed: author pages in the Health theme and recipe pages no longer emit the same schema twice with conflicting IDs.
- Content boxes across six themes were restyled from the left-accent-bar look to cleaner top-accent panels.
- Recipes theme post pages now get the shared content typography (image alignment, figures, captions).
- Support API endpoints now require a domain that is actually activated on the license before showing or changing tickets, with per-IP rate limits.
- Four confirmed-dead legacy files were removed after a three-week production probe; the update tooling now automatically covers every plugin's admin pages.

### Fixed
- The RSS feed cache now keys on the requested size, so a “?limit” value on one request no longer affects the feed other readers receive.
- Feeds now use the actual publish date for ordering and timestamps, so scheduled posts appear correctly (matching the sitemap's logic).
- Sitemap family: the news sitemap's index entry now uses the same publish-date window as its content; the video sitemap now really lists posts with YouTube embeds (it was announced but empty); noindex pages are no longer announced; the homepage's last-modified date reflects real content changes instead of “today”; image entries carry the post title instead of the slug.
- Comment forms in the Recipes and Travel themes posted to a non-existent address - comments could never be submitted. They now reach the comment handler, and six themes additionally hide the form when comments are closed for that post.
- The Trends theme now runs post content through the full content pipeline - shortcodes (forms, downloads, quizzes…), FAQ/how-to boxes and the final safety filter all work there now.
- Tables of contents across seven themes no longer skip or mislink headings that already have an ID.
- The “posts per page” reading setting is now honoured by archive and search pages in eight more themes.
- Database migrations now actually record their progress, run in numeric order and log failures (previously every migration silently re-ran on each update).
- Sending a newsletter from two overlapping runs could deliver the same campaign twice to a subscriber - queue rows are now claimed atomically and the cron entry point takes a lock.
- Deactivating a plugin now really turns off its public endpoints (forms, quiz submissions, download links, A/B redirects…).
- Date archives (/archive/2026) rendered as 404 even in themes that support them.
- Percent-encoded URLs (e.g. slugs with Turkish characters typed encoded) no longer 404.

### Security
- Private posts stayed truly private everywhere: posts imported from WordPress as “private” could previously be opened at their direct URL and could appear in theme lists, related-posts blocks, search results, the llms.txt export, weekly digest emails, auto-shared social posts and the Stories bar. Every one of those paths now respects the post's visibility.
- The Atom feed no longer publishes author e-mail addresses - they were an open invitation to spam harvesters and had no SEO value.
- Locking out repeated failed logins now also works when signing in with a username instead of an e-mail address.
- AVIF uploads are now validated as real images (previously they skipped both the image check and the content scan).

---

## [2.66.0] - 2026-08-15  ·  _Minor_
**More resilient automatic updates**

### Improved
- Automatic updates are now sturdier: before installing anything, the update package's digital signature is verified against several canonical forms and the exact bytes served - so a future change in how the update server formats its release list can never silently stop updates from reaching your site. The current, working verification is always tried first, so nothing changes for you day to day; this only adds safety nets.

---

## [2.65.102] - 2026-08-14  ·  _Patch_
**Fix: image & logo uploads failing on some servers**

### Fixed
- On servers where PHP's Fileinfo extension is turned off, every image and logo upload failed with “Class finfo not found”. Upload validation now detects the file type through several fallbacks (including reading the image header directly), so uploads work regardless of that extension.

---

## [2.65.101] - 2026-08-14  ·  _Patch_
**The format menu now scrolls neatly instead of overflowing the screen**

### Fixed
- With all the new blocks, the format menu could run off the bottom of the screen; it now fits the viewport with a tidy internal scroll and closes when you scroll the page, so it never appears detached from its button.

---

## [2.65.100] - 2026-08-14  ·  _Minor_
**Cleaner block design, styled callouts on the page, plus keyboard keys and drop caps**

### Added
- Two more inline text tools other editors have: a Keyboard key style (renders a real key cap, e.g. Ctrl + S) and a Drop cap (an oversized decorative first letter to open an article).
- The Info / Warning / Error / Tip highlight boxes are now properly styled on the published page - before they only looked right inside the editor.

### Improved
- Cleaner, less templated block design: the colored left bar was removed from the Key takeaways box (and the editorial summary box), replaced by a clean titled panel; the pull quote is now a centered, magazine-style quotation. The look is more editorial and less generic.

---

## [2.65.99] - 2026-08-14  ·  _Minor_
**Beautiful content blocks, collapsible FAQ, and two new text styles**

### Added
- Two strong new text styles for richer articles: a Lead paragraph (a larger, standout intro) and a Pull quote (a decorative, oversized quotation) - both in the format menu.
- The FAQ block is now collapsible on the page: each question expands and collapses like an accordion, so one FAQ block gives you a full set of expandable questions in one place.

### Improved
- All content blocks were visually redesigned on both the editor and the live page: buttons get depth and hover, How-to steps show numbered badges, Pros & Cons use clear check/cross marks with colored headers, Key takeaways carry an icon and accent bar, and star ratings are larger - a noticeably more finished, professional look.

---

## [2.65.98] - 2026-08-14  ·  _Patch_
**Editor blocks: audited and hardened for every theme**

### Fixed
- FAQ questions no longer appear inside a theme’s table-of-contents: the question is now a styled heading that stays out of the on-page contents list while still powering the FAQ rich result.
- Verified every new block (FAQ, Pros & Cons, Key takeaways, How-to) renders correctly through the article pipeline on all themes, with the FAQ and How-to search markup produced automatically and safely (user text is always escaped).

---

## [2.65.97] - 2026-08-14  ·  _Minor_
**A pro-grade editor: SEO content blocks, fixed Button & Accordion**

### Added
- Four new content blocks for richer, search-friendly articles: an FAQ (question & answer) block that automatically adds Google FAQ rich-result markup, a Pros & Cons box, a Key takeaways box, and How-to steps that automatically add How-to rich-result markup - each inserted and edited through a professional panel.
- Video now has its own toolbar button, right next to the image button - clearer than hiding it in a menu.

### Fixed
- The Button block now inserts a clean, compact button instead of a broken empty area, and can be re-edited by double-clicking it.
- The Accordion block is now fully editable: type the title directly and write the hidden content underneath (previously it appeared as an unusable strip).
- The format menu items now line up consistently - every entry is an icon plus a label in a logical order, instead of scattered styles.

---

## [2.65.96] - 2026-08-14  ·  _Minor_
**Pro Forms, an Audience suite, a richer editor, and faster videos**

### Added
- Form Builder is now a real visual builder: a two-pane editor with a LIVE PREVIEW that updates as you type, 16 field types (text, e-mail, dropdown, checkbox, date, time, star rating, consent/GDPR, section heading, info text, hidden…), per-field width so fields can sit side by side, and drag-and-drop reordering by a handle. Plus an auto-reply e-mail to the sender that fills in their own answers, redirect-after-submit, keyword spam filter, an entry limit, and a full submissions manager (read/spam, per-entry detail, CSV export).
- Audience & Marketing - the CRM grew into a marketing hub: contacts from every source unified by e-mail, plus saved Segments (audience filters with live counts) that will become broadcast targets for e-mail and web push.
- The post editor gained rich content blocks - Button/CTA, Accordion (collapsible FAQ), Star Rating, and YouTube video - inserted through professional modals (not browser prompts). Tables now open a visual size picker (pick rows × columns) and show a floating toolbar right on the table to add/remove rows and columns without dialogs.

### Improved
- Every plugin admin screen was rebuilt to the jekcms admin design - proper cards, pill buttons, stat panels, inline how-it-works notes and rich empty states, with a left inner-sidebar where a plugin has multiple sections.
- Web Push adds a “Send test to this browser” button so you can subscribe and test notifications right from the admin.

### Fixed
- Adding a YouTube video no longer slows the page: embeds load a lightweight poster and pull in the real player only on click (privacy-friendly youtube-nocookie).
- Hardened CSV exports (Audience, SEO, Analytics, form entries) against spreadsheet formula injection.

---

## [2.65.95] - 2026-08-13  ·  _Patch_
**Critical: plugin admin pages could crash with a 500**

### Fixed
- Fixed a 500 error that could break plugin admin pages. The admin header's update check caught its exception into a variable named $e - the same name pages use for their HTML-escaping helper - so whenever that check failed (e.g. a slow update server or a stale database), the page's next output call crashed with “Object of type … is not callable”. The header and sidebar now use private catch variables, so a failed background check never takes the page down.
- Plugin admin descriptions and sidebar names for the newest modules (Forms, Downloads, Web Push, Editorial Calendar, Audience/CRM, A/B Tests) now show in Turkish on Turkish installs instead of falling back to English.

---

## [2.65.94] - 2026-08-13  ·  _Patch_
**CSV exports hardened against formula injection**

### Improved
- The admin sidebar now shows the newest modules (Forms, Downloads, Web Push, Editorial Calendar, Audience/CRM, A/B Tests) with proper localized names and their own icons, instead of an English name and a generic icon.

### Security
- CSV exports are now hardened against spreadsheet formula injection: every untrusted cell in the Audience (CRM), SEO and Analytics exports is neutralized so it opens as plain text in Excel or Google Sheets.

---

## [2.65.93] - 2026-08-13  ·  _Patch_
**A/B Tests: Even Variant Split on 32-bit PHP**

### Fixed
- A/B Tests now split traffic evenly on 32-bit PHP builds too. The visitor-bucketing hash could turn negative on 32-bit, which would have pushed almost everyone onto the first variant and skewed the results; the hash is now masked to stay non-negative on every platform. No effect on 64-bit hosting (the common case), where the split was already even.

---

## [2.65.92] - 2026-08-13  ·  _Minor_
**New Plugin: A/B Tests**

### Added
- A/B Tests - find out which headline or call-to-action actually works instead of guessing. Create an experiment with two or more variants, drop the [ab id=N] shortcode into any post or page, and each visitor is shown one variant - the same one every time they return, chosen without a cookie so it just works. A link to /ab/go?e=N records a conversion for that visitor's variant and forwards them to your goal page. The admin shows impressions, conversions and conversion rate side by side, highlights the leader with a 🏆, and warns while the sample is still too small to trust. Weights let you send more traffic to a variant, and pausing an experiment freezes the numbers while still showing the winning version to readers. Lightweight by design: cookieless bucketing and aggregate counters, so no per-click table piles up. Activate it under Plugins.

---

## [2.65.91] - 2026-08-13  ·  _Minor_
**New Plugin: Audience (CRM)**

### Added
- Audience (CRM) - a lightweight CRM that unifies the contacts you already collect into one place. It gathers your newsletter subscribers, Form Builder leads, Digital Downloads buyers and approved commenters into a single audience keyed by e-mail: someone who subscribed, filled a form and bought a download shows up as one contact with all three sources, not three scattered rows. Search by name or e-mail, filter by source or by your own tags, and open any contact to see a full activity timeline across every channel. Add tags to build segments (vip, prospect, customer…) and a private note per contact, then export the filtered list to CSV for your mail tool. One click rebuilds the audience from your live data, and it always keeps the tags and notes you added. Activate it under Plugins.

---

## [2.65.90] - 2026-08-13  ·  _Minor_
**New Plugin: Editorial Calendar**

### Added
- Editorial Calendar - plan your content pipeline with a kanban board (Idea → Draft → Review → Ready) and a month calendar. Assign posts to authors, set due dates, and add editorial notes. Moving a card to Review flips the post to “pending”; the other stages keep it a draft, and publishing still happens in the editor - so nothing goes live by accident. The calendar places published and scheduled posts on their publish date and planned drafts on their due date, giving you a clear month-at-a-glance of what’s coming. Multi-author teams get a shared view of who’s working on what and when it’s due. Activate it under Plugins.

---

## [2.65.89] - 2026-08-13  ·  _Minor_
**New Plugin: Web Push Notifications**

### Added
- Web Push Notifications - let visitors opt in to browser notifications and reach them even after they leave your site. When you publish a new post, every subscriber gets a native notification that reopens the article - bringing readers back for repeat visits. Includes a subscriber count and a one-click test broadcast. Fully self-hosted: standard VAPID authentication and RFC 8291 payload encryption in pure PHP, no third-party push service and no per-message fees. Only trusted push endpoints are accepted, dead subscriptions are pruned automatically, and the private key is encrypted at rest. Works on HTTPS sites (and localhost); the visitor grants permission in their browser. Activate it under Plugins and turn on “notify on new post”.

---

## [2.65.88] - 2026-08-13  ·  _Minor_
**New Plugin: Digital Downloads**

### Added
- Digital Downloads - sell or give away digital files (ebooks, printables, templates, courses). Embed a product anywhere with the [download id=N] shortcode. Free products act as e-mail-gated lead magnets: the visitor enters an e-mail and instantly gets a secure download link (also e-mailed). Paid products create an order you fulfil however you like - bank transfer / havale or any method - then one click marks it paid and e-mails the buyer their link. Files are stored in a web-blocked folder and served only through single-use tokenized links with a per-order download limit and expiry, so they can’t be shared or hotlinked. Uploads of executable file types are refused. Activate it under Plugins; set your payment instructions on its page.

---

## [2.65.87] - 2026-08-13  ·  _Patch_
**Smarter Search: Relevance-Ranked Results**

### Improved
- Site search now ranks results by relevance instead of just date. It uses the database full-text index (which existed but was unused) so the best matches surface first - a term in the title outranks the same term buried in the body - and partial words match too (searching “brew” finds “brewing”). Very short queries automatically fall back to the previous substring search, so nothing is lost. Turkish content and multi-word queries are handled correctly.

---

## [2.65.86] - 2026-08-12  ·  _Minor_
**New Plugin: Form Builder**

### Added
- Form Builder - build unlimited custom forms (contact, lead-gen, surveys, quote requests) with a visual field editor. Ten field types (text, email, phone, URL, number, textarea, dropdown, radio, checkbox, date), each optional or required. Embed any form anywhere with the [form id=N] shortcode, collect submissions in a built-in viewer, and get e-mail notifications on new entries. Protected out of the box with a honeypot, CSRF, rate limiting, minimum-submit-time and spam filtering; all stored values are safely escaped. Activate it under Plugins.

### Fixed
- Shortcodes such as [form id=5] or [quiz id=3] could leak as raw text into a page’s meta description and social-share (Open Graph) snippet. They are now stripped from the description, so search results and shared links read cleanly.

---

## [2.65.85] - 2026-08-12  ·  _Patch_
**Core Cleanup: Removed Unused Legacy Modules**

### Improved
- Removed several unused code modules left over from earlier versions - a dead front-end controller, a duplicate image-optimizer class (the feature runs from a different code path and is unaffected), an unused string helper, a duplicate support-ticket class, two unused cache helpers, an unused query builder, and three already-disabled one-time scripts. This trims the codebase with no change to how the site behaves; every page and feature was re-verified afterward.

---

## [2.65.84] - 2026-08-12  ·  _Patch_
**Backup System Hardening: View-Safe Restore, Memory-Safe Dumps, Reliable Scheduling**

### Improved
- Database dumps are now streamed to disk instead of being assembled entirely in memory, so backups no longer risk running out of memory on busy sites with large analytics or log tables.
- Scheduled daily backups are more reliable on low-traffic sites: instead of only firing in a single exact hour (which a quiet site could miss entirely), the backup now runs at the first opportunity from the chosen hour onward, still once per day.
- Old pre-restore safety backups are now cleaned up on the same retention schedule as automatic backups, so they no longer accumulate and fill disk space over time.

### Fixed
- Restoring a backup could fail completely on databases that contain a SQL view: the dump treated the view as an ordinary table and the restore aborted partway. Backups now handle views correctly, so a restore runs cleanly from start to finish.
- Restoring a large backup could run out of time and stop halfway, leaving the database partly restored. The restore now lifts the same time and memory limits the backup step already used, and if a specific statement ever fails it reports exactly which one instead of a cryptic error.

---

## [2.65.83] - 2026-08-12  ·  _Patch_
**Comments & Newsletter Deep Audit: Closed-Post Guard, Accurate Counts, New Notification E-mails**

### Added
- Optional comment notification e-mails: get an e-mail when a new comment arrives (including ones awaiting moderation), and let commenters know when someone replies to them. Both are off by default and configurable under Settings → Discussion.

### Fixed
- Comments could still be posted to an article whose comments were closed: the theme hid the form, but the endpoint did not enforce it, so a direct submission slipped through. Closing comments on a post now truly rejects new submissions.
- The comment counter shown on posts could drift out of sync when comments were approved, unapproved, spammed, or deleted from the admin - the number is now recomputed from the approved comments on every change, so structured-data and listings stay correct.
- The newsletter signup box on the Lifestyle theme never worked - the form pointed at a blocked internal path and returned a silent error. It now uses the correct subscription endpoint and confirms properly.

---

## [2.65.82] - 2026-08-12  ·  _Patch_
**Fixed a Setting Collision: Comments, Newsletter & Spam “Enabled” Are Now Independent**

### Fixed
- Three separate features - comments, the newsletter, and the spam filter - were all storing their on/off state under the same internal “enabled” name, so they secretly shared a single database row. Turning one off could silently turn the others off too: disabling the newsletter, for example, could make comments disappear from your site. Each feature now uses its own dedicated setting, so their switches are fully independent. Existing sites are migrated automatically, keeping whatever state they were last showing - no action needed.

---

## [2.65.81] - 2026-08-12  ·  _Patch_
**General Settings Audit: “Posts Per Page” Now Actually Works**

### Fixed
- Settings → Reading → Posts Per Page was a dead knob on most themes: changing it did nothing to the category, tag, author, search and archive listings, because those theme templates read a hard-coded constant instead of your setting. The value you pick now drives pagination on all of them, with the constant kept only as a fallback. Every observable general setting was re-verified live: analytics snippets (GA4, GTM, Meta Pixel, AdSense), the cookie-consent banner, custom header/body/footer scripts, SEO verification tags, JSON-LD publisher data, the RSS full-content switch, robots crawler blocking, page-cache headers and maintenance mode all apply correctly.

---

## [2.65.80] - 2026-08-12  ·  _Patch_
**Plugin Deep Audit: License Gate, Quiz Fix, and Two 500s Closed**

### Fixed
- The Quiz plugin created no database tables when activated - it looked for a migration file that was never shipped, so every quiz admin page failed with a server error and the plugin was effectively dead on arrival. Its full schema is now built into the plugin itself; activating it (or simply loading a site where it was activated) creates the tables and heals existing broken installs on the next visit.
- Two endpoints returned a server error when reached over the web: the legacy contact-form submit shim and the newsletter weekly-digest web-cron. Both re-declared a core constant (and the digest re-loaded the whole framework a second time) when invoked through the site router. Both now run cleanly - the contact shim rejects a missing security token with a proper 403, and the digest cron enforces its secret key with a 403 before doing any work.
- Hardened the plugin authorization boundary. Plugins are a paid-tier feature: the loader now verifies the licence on every request, so plugin availability always matches the active licence tier - while never restricting a paid site whose token has not yet refreshed.

---

## [2.65.79] - 2026-08-12  ·  _Minor_
**Preview Bar on the Site + Live Preview in the Customizer**

### Added
- While you preview a theme, the site itself now pins a small dark bar to the bottom of every page: it names the theme being previewed, reminds you that only you can see it, and carries two links - activate this theme, or close the preview - so you decide right where you are looking, without returning to the panel. Visitors never see the bar; it exists only in your admin session, and preview pages are never written to the shared page cache.
- The theme customizer gained a live preview pane: your site sits in a small window next to the settings, and color, size and font fields repaint it the instant you change them - before saving. Fields that feed several style variables at once update all of them together; the remaining settings show after you save, and the pane can be refreshed or popped into a new tab. The whole appearance layer was re-verified on all 13 themes after these additions: 272 checks, all green.

---

## [2.65.78] - 2026-08-12  ·  _Patch_
**Theme Preview Now Actually Previews - Plus Two Appearance Fixes**

### Fixed
- Theme preview was a dead switch: the admin banner said preview mode was active, but nothing on the frontend ever read the flag, so the site kept rendering the active theme. The preview now genuinely applies to your own browser session - you browse the whole site in the candidate theme while visitors keep seeing the live one, then either activate it or close the preview.
- Switching themes could fail with a bare "database error" on customized sites: every activation stored a rollback backup that embedded the previous backup inside itself, so the record snowballed with each switch until it exceeded the database packet limit. The backup now stores only what rollback actually needs, a failed backup can no longer block the activation itself, and per-theme customizations are untouched as before.
- Saving the footer builder could return a silent server error when the payload lacked the logo-type field, losing the save. The whole appearance layer was then re-verified end to end on all 13 themes with a real admin session - activation, preview, rollback, customizer save, footer save, header logo and page rendering: 136 checks, all green.

---

## [2.65.77] - 2026-08-12  ·  _Patch_
**Trends Theme No Longer Crops In-Content Images**

### Fixed
- The Trends theme forced every in-content image into a fixed 1.45:1 frame and cover-cropped it to fit - a 16:9 image lost a wide strip on both sides, so infographics went out with their titles and edge elements cut off. The image looked correct in the editor and broken only on the published page, which made the cause hard to spot. Content images now keep their own aspect ratio at full width; covers, cards and hero areas keep their designed framing. The other thirteen themes were audited for the same pattern and are unaffected.

---

## [2.65.76] - 2026-08-11  ·  _Patch_
**n8n Templates: Live End-to-End Tested, Image Bug Fixed, Flow Slimmed**

### Fixed
- The queue templates were run live end to end - from a real queue task through research, writing, three image generations, media upload and publishing - and that run caught a real bug: the current image model returns JPEG while the templates named the files .png, so the site rejected every upload as a type mismatch and articles went out without their in-content images and cover. The templates now derive the file extension from the actual image type the model returns, so the images land no matter what format the model produces. After the fix the full live run passed end to end: article published with its cover and both in-content images in place.
- Both queue workflows were slimmed down: a pointless 2-second wait and a decorative dead-end node were removed, so the canvas shows only steps that actually do something.

---

## [2.65.75] - 2026-08-11  ·  _Patch_
**n8n Templates Upgraded to the Current Gemini Generation**

### Fixed
- The n8n templates shipped pointing at the previous Gemini generation, and the researched template's writer even defaulted to a model Google no longer offers to newly created API keys - a fresh key failed with a not-found error at the content-writer step on the very first run. All three templates now use the current generation the CMS itself uses: gemini-3.6-flash for writing, research and SEO, and gemini-3.1-flash-image for image generation. Every model was verified live against a plain free-tier key, including the Google Search research step.
- Token budgets in the templates were adjusted for the new generation's thinking behaviour: current models spend part of the output budget on reasoning, so the tight limits on the SEO and image-vetting steps could have returned empty answers. Already-imported workflows are fixed by re-downloading the template, or by updating the model names in its Settings node.

---

## [2.65.74] - 2026-08-11  ·  _Patch_
**A Direct Path from the n8n Box to Creating an API Key**

### Fixed
- The n8n box on the Content Panel shows the webhook URL and the templates, but the page where you create the site API key those requests need had no link pointing to it from there - on some plans it was effectively unreachable. The box now says it plainly under the webhook URL: requests need a site API key, with a direct "Create API Key" link.

---

## [2.65.73] - 2026-08-11  ·  _Patch_
**n8n Templates Live in Exactly One Place**

### Changed
- The n8n template downloads now live in exactly one place: the n8n integration box on the Content Panel, right under the webhook URL the templates use. The duplicate card sections added to Settings > API & Automation and to the API Keys guide page have been removed; the guide page instead points to the Content Panel with a single line.

---

## [2.65.72] - 2026-08-11  ·  _Patch_
**n8n Templates Right Where the Queue Lives**

### Changed
- The Content Panel's n8n integration box - the place that already shows your webhook URL and the workflow outline - now ends with the three ready-made template downloads. The queue-driven templates feed on exactly this page's task queue, so you grab the workflow right where you fill its queue: no jumping to another screen.

---

## [2.65.71] - 2026-08-11  ·  _Patch_
**n8n Templates Now Live Inside Settings > API & Automation**

### Changed
- The ready-made n8n templates are now embedded directly in Settings > API & Automation - the tab opens with the three template cards and their download buttons, followed by a link to the API key / webhook guide page. The separate menu entry added in the previous release has been removed: the admin menu stays as it was, and the automation page now behaves like the other settings sub-pages (the Settings menu item stays highlighted while you are on it).

---

## [2.65.70] - 2026-08-11  ·  _Patch_
**The Automation (n8n) Page Is Now in the Menu**

### Fixed
- The page that holds your site API keys, webhook URLs and the new n8n templates was practically unreachable: its only link lived inside Content Studio, so on plans without that screen the page existed but nothing pointed to it. It now has its own "Automation (n8n)" entry in the admin menu under System, and the Settings > API & Automation tab opens with a clear pointer to it. The page title now says what it is: Automation (n8n) & API Keys.

---

## [2.65.69] - 2026-08-11  ·  _Minor_
**Ready-Made n8n Workflow Templates**

### Added
- The API Keys page now offers three downloadable n8n workflow templates, so full content automation no longer starts from a blank canvas: an RSS Content Factory (collects fresh feed items, lets AI pick the best candidate, de-duplicates against your published posts, vets the source image and rewrites everything into an original post), a Content Queue Persona Writer (pulls tasks from your site's content queue, writes in a configurable author voice while producing SEO data in parallel, generates an AI cover and publishes), and a Researched Production template (genuinely researches the topic via Google Search first, writes strictly from the verified data under anti-hallucination rules, and produces a cover plus two in-content images in distinct art styles).
- Every template is configured in one single place: an "Ayarlar" (Settings) node at the start of the workflow holds your site URL, your site API key and your AI keys. No n8n credentials to set up for the queue templates, nothing scattered across nodes - and if you run a template before filling it in, it stops with a clear message telling you exactly what to do. The templates ship with no secrets inside; sticky notes in the canvas explain setup and how each stage works.

---

## [2.65.68] - 2026-08-11  ·  _Patch_
**Match Images No Longer Skips Your Pinterest Pin**

### Fixed
- Some AI models echo the file-naming contract back inside the article JSON - a plain file name like "slug-pinterest" in an image field. The importer stored that name as if it were the image's address, so the Pinterest slot looked already filled: Match Images refused to touch a "filled" slot and the pin you uploaded to the temp folder was never picked up, with no error anywhere. A bare file name is no longer treated as an address at import, and the matcher now recognizes such leftover values as unmatched - so previously imported articles heal themselves the next time you press Match Images.
- The same phantom value also inflated the matched/total badge in the queue, made prompt export skip the article as "already done", and could reach the published post as a broken image. All of these paths now check for a real image address before counting a slot as matched.

---

## [2.65.67] - 2026-08-10  ·  _Patch_
**Update Downloads Now Work on Hardened Hosting**

### Fixed
- On hosting accounts where the PHP setting allow_url_fopen is switched off - a common security hardening on shared hosting - the panel could find a new version but then fail with a download error. The update check had already been moved to the more capable cURL transport, but the actual package download (and the signed-manifest verification in front of it) was still using the old method, so the very same host that could see the update could not fetch it. Every network step of the update chain now uses the same cURL-first transport, so checking, verifying and downloading all work on the same hosts.
- When a download does fail, the panel no longer says only "failed to download": the message now carries the underlying transport reason (for example the exact cURL error or HTTP status), so support can diagnose the host from a screenshot instead of guessing.

---

## [2.65.66] - 2026-08-10  ·  _Patch_
**In-Content Image Count Now Means What It Says**

### Fixed
- The Content Wizard asked for the number of in-content images but quietly counted the cover as one of them: picking 2 delivered a cover plus only 1 in-content image. The count now means exactly what the label says - every article always gets its cover plan, and the number you pick is how many in-content images are planned on top of it. Both creation paths (your own AI and in-app generation), the copied prompt and the downloadable sample template all follow the same rule, and picking 0 now yields a clean cover-only plan instead of no images at all.
- The requested in-content image count is now capped at the article's section count, because each image goes under a different heading - previously an extreme request could instruct the AI to place more images than the article had sections.

---

## [2.65.65] - 2026-08-09  ·  _Patch_
**Batch Image Production: Prompt Export and a ChatGPT Automation Tool**

### Added
- Premium plans now solve the hardest part of importing content at scale: the images. A hundred articles easily mean three hundred image prompts, and producing those by hand is not realistic. The Content Queue (and the wizard's image-prompts card) now offers two new buttons: one downloads every pending image prompt as a single JSON file, the other downloads a small automation tool (Windows and macOS). Feed the JSON to the tool and it generates the images one by one in your own ChatGPT Plus account, saves each file under the exact name Match Images expects, stops by itself when your daily quota runs out and resumes where it left off the next day. A step-by-step setup guide for both operating systems is included in the ZIP; requirements (ChatGPT Plus, Python, Chrome) are stated up front.
- The image window of every queue item now shows, next to each prompt, the exact file name the image must be saved under - cover, in-content and Pinterest slots each get their name spelled out, so there is nothing left to guess before pressing Match Images.

### Fixed
- The Content Wizard told you to save in-content images as slug-2.jpg - a name the image matcher never recognized, so files saved that way were silently ignored and the posts went out without their in-content images. The matcher's real contract is slug-img02.jpg, and the wizard now shows exactly that.

---

## [2.65.64] - 2026-08-08  ·  _Patch_
**The Package Upload Box Is Now Always Visible**

### Fixed
- Manual package upload only appeared after a failed update check, so on a site where the check worked there was no way to find it at all. It is now a section of its own on the Updates screen and always available - whether you need it because the update server cannot be reached, or simply because you want to apply a particular package by hand.

---

## [2.65.63] - 2026-08-08  ·  _Patch_
**Update Your Site Even When It Cannot Reach the Update Server**

### Added
- You can now upload an update package straight into the panel. Until now, if a site could not reach the update server - because the host blocks outbound connections, for example - there was no way to update it from the panel at all; the only route left was editing files over FTP, which is not something a site owner should have to do. The option appears exactly where the problem shows up: when a check fails, the failure notice now carries the upload box, a link to your downloads page and the size this server accepts.
- An uploaded package goes through the same safety chain as a normal update: the archive is verified as a genuine jekcms package before anything is touched, your license and update settings are preserved, a full backup is taken first, and the result is written to the update history so you can roll it back from the History tab.

### Improved
- The installation wizard now says what the outbound-connection check actually affects. It was labelled as being about downloading remote images, so a missing connection looked like a detail about media - while it is in fact what updates depend on. The check now names updates explicitly, tells you to have the curl extension enabled, and mentions that packages can be applied by hand if it cannot be.

---

## [2.65.62] - 2026-08-07  ·  _Patch_
**Automatic Updates Are Now On by Default**

### Improved
- Automatic updates now arrive without being switched on first. The preference used to start in the off position, so a site only ever updated if its owner happened to find the setting - which meant most installations quietly stayed on old versions and never received fixes, security ones included. New and untouched installations now keep themselves current on their own.
- Nothing is expected from your hosting. Updates run off ordinary visitor traffic, so there is no cron job to set up and no server access needed. Each update still goes through the same chain as before: a signed manifest, a checksum, an automatic backup and a rollback you can use if anything looks wrong.
- Your own choice always wins. If you have already set the preference - including turning it off - that setting is left exactly as it is; the new default only applies where nobody has chosen yet. You can change it any time under Updates, and centrally managed installations are unaffected.

---

## [2.65.61] - 2026-08-07  ·  _Patch_
**Uploading a Logo No Longer Breaks the Settings Page**

### Improved
- Every file field in Settings - logo, dark logo, footer logo, favicon, touch icon and the social sharing image - now states the largest size this server accepts, and a file over that limit is stopped before it is sent instead of failing halfway.

### Fixed
- Uploading a logo could end on a bare "Server Error" page, losing everything else you had just filled in. The upload ran without any protection, so a single failure while processing the image took the whole settings page down with it. The upload is now contained: if it fails, the page stays, the rest of your settings still save, and a message names the field and the reason.
- A failed logo upload used to be silent. The old value was quietly kept and the page reported success, so you could press save repeatedly and never learn that the image had not been accepted. Failures are now reported.
- Image handling no longer assumes the server can write every modern format. On hosting where PHP is built without WebP support, an upload could stop with a fatal error instead of simply falling back - the fallback is now in place.

---

## [2.65.60] - 2026-08-07  ·  _Patch_
**Update Check Now Works on Hosts That Block URL File Access**

### Fixed
- "Update check failed - cannot reach the update server" appeared on hosting where everything else worked. The update check was the one place still fetching over PHP's URL file wrapper, which many shared hosts disable for security; every other outbound call in jekcms already used cURL. The check now uses cURL when it is available and only falls back to the old method otherwise, so it works on those hosts.
- The failure no longer hides its cause. The screen now shows what actually happened - the connection error, the HTTP status, or that neither transport is available - together with what to do about it, such as asking the host to enable cURL. Previously the only message was that the server could not be reached, which was impossible to act on.
- A rejected license used to be reported as "up to date". If the update server refused the key, the response was quietly treated as "nothing new", so a site could sit on an old version believing it was current. That case is now reported, and it says to check the key and the registered domain.
- A momentary network glitch no longer locks the screen out of update checks for half a day. The failed result was cached for the full check interval; it is now kept only briefly, so trying again actually retries.

---

## [2.65.59] - 2026-08-07  ·  _Patch_
**Image Upload Now Tells You the Size Limit Before You Hit It**

### Improved
- On hosting where the real limit sits in front of PHP - a proxy or web server rule that PHP cannot see - the site owner can now declare the true ceiling with a single setting, and both the on-screen limit and the pre-upload check honour it.

### Fixed
- Adding an image inside the editor could fail with nothing but "Connection error", most often with photos straight from a phone. The real cause was size: past a certain point the server stops accepting the request body, and the browser reports that as a network failure. The upload field now shows the largest size this server actually accepts, an oversized image is stopped before it is ever sent, and if the server still refuses one the message says so plainly and tells you to resize the image.
- The upload endpoint now always answers in a format the editor can read. Previously a server-side failure - an out-of-memory during image conversion, for example - produced an error page instead of a proper response, which the editor could only report as a connection problem. Fatal errors and size rejections are now reported as real, readable messages.
- When an upload exceeds the server's total request limit, PHP discards the whole request including the security token, so the upload used to be reported as a security error. The size is now checked first, so the message names the actual reason.

---

## [2.65.58] - 2026-08-07  ·  _Patch_
**The "Empty Content" AI Error Now Recovers By Itself**

### Fixed
- Some AI actions failed with "Gemini returned empty content (MAX_TOKENS)". Newer models think before they answer and that reasoning is paid for out of the same budget as the text, so a budget sized for a non-thinking model can run out before a single word is written. The model now gets a floor large enough to reason and still write, whatever the individual feature asked for. If it somehow still happens, the request is automatically retried once with a much larger budget instead of being reported as an error.
- Testing the API key in Settings could fail even though the key and model were perfectly fine. The test asked for a handful of tokens - enough for the word "OK", but not enough for a thinking model to finish reasoning first - so the test reported a failure that content generation never had. The test now asks for a realistic budget.
- When a model rejects the request to switch reasoning off, the retry no longer reuses the smaller budget that was chosen on the assumption that reasoning was disabled - which was itself a way to arrive at an empty response.

---

## [2.65.57] - 2026-08-07  ·  _Patch_
**Long AI Generations No Longer Time Out: No More 504s, No More Missing Articles**

### Fixed
- Generating a draft on the AI Draft screen often failed with a "504 Gateway Time-out", seemingly at random. The cause was a hard limit on the hosting side: a web server cuts a request off if no data reaches the browser for about 55 seconds, and a real article takes considerably longer than that to write - measured between 42 and 104 seconds, so a large share of generations were over the line. The work was actually finishing on the server; only the connection had already been closed. The connection is now kept alive while the model writes, so the result arrives however long it takes. Shortening the wait would have been the wrong fix - it would have killed generations that were about to succeed.
- Asking the Content Wizard for five articles could leave you with three. Each article is generated in its own request, but when one needed a second attempt the retry ran inside that same request and pushed it past the server's cut-off point. The browser then saw a broken response and counted a perfectly good article as an error. Those requests now survive, and the retry timings were rebuilt around how long generation actually takes instead of an assumed limit.
- The AI Draft screen no longer freezes on a blank page while it works. Generation runs in the background and the button shows a live counter, so you can see it is still working instead of guessing whether the page has hung.
- Some AI features returned "empty content" and stopped. Newer Gemini models think before they answer, and that reasoning is paid for out of the same output budget as the text - but the budget still defaulted to a value from before those models existed, and the highest value the settings page allowed could be consumed by the reasoning alone, leaving nothing for the article. Thinking models now get a budget large enough to reason and still write, and the ceiling in Settings has been raised accordingly.

---

## [2.65.56] - 2026-08-06  ·  _Patch_
**AI Images Plugin Hardened: OpenRouter Fixed, Response Limits, No More Duplicate Runs**

### Improved
- A temporary "high demand" response from the image service is retried briefly instead of being reported as a failed image, matching how text generation already behaves.

### Fixed
- Choosing OpenRouter as the image provider could never work. The settings screen stores that API key encrypted, but the generator read it back without decrypting, so the encrypted value itself was sent as the key - every request failed, and the stored ciphertext was handed to a third party in the process. The key is now decrypted on read, and an unresolvable value is never sent at all.
- Publishing the same post twice in quick succession - a double click, a manual publish racing the scheduler, an automation retry - ran image generation twice and produced duplicate images while spending the API quota twice. A short-lived lock now lets only one run work on a post at a time, and a stale lock is taken over automatically so a crashed run cannot block the post forever.
- An aborted download could be treated as a real response. When a transfer failed midway the partial body was returned alongside the error, and the caller only checked for outright failure - so truncated data reached the image parser. A transfer error now always means no response.

### Security
- Image responses had no size limit. A broken or hostile endpoint could return an arbitrarily large body and exhaust the server's memory before anything checked it. Responses are now capped at 24 MB and an oversized transfer is cut off immediately.
- Generated bytes are now validated in memory before anything is written to disk, and the file extension comes from the real content rather than the type the provider claimed. Previously the data was written first and inspected afterwards, so non-image content briefly existed on disk under an image name.
- Error messages from the image service are scrubbed of secrets before they reach the admin screen or the log: API keys, OpenRouter keys and stored ciphertext are now masked.
- TLS verification, redirect following and connection limits are set explicitly on every image request instead of relying on server defaults, and redirects are refused so a response cannot be pulled from an unexpected host.

---

## [2.65.55] - 2026-08-06  ·  _Patch_
**Security Fix in Imported Links, and Image Fields Understood From Every AI**

### Improved
- Image fields are now understood no matter which AI wrote the JSON. Every assistant names things differently - `imagePrompt` or `image_prompt` or just `prompt` or `description`; `cover`, `hero` or `featured`; `afterH2`, `after` or `section` - and anything unrecognised was silently dropped, leaving articles with no prompts. The importer now reads all of these, accepts an images object keyed by slot as well as a plain list, and even a bare list of prompt strings, which it aligns to the image markers in the article. Verified against ten different shapes: every one yields the same clean result.
- The instructions that ask an AI for image prompts now demand a prompt that works unchanged in any generator - Midjourney, DALL-E, Stable Diffusion, Nano Banana, Firefly. Tool-specific syntax such as `--ar` or `::weights` is explicitly banned because it breaks every other tool, and the prompt must name subject, setting, lighting, framing and mood in 25-60 words.

### Security
- Markdown link conversion in imported content is now strictly validated: only http, https, mailto, tel and same-site addresses are allowed, both the address and the label are escaped, and attempts to disguise the scheme are ignored. The converted output also passes through the content filter a second time as a backstop. Legitimate links, YouTube and Vimeo embeds, tables and code blocks are unaffected.
- Content sent straight to the API could publish a literal `[IMAGE: …]` marker. Those markers only mean something inside the publishing queue, where they are replaced with real images; on the direct API path nothing resolved them and they appeared on the page. They are now stripped on that path.

---

## [2.65.54] - 2026-08-06  ·  _Patch_
**The Image Prompts the Wizard Writes Are Now Actually Shown**

### Fixed
- The Content Wizard writes a ready image-generation prompt for every cover, in-content and Pinterest image - and there was no way to read any of them. The queue had a window built for exactly this, but the button that opens it had been removed as "redundant" while the window itself stayed, so the prompts were unreachable from anywhere in the admin. The button is back on every item that has an image plan, with a badge showing how many prompts it holds.
- The wizard's final step now lists every prompt it just produced, grouped per article, each with the exact filename to save the generated image under. There are copy buttons per prompt, a copy-all button, and a download-as-text button for taking the whole set into another tool. The wizard had been promising this since step 3 ("the final step explains exactly what to do") without delivering it.
- The queue preview window showed the article and, once images were matched, the images - but never the prompts. It now lists them under the content with a mark showing which ones already have an image and which are still waiting.

---

## [2.65.53] - 2026-08-06  ·  _Minor_
**Content From Any AI Now Renders Properly, and the AI SEO Panel Tells You What To Fix**

### Improved
- The AI panel in the post editor's SEO tab was a flat list of observations. It now opens with a score bar and a plain verdict ("fix before publishing", "ready to publish"), followed by a ranked "do these first" list, then ready-to-use text you can put straight into the post: two title options, a meta description, a rewritten opening paragraph and the headings the article is missing. Title and meta apply to their fields with one click; the rest copies.
- Each finding now quotes the sentence it is about, verbatim from your post, and carries an impact and effort label so you can tell a five-minute fix from a rewrite. Quotes are checked against the actual text before display - a paraphrased or invented one is dropped rather than shown. Findings are ordered problems-first, highest impact first.
- A cut-off AI response used to fail with "returned non-JSON despite schema", which said nothing about the cause. It now names the real problem - the response ran out of token budget - and the SEO analysis budget was raised so it stops happening.

### Fixed
- Content written by one AI and pasted or imported into jekcms could reach the site with raw `###` markers and text running together in one unbroken block. Every model writes differently - some produce Markdown, some HTML, most a mix of both - and mixed content was passed through untouched: the HTML parts rendered, everything between them did not. The converter now keeps the HTML exactly as it is and converts the Markdown islands sitting between it, so headings, lists, tables, quotes and paragraphs come out right no matter which assistant wrote them. Verified against pure Markdown, pure HTML, deliberately mixed and unmarked plain prose.
- Inline markers left inside HTML paragraphs - `**bold**`, `[text](link)`, backtick code - were printed literally on the page. They are now converted wherever they appear in text, while anything inside a code block is left untouched.
- Content sent through the public API or an automation was never converted at all: only the publishing queue did that. A Markdown body posted from n8n or a script published with its markers intact. The API now runs the same conversion.
- AI Draft produced thin articles - roughly 350 words when 1000-1500 was selected. Length is now requested the way models actually follow, as a paragraph budget per section, and the same quality and formatting rules the Content Wizard uses apply here too. Measured after the change: 1185-1733 words, each draft carrying a table, both list types, bolded terms and a callout, with no oversized paragraphs.
- AI Draft showed an API error on the first attempt and worked on the second. A single failed call now retries quietly with spacing between tries, and an error is only shown when generation genuinely could not complete. Transient "high demand" responses from the provider are also retried instead of being surfaced raw.

---

## [2.65.52] - 2026-08-06  ·  _Patch_
**Hotfix: API Settings Page Stopped Halfway, and the Key Row Now Shows What It Is Doing**

### Improved
- The Gemini key rows were cramped: the enable checkbox, Test and × were pushed against the right edge with the key field stretched across the rest. Each row is now a bounded card with its controls grouped together and room to breathe, and it stacks cleanly on narrow screens.

### Fixed
- Settings → API stopped rendering halfway through in 2.65.51: everything from the AI model selector down - the model list itself, the quota fields, the privacy options and the Save button - was missing, and the model dropdown appeared empty. A helper introduced with the new model list did not exist under that name, so PHP aborted the page at that exact point. Introduced in 2.65.51 and fixed here; no data was affected, only the page output.
- Removing a Gemini API key with × gave no visible feedback when it was the only key left. The saved key is shown as a masked placeholder rather than a value, so clearing it changed nothing you could see - it looked like the button did nothing. The row is now dimmed and struck through, the field reads "key will be deleted", the explanation appears full width instead of squeezed into the label column, and an Undo button restores the key if you clicked by mistake. The same explanation, and Undo, now also appear when one of several keys is removed.

---

## [2.65.51] - 2026-08-06  ·  _Minor_
**Newer AI Models, and Generated Articles That Actually Look Like Articles**

### Improved
- The AI now runs on Google's current generation of models instead of the 2.5 family. The default for writing is Gemini 3.6 Flash, chosen on measured reliability rather than version number: asked for a full 1200-1800 word Turkish article, the old default returned usable output in two runs out of three, the new one in three out of three. That single change is what fixes the complaint that selecting five articles produced only four - a five-article run now completes five for five. Image generation moves to Nano Banana 2, and the model list in Settings has been rebuilt from models verified to answer, so a retired name can no longer sit in the menu.
- Articles generated by the Content Wizard were arriving as unbroken walls of text: no tables, no lists, no sub-headings, nothing emphasized. The site has always rendered all of that - the instructions simply never asked for it. They now require short paragraphs, sub-headings, at least one comparison table, bulleted and numbered lists, bolded key terms, a practical callout and a closing takeaway list. Measured across generated articles: paragraphs over 80 words dropped from routine to zero, and every article now carries a table, roughly a dozen list items and around ten highlighted terms.
- Generated articles were also coming in short - around 900 words when 1200-1800 was requested. Length is now requested in a form models follow accurately, as a paragraph budget per section rather than a total word count, which brings articles back inside the range you asked for.
- The model you pick in Settings now actually drives content generation. Until now that choice only affected SEO analysis; the writing path ignored it and always used a fixed model, so changing it appeared to do nothing.

### Fixed
- The one-sentence visual brief that guides every AI image was being cut off after about two words. Its token budget left no room once the model's internal reasoning took its share, so a brief meant to describe a full scene arrived as a fragment - and every generated image was drawn from that fragment. Briefs now come through complete, around thirty-five words, which is the difference between a described scene and a guess.
- A model that Google retires no longer takes the site's AI features down with it. Gemini 2.5 Pro was offered in the Settings menu and now answers 404; any site left on it had every AI feature failing with no visible cause. Retired names are migrated on update, and if a configured model turns out to be unavailable - retired, or not included in your API key's tier - the request falls back to a working model instead of failing.
- Newer models reject the request we send to disable internal reasoning, and reply only with "invalid argument" without naming the field. Left alone, upgrading the model would have silently killed SEO analysis, content generation and image briefs at once. Each path now recognizes the refusal, retries without that setting and remembers the result per model.

---

## [2.65.50] - 2026-08-06  ·  _Patch_
**Automation Overhaul: Queue Publishing Unblocked, Bearer Auth Fixed, Imported Content Sanitized**

### Fixed
- Articles produced by the Content Wizard could not be published at all: the quality gate inspected the raw queued text and rejected every item for containing an unresolved image marker - even though publishing removes those markers moments later, so nothing could ever leak. In testing, six of six generated articles were blocked; with the gate now judging the text that will actually be published, six of six publish cleanly and no marker reaches the site. This affected every wizard and JSON import that had not matched images by hand.
- API requests authenticated with "Authorization: Bearer " were rejected with 401 even when the key was valid, because most Apache/CGI setups do not hand that header to PHP - while the admin's own API Keys screen recommends exactly this method and it is the default in n8n. The key is now read from every source the server may expose, and the site config passes the header through. X-API-Key keeps working unchanged.
- A malformed JSON body sent to the API produced a bare "Internal error" 500. Bad JSON now returns 400 with the parser's reason, and a create request missing title or content returns 400 naming the fields - so an automation shows you what to fix instead of a dead end.
- JSON import crashed with a 500 when a field arrived as an array or object instead of text (a hand-edited file, a mis-mapped automation), and when the articles wrapper was an object rather than a list. Both shapes are now accepted or skipped cleanly, with the reason reported per article.

### Security
- Content arriving through an automation channel is now sanitized before it can be published: imports, the Content Wizard and the public API strip script-capable markup on the way in, while keeping everything an article legitimately uses - headings, lists, tables, images, links, code blocks and video embeds from known providers. Content you write yourself in the editor is unchanged.

---

## [2.65.49] - 2026-08-06  ·  _Patch_
**Content Generation Is Around Four Times Faster, and Stop Now Works Instantly**

### Fixed
- Generation in the Content Wizard could sit for a long time and then end with a network error. Two causes, both fixed: Gemini 2.5 models spend invisible reasoning tokens from the same output budget as the text, which made every article slower and occasionally truncated it; reasoning is now switched off for content generation, exactly as the SEO analyzer already did. And a single request now stays inside a strict time budget - the automatic retry only runs when there is time left for it, so a request can no longer outlive the server's limit and leave the browser with a dropped connection. In testing, one article went from about 25-60 seconds to 8-12 seconds.
- The Stop button did nothing until the article in progress finished, which could take a minute. It now cancels the running request immediately, shows "Stopping…", and the interrupted item is no longer listed as an error.
- During generation the screen showed no sign of activity. Each article now displays a live counter ("generating #2 · 14 s"), so a long run never looks frozen, and a genuine connection failure now says so in plain language instead of just "network error".

---

## [2.65.48] - 2026-08-06  ·  _Patch_
**Cleaner Installer Packages: Build-Machine Runtime Files Are Excluded**

### Fixed
- The installer packages could include runtime files produced on the machine that built them - session files under storage/ and images under uploads/. A fresh install therefore started with unrelated media in its library, and session files had no business travelling with a package at all. Packaging now ships the folders (so permissions and protection rules stay intact) without their runtime contents, and skips stray temporary files in the project root. Your installed sites are unaffected; this only changes what a new download contains.

---

## [2.65.47] - 2026-08-06  ·  _Patch_
**Wizard Articles Get Their Images Automatically: One-Click AI Images Integration**

### Added
- The Content Wizard and the AI Images plugin now work as one system. The image plan the wizard writes for each article (the cover prompt and every in-content image prompt) is handed to the plugin at publish time, so the generated images match what the wizard planned for that specific article instead of a generic concept. In the wizard's final step, the Images card now enables the plugin with a single click - no detour through the Plugins page - and explains that an image-capable API key is required.

### Fixed
- With the AI Images plugin set to generate at publish, the quality gate no longer blocks queue items whose planned images haven't been manually matched - the plugin is about to produce those images, so the "unresolved image marker" warning doesn't apply. When the plugin is off, the gate still protects the manual workflow exactly as before.

---

## [2.65.46] - 2026-08-06  ·  _Patch_
**Content Wizard Generation Is Now Reliable: Structured JSON Mode and a Bigger Output Budget**

### Fixed
- Starting generation in the Content Wizard could fail with "Could not extract valid JSON from the AI response". Server diagnostics showed the model's answer was being cut off mid-article: on Gemini 2.5, invisible reasoning tokens share the same output budget as the text, so long articles hit the ceiling and arrived truncated. Generation now requests the provider's structured JSON mode (the reply is guaranteed to be syntactically valid JSON, with no markdown fences), the output budget was doubled, and if a response still can't be parsed the wizard automatically retries once before reporting an error. The AI Draft screen uses the same JSON mode and a larger budget too.

---

## [2.65.45] - 2026-08-06  ·  _Patch_
**On/Off Switches Render Correctly in Every Settings Row**

### Fixed
- On/off toggle switches placed inside standard form rows could collapse: the track disappeared and the On/Off labels overlapped each other (visible for example on the "How this content was made" switch at the bottom of Settings → API). A general form style was overriding the switch layout; the component now always keeps its shape, everywhere in the admin. The affected row also got clearer spacing between its title and description.

---

## [2.65.44] - 2026-08-06  ·  _Patch_
**AI Draft Now Recognizes Your Saved Gemini Keys, and Generation Rotates Between Them**

### Improved
- Content generation now honors your multiple Gemini keys: if a key hits its quota, is unauthorized, or has been revoked, jekcms automatically retries with the next key in your list - the same rotation the SEO analyzer already had. Previously only the first key was ever used for drafts and wizard articles.

### Fixed
- On fresh installs, saving a Gemini API key in Settings → API and then opening the AI Draft screen still showed an "API key required" warning with the Generate button disabled - the settings form stores Gemini keys in the multi-key list, but the AI Draft screen (and the Content Studio status card) only looked at the old single-key field. Both now read the same key store the settings page writes to, so a key you saved is a key that works.
- Generating a draft could be cut off mid-request on servers with a strict PHP time limit; the AI Draft screen now allows the same generous time window the Content Wizard already used.

---

## [2.65.43] - 2026-08-06  ·  _Patch_
**AI Draft Generation Works Again, and All Five AI Providers Are Now Fully Supported**

### Added
- Claude (Anthropic) and Cohere are now fully working AI providers for content generation. All five providers offered in Settings → API - Gemini, Groq, Cohere, OpenAI and Claude - generate drafts and wizard articles through the same client, each with a sensible default model.

### Improved
- The Content Wizard's article-generation endpoint now enforces the same license check as the wizard screen itself, and logs a diagnostic sample to the server log when an AI response cannot be parsed - making "could not extract JSON" reports actually debuggable.

### Fixed
- The AI Draft screen's Generate button had been failing with a server error on every click since v2.28.0 - an internal file was loaded after the code that needed it. Generating a draft from a topic now works end-to-end again: the article is produced, previewed, and saved as a draft through the quality gate.
- The Test button next to the Groq, OpenAI, Cohere and Claude API key fields used to reply "provider not wired" even for perfectly valid keys. It now performs a real test call against the selected provider - the same code path content generation uses, so a passing test means generation will work too.
- With Cohere or Claude selected as the provider, the AI Draft screen claimed no API key was configured even when one was saved. Provider key lookup now covers all five providers.
- Content pasted with a broken character encoding could make the AI request go out with an empty body, producing a baffling provider error. Invalid bytes are now cleaned before the request is built.
- When AI features are disabled because of the site's license status, the editor now says exactly that and points to the license page - previously it claimed AI was "not configured", sending users to reconfigure settings that were fine.
- AI task-specific settings (such as the SEO analyzer's larger response budget) were being overridden by the global defaults, which could truncate long analyses. Task settings now take precedence, and bulk SEO analysis now writes its suggestions in the site's content language rather than the admin panel language.

---

## [2.65.42] - 2026-08-05  ·  _Patch_
**SEO Preview in the Post Editor Now Always Shows Real Data**

### Fixed
- The search-result preview at the top of the SEO Settings box could render completely empty - just the URL, no title or description - whenever the SEO title and description fields were blank but an SEO record already existed for the post (for example after setting only a focus keyword). Your published page never had this problem: the site falls back to the post title and excerpt, but the preview didn't mirror that. The preview now uses the exact same fallback chain as the live site - SEO title → post title, SEO description → excerpt → content text - so it always shows what Google will actually see.
- The preview also updates live now: typing in the post title, excerpt or slug immediately refreshes the preview (previously it only reacted to the SEO fields themselves), long titles and descriptions are truncated at Google's display limits, and the URL line follows your slug as you edit it.

---

## [2.65.41] - 2026-08-05  ·  _Patch_
**Archive Pages Now Emit Breadcrumbs and a Proper Listing Type**

### Improved
- Category, tag and author archive pages now include BreadcrumbList structured data (Home › Category), so Google can show a breadcrumb trail under these pages in search results - previously only single posts had one. The archive pages are also now typed as CollectionPage instead of a generic WebPage, which more accurately tells search engines they are listing pages. Single posts and the homepage are unchanged.

---

## [2.65.40] - 2026-08-05  ·  _Patch_
**Heading Fixer Capitalizes Turkish Words Correctly**

### Fixed
- The Heading Fixer tool (Advanced SEO → Content) title-cases your headings, but it capitalized the first letter with a routine that follows English rules: a Turkish lower-case "i" became a dotless "I" instead of the correct dotted "İ". So on Turkish sites a heading like "içerik yönetimi" was turned into "Içerik Yönetimi" instead of "İçerik Yönetimi", and every word starting with i (izmir, internet, iş…) was mis-capitalized. Capitalization now follows the site's content language: Turkish sites get the correct İ/ı casing, English sites are unchanged (i → I). "ışık" → "Işık", "içerik" → "İçerik".

---

## [2.65.39] - 2026-08-05  ·  _Patch_
**A Failed Security Check No Longer Looks Like a Server Crash**

### Fixed
- When an admin action failed its CSRF security check - most commonly a benign case: you left a tab open long enough for the token to rotate - the server replied with HTTP status 419. That code is not part of the official HTTP standard, so Apache rewrote it to 500 on the way out, and the browser showed a scary "500 server error" for what was really just an expired token. The request is now rejected with the standard 403 Forbidden, which Apache passes through unchanged, so the admin gets the correct "please reload and try again" response and server logs stop showing phantom 500s. This affects every admin form and AJAX action, not only the SEO tools.

---

## [2.65.38] - 2026-08-05  ·  _Patch_
**Correct Social-Share Image Dimensions and Turkish Word Counts**

### Fixed
- The og:image:width / og:image:height tags were hardcoded to 1200×630 for every share image. Sites that use portrait featured images (common on recipe, pets and Pinterest-focused blogs) were telling Facebook, LinkedIn and Twitter the image was landscape, so the social-card preview came out cropped or letterboxed. The tags now report the image's real dimensions (read from the file), and are omitted entirely when the size can't be determined - a wrong size is worse than none.
- Word counts and "X min read" estimates were computed with a routine that only understands the English A–Z alphabet, so Turkish letters (ü, ı, ğ, ş, ç, ö) were treated as word breaks - "güzel" counted as two words. This inflated the reading-time badge, the JSON-LD wordCount and the schema "time required" value by roughly 40% on Turkish sites. All of these now count whole Unicode words, matching the SEO analyzer, so the numbers are correct across the article, its structured data and every theme.

---

## [2.65.37] - 2026-08-05  ·  _Patch_
**Traffic Setup Score Reads 0% Until You Connect a Channel**

### Fixed
- After the previous fix, a brand-new site still showed 17% instead of 0%. The AI-crawler policy was being counted as a completed setup step, and since it defaults to "allow all," every fresh site got that one step for free. But that setting is about letting bots read your site (inbound), not about distributing your content (outbound), so it never belonged in the distribution setup score. It has been removed from the calculation - a site with nothing connected now reads 0%, and the score rises only as you actually connect social, Pinterest, IndexNow, WebSub or the newsletter. The AI policy is still shown in the card, just not counted.

---

## [2.65.36] - 2026-08-05  ·  _Patch_
**SEO and Setup Scores Start at 0 on a Fresh Site**

### Fixed
- The dashboard's Traffic Control ("Distribution setup score") showed 48% on a brand-new site with nothing configured. It was built as "100 minus penalties," and because the penalties never summed to 100 the score floored around 48 no matter what. It is now a true completion score - done setup steps ÷ applicable steps - so an unconfigured site reads 0% and rises as you connect social, Pinterest, IndexNow, WebSub and the newsletter. Queue/bounce errors are no longer mixed into the score; they stay in the issues list.
- The single-post SEO analyzer showed 29/100 before you typed anything. Two categories scored full marks on a blank post: readability (an empty draft trivially has "no long paragraphs or sentences") and schema (a blank draft defaults to "auto"). Both are now only graded once there is real content, and a post with nothing entered reads 0. The posts list and the server-side recalculation were aligned the same way, so a blank post is 0 everywhere instead of 29 in the editor and 5 in the list.
- The AI analysis endpoint returned a 500 error for a non-POST request; it now returns a clean 405 Method Not Allowed.

---

## [2.65.35] - 2026-08-05  ·  _Minor_
**A Professional Media Library: Drag to Select, Edit Alt Text Without Leaving the Page**

### Added
- WebP and AVIF quality are now configurable from settings, with safe universal defaults (WebP 82, AVIF 60). As before, uploaded JPEG/PNG files are converted to a modern format and the original is not kept, keeping your uploads folder lean.

### Improved
- The Media library now works like a modern media manager. Drag a rectangle across the grid to select several images at once, or Ctrl/Cmd-click to add and remove items individually. A floating action bar appears with the count and one-click Delete, so bulk actions no longer need the dropdown.
- Each image has a pencil button that opens a slide-in panel where you can edit the title, alt text and caption without leaving the page - with a live character counter and guidance to keep alt text under ~125 characters. Images still missing alt text are marked with an "Alt missing" badge, and the badge clears the moment you add one.
- The library header now shows WebP and AVIF support at a glance, plus how many items are still missing alt text or a caption, so accessibility and SEO gaps are easy to spot.

---

## [2.65.34] - 2026-08-05  ·  _Patch_
**Your FAQ Now Shows on the Page, and Autosave Is Calmer**

### Fixed
- The FAQ questions and answers you enter under Structured Data were only sent to search engines as hidden schema - they never appeared on the page for readers. They now render as a clean expand/collapse "Frequently Asked Questions" section at the end of the article, on every theme. (This also matches Google's own requirement that FAQ content be visible on the page.)
- Autosave ran every 30 seconds, which was more often than needed and could collide with the editor switching a new post into draft-edit mode. It now runs every 2 minutes.

---

## [2.65.33] - 2026-08-05  ·  _Patch_
**URL Slugs Keep Turkish Letters When a Draft Is Saved**

### Fixed
- As you typed a title, the URL slug was built correctly ("Sokak Modası" → sokak-modasi). But the first time the draft was saved - by autosave or the Save button - the slug was rebuilt by a different, broken routine that dropped Turkish letters instead of converting them, turning sokak-modasi into sokak-modas. Because the editor then re-read that broken slug, a manual save kept it broken too. All slug generation now goes through the single correct routine that converts Turkish letters (ı→i, ş→s, ğ→g…) rather than dropping them.

---

## [2.65.32] - 2026-08-05  ·  _Patch_
**Checklist Boxes Line Up With Their Text**

### Fixed
- In a checklist, each checkbox sat slightly above its line of text. The box is now vertically centered on the first line of the item, so the list reads cleanly - and on a checklist item that wraps to two lines the box still lines up with the first line.

---

## [2.65.31] - 2026-08-05  ·  _Patch_
**Tables, Checklists and Captions Look Right on the Page**

### Fixed
- In the posts list, the row "Trash" action did nothing when clicked. The row's little form was nested inside the bulk-actions form, which browsers quietly ignore; the click is now handled correctly and the post moves to Trash. Restore, Delete and the "add sample content" button in the same list were affected the same way and are fixed too.
- Tables written in the editor appeared on the page as plain text with no borders or spacing. They now have proper borders, a shaded header row and cell padding, and scroll sideways on narrow screens instead of overflowing.
- Checklists (task lists) showed a bullet next to each checkbox with the text on a separate line. They now render as a clean checkbox and text on one line, with checked items struck through.
- An image caption sat far below its image, looking disconnected. It now sits directly under the image, centered and quietly styled.
- When a brand-new post was first saved automatically as a draft, the Revisions panel and the preview-link button did not appear until a manual reload - because the page was still showing its "new post" layout. The editor now switches to the full draft-editing view once the draft is saved, without interrupting your typing.

---

## [2.65.30] - 2026-08-05  ·  _Patch_
**Analytics Daily Totals No Longer Drift**

### Fixed
- ZeroTrack Analytics builds a daily summary from visited paths and referrers. If a single visit carried text in a broken encoding, saving that whole day's summary could fail. The summary now stores such values safely, so a day's totals are never lost to one unusual request.

---

## [2.65.29] - 2026-08-05  ·  _Patch_
**Analytics Reach Subfolder Installs - and Forms Never Crash**

### Fixed
- On a site installed in a subfolder, ZeroTrack Analytics silently recorded nothing: the visit beacon was sent to the domain root, where nothing answers. It now targets the install itself, so visits are counted wherever jekcms lives.
- The newsletter, comment and contact forms answered with a server error when a field arrived in an unexpected shape. They now reject such input politely instead of failing the page.
- Recipe schema times typed as plain numbers - "15" instead of the ISO form - were published as-is, which fails Google's Rich Results validation. Times are now normalised on output ("15", "15 min" and "15 dk" all become PT15M), and a value that cannot be understood is left out rather than published broken.

---

## [2.65.28] - 2026-08-05  ·  _Patch_
**What You Type in the SEO Panel Is What Google Sees**

### Fixed
- The social share image chosen in the post editor was saved but never shown: every theme kept using the featured image when a post was shared. The image you pick is now the one social networks display.
- On the Lifestyle, News and Pets themes the SEO title you wrote was ignored - the browser tab and search results showed the plain post title instead. Lifestyle also ignored the SEO description. All three now honour the SEO panel.
- On the Health theme, category, tag, search and author pages all carried the same title - just the site name. Each archive now gets its own descriptive title, as on the other themes.
- A post whose SEO title field was cleared ended up with a browser-tab title that began with the separator, like " | My Site". It now falls back to the post title.
- A featured image stored with an extra path prefix produced a broken image address and silently dropped the share image. The prefix is now corrected on the way out.

---

## [2.65.27] - 2026-08-05  ·  _Patch_
**Search Returns Posts, Not Legal Pages**

### Fixed
- Site search on the Lifestyle, Minimalist and Tech themes returned pages - privacy policy, terms, cookie policy - mixed in with blog posts, and counted them in the result total. Search now returns posts only, and the count matches. The Pets theme's "not found" page listed pages among its recent posts for the same reason.
- A malformed request could make any page answer with a server error. Sending a form field in the wrong shape was enough; the page returned HTTP 500, which search engines read as "this page is broken". Such requests are now ignored instead of failing the page. The same applied to the login, contact and comment forms.
- Content carrying an older character encoding - typically brought over from WordPress - could stop a meta description or a URL slug from being generated, which in turn could halt an import. The text is now repaired as it comes in.
- Under the same conditions, media details, SEO analysis records and scheduled task logs could fail to save. They now store the repaired text instead of failing.

---

## [2.65.26] - 2026-08-05  ·  _Patch_
**The Dashboard Stops Counting Pages as Posts**

### Fixed
- The dashboard greeting could report posts you had not written. Publishing pages - the legal pages generator creates several at once - was counted as "5 posts published today", while the content calendar right below it correctly showed nothing for the same day. The greeting now counts posts only, so the two agree.
- The "Scheduled" list on the dashboard also showed scheduled pages among the posts. It now lists posts only, matching the drafts list next to it.

---

## [2.65.25] - 2026-08-05  ·  _Patch_
**Author Selection Works - and Your SEO Fields Stay Put**

### Fixed
- The Author dropdown in the post editor was empty on a newly installed site, so there was no way to say who a post belongs to. It now lists everyone who can write on the site - the administrator included - and opens on the account you are signed in with.
- When you did choose an author, your choice could be quietly replaced with a different writer on sites that have more than one. The name you pick is now the name that is saved.
- Text carrying an older character encoding - most often content brought over from a WordPress site - could stop a post from saving, or let it save while silently discarding the whole SEO panel with it: meta title, description and focus keyword all disappeared without a word. Such text is now repaired as it comes in and the SEO fields are kept.
- On installations served over a non-standard port, every save in the admin panel was refused as a security failure, which left the panel unusable. Ports are no longer part of that check.
- A writer account could publish a post under someone else's name, and a post could be assigned to a deleted or subscriber account. Both are now rejected on the server.

---

## [2.65.24] - 2026-08-04  ·  _Patch_
**Your Logo Shows Up - and You Decide How Big**

### Added
- Görünüm → Customize now has a logo height control for the header and the footer. Each theme starts from a sensible default for its own header, and you can change it with a slider; the width follows automatically and the aspect ratio is never distorted.

### Fixed
- A logo uploaded under Settings → Brand did not appear in the header or footer on several themes - the favicon, social share image and search-engine logo were all correct, only the site itself never showed it. Every theme now displays it.
- Saving your profile failed with a server error whenever social links were filled in. Saved links were not being shown back to you either. Both are fixed.

---

## [2.65.23] - 2026-08-03  ·  _Patch_
**Sites Stay Crawlable When the Database Is Busy**

### Fixed
- On shared hosting the database refuses new connections once the account hits its simultaneous-connection ceiling. A page that hit that moment returned HTTP 500 - the code search engines read as "this page is broken", which costs indexing. Measured under a parallel crawl, 1.7% to 6.7% of requests were failing this way.
- The connection is now retried briefly with a randomised backoff, so short collisions resolve invisibly. If the database is still unreachable, the page answers 503 with Retry-After instead of 500 - the signal that means "temporarily busy, come back" rather than "broken".
- Error responses are no longer cacheable, so a CDN cannot keep serving an outage page after the site has recovered.
- About page (travel theme): a stray backslash was printed in the "Popular topics" text.

---

## [2.65.22] - 2026-08-03  ·  _Minor_
**Footer Designer, Now in Every Theme**

### Added
- Appearance → Footer now opens the full footer designer in every theme: pick one of eight layouts, build your own columns (menu, categories, text, newsletter, contact, brand), set the brand block, social icons and bottom bar - with a live preview.
- Previously only one theme had this; the other thirteen offered a handful of fields. The designer now lives in the core, so any theme gets it.

### Fixed
- A footer saved before this release no longer changes your site on its own - the new designer only takes over once you save it yourself.

---

## [2.65.21] - 2026-08-03  ·  _Patch_
**Sidebar Label Fix**

### Fixed
- On Turkish installs the sidebar link for footer settings still read "Footer" instead of matching the tab name.

---

## [2.65.20] - 2026-08-03  ·  _Patch_
**Appearance → Footer Opens the Footer Settings Directly**

### Fixed
- Clicking Appearance → Footer bounced you to a different screen, which read as "this theme has no footer settings". The menu item now opens the footer settings directly, with no redirect in between.
- The sidebar item was still labelled "Footer" in Turkish; it now matches the tab name, "Alt Bilgi".

---

## [2.65.19] - 2026-08-03  ·  _Patch_
**Footer Tab Is Visible Again**

### Fixed
- In every theme the Footer settings were folded into the Advanced panel, so clicking Appearance → Footer opened Advanced and no Footer tab was anywhere to be seen. Footer is now its own tab, right next to Menu.
- Three tab labels in one theme were still in English.

---

## [2.65.18] - 2026-08-03  ·  _Patch_
**Menu and Footer Customization in Every Theme**

### Fixed
- Five themes - including the one new sites start with - opened an empty screen when you went to customise the menu or the footer. Every theme now has both.
- The "Copyright text" field under Appearance → Footer was saved but never appeared on the site. It works now, and supports {year} and {site_name} placeholders.

---

## [2.65.17] - 2026-08-03  ·  _Patch_
**Dark Mode Switch Fixes**

### Fixed
- In one theme the dark mode switch stopped responding after moving to another page, and only worked again after a refresh.
- In two themes the dark mode switch did nothing at all.
- Because those switches never worked, their dark palettes had gone unchecked: several cards kept a fixed white background and turned white-on-white in dark mode. Both themes are now readable in dark mode.

---

## [2.65.16] - 2026-08-03  ·  _Patch_
**Readability, Pages and Checkout Reliability**

### Improved
- Text contrast across themes was reviewed and raised where it fell short, improving readability and accessibility scores.
- Upgrading from the free plan to a paid licence now carries your existing site over instead of leaving it unlicensed.
- Licence checks are more forgiving of temporary network problems and no longer misread addresses that start with www.
- Password reset and update downloads fail less often on slow connections.

### Fixed
- Order confirmation after payment could fail to record. Payments now complete reliably.
- Visitors whose device is set to dark mode could see unreadable text on some themes. Light and dark are now both checked.
- About and Contact pages written in the admin were ignored by several themes and never appeared on the site. They now show up.
- The homepage slider is aligned with the header width, keeps its rounded corners and shadow, and no longer clips its text on phones.
- Page numbers in one theme were listed vertically with bullet points instead of a row of buttons.
- The editorial box under articles had no styling and blended into the article text.
- Social icons in one theme's footer were invisible.

---

## [2.65.15] - 2026-08-02  ·  _Patch_
**Stability & Integrity Improvements**

### Improved
- Internal reliability and integrity improvements across the core. No changes to how you write or manage content.

---

## [2.65.14] - 2026-08-02  ·  _Patch_
**License Seats Stay in Sync**

### Fixed
- When a site's seat is released from the customer panel, that change now takes effect on the site itself. Previously a site could keep running on a seat that had already been freed, so the seat count and what was actually installed could drift apart. The admin now re-checks with the license server shortly after you open it and, if this domain is no longer registered to the license, shows a clear notice with a one-click reactivation link.

---

## [2.65.13] - 2026-08-02  ·  _Minor_
**What You Write Is What You Get**

### Added
- Galleries: multiple images render as a responsive grid, and clicking one opens it full-screen in a lightbox.

### Improved
- The editor now matches the published page. Paragraph spacing and Shift+Enter line breaks looked one way while writing and another way live - a shared content-typography standard now drives both the editor and every theme, so what you see in the editor is what readers get.
- A single, modern icon set (Lucide, self-hosted) replaces scattered inline SVGs. The news theme's Font Awesome CDN dependency is gone - icons now load from your own server, better for privacy, offline installs and speed.
- Images can now be placed left or right with text wrapping around them (like a magazine layout), or centered - straight from the editor's align buttons.
- The automatic logo is now also produced as a PNG, so Google's Organization logo and social shares get a real raster image instead of an SVG some platforms won't render.

### Fixed
- The homepage slider now actually works. Its settings (slide count, autoplay, duration, arrows, dots) were in Customize but no theme shipped a slider template, so choosing "Slider" quietly fell back to a plain hero. A universal slider template now honours every setting, in any theme.

---

## [2.65.12] - 2026-08-02  ·  _Patch_
**A Sharper Brand Image**

### Improved
- The automatic brand-image generator got a real upgrade. Your social share image (OG) now carries a proper corporate signature - a domain line along the bottom, depth on the title, and a lifted monogram badge - instead of a flat, generated look. Shared links finally look like they belong to a brand.
- The Branding screen's template picker now shows what each layout actually produces - badge, headline, tagline and signature line - with clean square corners, so you pick by seeing the real composition instead of guessing from two flat bars.
- The social share image is now managed in one place - Branding. The duplicate field that also lived in the SEO tab is gone, replaced by a pointer, so there's no more confusion about which one the site actually uses.

### Fixed
- Deactivating your license from the admin now actually brings the license warning back. Before, "Deactivate" cleared only part of the stored license, so the panel still believed a valid license was present and the reminder banner never returned - the deactivation was effectively invisible. It now clears the full local license state, and works even when only the settings-side token was left behind.

---

## [2.65.11] - 2026-07-29  ·  _Patch_
**A Fresh Install Tells the Truth**

### Improved
- Theme previews in the setup wizard are now twice the size, so you can actually see what you are choosing. Hovering a card reveals a "View demo" link that opens the live theme showcase in a new tab - pick with your eyes, not from a thumbnail.
- On the wizard's finish screen, "View Site" now opens your site in a new tab, so the completion page with your next steps stays where you left it.

### Fixed
- Right after installation the admin greeted you with "License validation has not succeeded for 999 days" - alarming, and not what was happening. When no license key has been entered yet, the panel now simply asks you to enter it; the day counter only ever appears after a real validation has aged.
- The free edition's Updates screen claimed every theme and 13 plugins were installed. "Installed Components" now reports what is actually on your server - and when you upgrade to a paid license, the missing premium components are offered for install exactly as before.
- On installs without the distribution plugins, the dashboard showed a "Traffic Control" panel with a made-up setup score and links to screens that don't exist. Plugin panels now appear only when the plugin is actually installed, and the score is computed only from the channels you have.

---

## [2.65.10] - 2026-07-29  ·  _Patch_
**Quizzes Speak Your Panel's Language**

### Added
- The Recipe plugin now has a place in the admin menu. It used to work invisibly - recipe data is filled in per post in the editor - so there was nothing to click and no way to see which posts carry a recipe card. A Recipe Cards screen now lists those posts with their status, links straight to the editor, and explains where the data lives.

### Fixed
- The quiz screens now follow the panel language. On a Turkish panel the list page greeted you with "New Quiz", "All / Published / Draft", "Search quizzes…", "No quizzes found" - and the editor's placeholders and buttons were English too. Every label on the list and editor screens now reads in the panel language, and the search row uses the same layout as the rest of the panel instead of a stacked, misaligned one.
- Opening a quiz screen before the plugin was ever activated no longer ends in a server error. The quiz tables were created only when the plugin started; the screens now create them on first visit, the same self-healing the contact form received.

---

## [2.65.9] - 2026-07-29  ·  _Patch_
**The Messages Link Opens the Messages**

### Fixed
- The Contact Form entry in the admin menu answered "not found". The messages screen moved to its current address a while ago and old bookmarks were being redirected - but the menu itself still pointed at the old address, which redirects only from the old location, not from the one the menu produced. The menu now links straight to the messages screen.

---

## [2.65.8] - 2026-07-29  ·  _Patch_
**License State Is Not Public Reading**

### Security
- Your installation's internal state files - version.json and VERSION.txt - are no longer served over the web. They hold licence and component details that belong to your admin panel, not to the public internet; the panel keeps reading them from disk exactly as before, so nothing changes in daily use.

---

## [2.65.7] - 2026-07-29  ·  _Patch_
**The Wizard Cleans Up After Itself**

### Security
- The setup wizard now proves its own files are gone when installation finishes. The wizard and the package zip were already being deleted at the end, but the deletion was never checked - if the server refused it, both files stayed behind without a word, and a forgotten installer is an open door. Removal is now verified on disk, and when any file survives, the finish screen names it and gives exact instructions: open FTP or your hosting file manager, go to the site root, delete these files. Same behaviour on the paid and the free package.

---

## [2.65.6] - 2026-07-28  ·  _Patch_
**Only Your Software on Your Server**

### Changed
- Where the free edition stops, it now says so and shows what a paid plan adds. The plugins page, the themes page, the footer editor and the post editor each carry the same short card - what is closed, what opens, and a link to the plans in your customer portal - instead of an empty screen or a missing page.

### Fixed
- The footer editor no longer ends in a missing page. It used to forward every unsupported theme to the theme customizer, which the free edition does not ship - so the link answered "not found". It now explains where the footer logo lives on the free edition and links straight to it, and the menu entry is hidden when neither editor is available.
- The SEO analysis panel is no longer shown on the free edition. It appeared in the post editor and reported nothing, because the scoring engine is part of the paid package. The save and preview bar above it stays exactly where it was.
- The License screen now knows the free plan. A site running a valid free license was labelled "Unlicensed" on both the License and Updates screens, because the free tier was missing from the plan table - the product did not recognise the license it had issued itself. Plan names also read in the panel language now instead of always in English.
- Paid plans no longer show bought features as switched off. The feature badges came from an older tiering in which Personal had no premium themes and Standard had no plugins; every paid plan includes everything and only the number of sites differs, so the badges said otherwise to paying customers.
- A fresh installation no longer answers with an error on its own home page. The table that records reads was created only when the first post was viewed, but on a new site the first page anyone opens is the home page - and the Minimalist theme reads that table to build its popular-posts list. The table is now part of the installation, and the Reports screen, which is built entirely on it, opens on a brand-new site as well.

### Security
- The setup wizard belongs to whoever opens it first. The first visit claims the wizard for that browser session, and a session from another address is refused while installation is still in progress; the way out is one line on screen: delete config/.install-claim. The claim expires by itself after twelve hours, so an abandoned setup never locks the site permanently.

### Removed
- The installation package no longer carries storefront code that belongs to jekcms.com rather than to your site. Those files could never run on your server - the tables they need are not part of the product schema - so all they did was produce a broken page on your own domain and an error entry in your log. Your installation is smaller and quieter without them.

---

## [2.65.2] - 2026-07-28  ·  _Patch_
**One Language Per Page**

### Fixed
- Theme wording now follows the site language everywhere, not only in the footer. Sixty-six labels in the bundled themes carried a single hard-coded default - some English, some Turkish - so a page could show both at once. Each label now carries both languages, and the page language attribute follows the site setting instead of the language declared by the theme.

---

## [2.65.1] - 2026-07-28  ·  _Patch_
**A Site That Behaves: Logo, Language and Newsletter**

### Added
- Setup wizard: the site language and the admin panel language are chosen separately during installation, instead of being inherited from the language of the wizard itself.
- Setup wizard: the theme step shows a real preview of each theme instead of a coloured strip.

### Fixed
- The newsletter form no longer appears on installations that do not have the newsletter plugin. The free edition ships without it, yet themes still printed the form on every page - and a visitor who typed an email received a server error. The interface is now drawn only when the feature exists, and the endpoint answers "not found" instead of failing.
- A logo uploaded during setup now also appears in the footer. The footer was reading a separate setting and, when it was empty, printed a fixed letter left over from the original site the theme came from - so the site name could be anything and the footer still showed the same initial. You can still set a different footer logo, or remove it, under Appearance.
- Theme wording follows the site language. A site installed in Turkish had Turkish legal pages but an English footer, newsletter box and "Page Not Found" screen - two languages on one page. Theme labels may now carry both languages, and an English label from a theme no longer leaks onto a Turkish site.

---

## [2.65.0] - 2026-07-28  ·  _Minor_
**Update Channel Restored, and a Real Path from Free to Paid**

### Added
- Güncellemeler screen: components your plan covers but your installation does not have can now be downloaded one by one. Coming from the free edition, premium themes and plugins were never on disk, and the channel only ever offered updates for what was already installed - so a paid plan delivered nothing until the whole package was reinstalled by hand.
- Customer portal: a free licence now shows the paid plans, and once a paid licence exists the site can be moved onto it in one click. A domain belongs to one licence at a time, so the new licence previously could not be added while the free one still held the site; the move does both steps at once and does not spend a slot from the 30-day move allowance.

### Fixed
- Updates could be listed but never downloaded. The key used to verify the signed update manifest was rotated on the server and the matching key never reached the product, so every install refused each package with a verification error while the panel still advertised the update. The current key now ships with the product; core, theme and plugin downloads work again. This is the single most important reason to install 2.65.0.

### Security
- A licence upgraded in place from the free edition now receives a newly issued key. The key format itself marks a licence as free, so raising only the plan column would have left the customer paying for a plan the update channel still treated as free.

---

## [2.64.1] - 2026-07-28  ·  _Patch_
**Security Fix: Contact Notification Email Headers**

### Fixed
- Replies to a contact notification now go to the person who wrote the message. The reply-to address was being set through a method the mailer did not have, so the call quietly did nothing.
- A site name containing characters that look like a pattern reference no longer corrupts the header when the brand name is printed next to a square logo.

### Security
- The subject a visitor types into the contact form went into the notification email header as-is. A crafted subject could therefore add headers of its own - enough to have the site send mail to addresses the owner never chose, from the site's own domain. Every value that reaches a mail header is now stripped of line breaks and encoded, on both the SMTP and PHP mail paths, and recipient addresses are validated before use. Sites running 2.64.0 with the new contact notification should update.
- The AI draft screen now requires an administrator, matching the other content screens. It previously accepted any signed-in account, so an editor or author could generate content with the site's own API key.

---

## [2.64.0] - 2026-07-28  ·  _Minor_
**A Setup Wizard Worth The First Impression - And A Contact Form That Delivers**

### Improved
- The setup wizard was rebuilt around the first impression: a welcome that says what will happen, the four steps shown up front, the three ways to start side by side on one row, system checks in two columns, and motion that points at what matters. It respects reduced-motion settings and works the same on a phone.
- The contact form now brings its own appearance. It used to inherit whatever the theme happened to provide, which on most themes was nothing - raw browser fields with labels beside them. Themes that style the form themselves are left untouched.
- The wizard asks for the administrator name properly instead of silently filling in "Admin", and offers only the themes that are actually inside the package you are installing.

### Fixed
- The setup wizard would not start. A single unescaped apostrophe in a Turkish label broke the whole page script, so the wizard opened with empty labels and a spinner that never stopped. Every download since 2.60.0 carried it. The wizard now parses in both languages and a release check keeps it that way.
- Contact messages were being lost. On some installations the messages table had never been created - it was only built when a plugin was activated or an administrator happened to open the messages page - so submissions vanished while the visitor was told "message received". The table is now created the moment a message needs to be stored.
- No email ever went out for a contact message. The message sat in the panel and the site owner heard nothing. Owners now receive a notification with the sender set as reply-to, so a reply is one click away.
- A contact message could disappear silently. Four separate anti-spam paths dropped the message and still answered "sent". Nothing is discarded any more: a suspicious message is stored under Spam with the reason attached, so a false alarm can be recovered instead of lost.
- The spam filter was tuned for comments and flagged ordinary contact messages - a plain message could land in Spam and never reach the owner. Contact submissions now only count as spam on decisive signals, and lesser suspicion is recorded as a note instead of blocking the message.
- A stray search box appeared next to the logo on desktop headers. The in-menu search guarantee was modifying the page on load; it now only appears when the mobile menu opens and is removed when it closes.
- An uploaded brand logo could overflow the header at its natural size. Every theme now caps the header logo, and a square logo (an icon rather than a wordmark) is shown with the site name beside it instead of leaving the brand nameless.
- Related articles showed an initial instead of the author photo, while the same card showed the photo everywhere else.
- On the finance theme, the newsletter box in category and author pages stretched down the whole page, and the author header was hard to read on its coloured band.

---

## [2.63.5] - 2026-07-27  ·  _Patch_
**The Search Sits At The Top Of Every Mobile Menu**

### Improved
- Where a theme already puts a search inside its mobile menu, it is now moved to the top and given the same full width as everywhere else. The travel theme kept it at the very bottom, below every link, where it was easy to miss. All fourteen themes now open the menu the same way: search first, then the links.

---

## [2.63.4] - 2026-07-27  ·  _Patch_
**Search Always Inside The Mobile Menu**

### Fixed
- The mobile menu now always contains a search field. The search icon in the header disappears on narrow screens in different ways from theme to theme - one hides it at a breakpoint, another runs out of room, a third has it switched off in the theme settings. Rather than chase each theme, the menu itself now guarantees it: if the menu has no search of its own, one is added at the top. Themes that already put a search there keep theirs.

---

## [2.63.3] - 2026-07-27  ·  _Patch_
**Search On Mobile, In Every Theme**

### Fixed
- The search button was missing from the mobile header in the finance theme. Its buttons sat inside the navigation element, and the theme hides that element on small screens, so the search and day/night buttons went with it. They now sit outside it and stay visible.
- The personal and trends themes had no search on phones at all: the header search box is hidden on small screens and nothing replaced it. Both now carry a search field at the top of the mobile menu, the way the pets theme already did.
- The touch-target rule no longer resizes custom switches. The day/night control in the trends theme is a pill-shaped switch, and a 40px minimum turned it into a black circle.

---

## [2.63.2] - 2026-07-27  ·  _Patch_
**A Readable Mobile Menu In Dark Mode**

### Fixed
- In dark mode the mobile menu showed dark text on a dark panel, so the links were almost invisible. The shared mobile menu pinned its colours to light values for every theme, and nothing set the matching dark ones. The menu now reads the theme you are actually in, and follows it even if you switch the theme while the menu is open.
- The order of the header buttons on phones and tablets is now day/night, then search, then the menu button on the far right.

---

## [2.63.1] - 2026-07-27  ·  _Patch_
**Mobile Header, Dark Documentation, Readable Turkish**

### Fixed
- On phones and tablets the search and day/night buttons now sit on the right, next to the menu button, in that order. They used to be pushed up against the logo while the menu button stood alone at the far edge. The layout is the same in all fourteen themes.
- Documentation pages follow dark mode again. They were asking for colours that were never defined; a colour the browser cannot resolve makes it drop the whole line, so the backgrounds stayed white with no error anywhere.
- Turkish text that had been stored through the wrong character set, showing accented letters as pairs of unrelated symbols, has been repaired across the site.

---

## [2.63.0] - 2026-07-27  ·  _Minor_
**Empty Screens, Dark Logo And Instant Refresh**

### Improved
- On the Turkish site every page address is now Turkish: the cookie policy moved from /tr/cookie-policy to /tr/cerez-politikasi, with the old address redirected so existing links keep working.
- Language alternate links now describe the page you are actually on. Documentation sub-pages were all announcing the documentation index instead of themselves, which made search engines discard the annotation for a third of the site.

### Fixed
- An admin page could stop rendering halfway through, leaving everything below the greeting blank. A single empty date, image or e-mail column coming from the database was enough to do it. Every display helper now tolerates empty values, so one missing field can no longer take down a whole screen.
- The dark mode logo you upload under Settings → General → Branding is now the logo that appears in dark mode. Some themes were guessing it from the light logo's filename instead of reading your setting, which showed an unrelated file or a broken image.
- Uploading a logo now takes effect immediately. The address of the file carries a stamp derived from the file itself, and saving settings clears the CDN cache as well, so you no longer wait for the old copy to expire.
- Publishing or editing a post also refreshes the CDN copy of your home page, feed and sitemap.
- File sizes of zero are shown as "0 B" instead of producing a warning.

---

## [2.62.5] - 2026-07-27  ·  _Patch_
**Update Confirmation Shows The Version You Just Installed**

### Fixed
- The confirmation message after a core update now shows the version that was installed.
- Theme and plugin updates also name the component's new version in the confirmation message.

---

## [2.62.4] - 2026-07-27  ·  _Patch_
**Reliable Rollback For One-Click Updates**

### Fixed
- The backup taken before a core update now covers every file that update changes, so restoring it returns the site to exactly its previous state.
- Version information is included in the backup. After a rollback the admin panel and the update service report the same version.
- Your media is never placed in an update backup, so backups stay small and your files are untouched.

---

## [2.62.3] - 2026-07-27  ·  _Patch_
**Security Follow-Up: Environment Detection And Content Visibility**

### Security
- A site decides whether it is running locally by looking at the server itself, never at the address a visitor sends. Local development is unaffected; set the JEK_ENV environment variable if you want to pin the mode.
- Private network address matching was tightened, so lookalike external addresses are not treated as local.
- Posts marked private are now hidden not only on their own page but also in archives, search, related and featured lists, the sitemap and the RSS/Atom/JSON feeds. This matters for sites migrated from WordPress, where private posts arrive as published. Administrators and editors still see everything in the panel, and an author still sees their own.
- SVG files in a WordPress package are scanned as content during import; files carrying scripts or external references are not accepted. Static SVG logos import normally.

---

## [2.62.2] - 2026-07-27  ·  _Patch_
**Security Release: Stricter Input Validation And Reliable Throttling**

### Security
- Environment detection is decided by the server itself rather than by anything a visitor sends, so an installed site always runs in production mode.
- Rate limiting on login, API and upload paths is now accurate under concurrent traffic.
- Restoring a backup only accepts a .zip inside your own backups directory. Any other path is refused.
- A WordPress package import writes only recognised media files. Anything else in the package is skipped and counted, and never lands in your uploads folder.
- On an already-installed site, the setup wizard's remaining steps - including the WordPress cleanup - are tied to the browser session that performed the installation.
- The support endpoint gives the same answer for every licence key it does not accept, and is rate limited.
- The contact form links a message to a customer account only when the sender is signed in as that customer; everything else is filed as a guest request.
- Language alternate links are escaped on output and built from a sanitised page name.
- Newsletter click tracking verifies a signature before redirecting, so tracking links always lead where they say they do.
- The newsletter queue worker only runs with the configured cron secret. Running it from a real cron job is unchanged.
- Outgoing mail requires an encrypted connection: if TLS cannot be negotiated the send is aborted, and the newsletter mailer verifies the server certificate.

---

## [2.62.1] - 2026-07-27  ·  _Patch_
**Security Release: Tighter Role Boundaries And A Leaner Installation Package**

### Fixed
- Theme stylesheet and script addresses now carry a stamp derived from the file itself. Before this, a corrected theme file could sit on the server for months while browsers and the CDN kept serving the old copy for up to a year.
- Signing in on jekcms.com now updates the header immediately instead of leaving the "Sign In" button in place.

### Security
- The installation package is leaner: distribution-side components that a site owner never runs are no longer part of it.
- Admin screens that affect the whole site - the ad manager, banner editor and comment import - require an administrator account.
- Authors can edit, trash or delete only their own posts and their own media. Bulk actions skip anything that belongs to someone else and tell you how many items were skipped.
- The newsletter subscriber list and campaign sending are administrator-only.
- The order confirmation page shows an order only to the customer it belongs to.
- Invoice PDFs live in a directory that is closed to the web and carry a random filename. They remain downloadable from your customer portal, where ownership is checked.
- A licence that has been revoked or suspended cannot download the installation package.
- A post marked private is not served to visitors on its own page. Administrators and editors still see it.
- The example environment file ships with obvious placeholders, so a fresh installation always generates its own signing keys.

---

## [2.62.0] - 2026-07-25  ·  _Minor_
**Move From WordPress With One File: The jekcms Migrator Plugin**

### Added
- A WordPress plugin that packs your whole site into one file. Install "jekcms Migrator" on your WordPress site, press Start export, download the .zip -- that is the entire WordPress side. No database host, user or password, and no server-to-server MySQL connection, which most shared hosting blocks anyway. The export runs in batches and saves its progress, so sites with thousands of posts finish without hitting PHP time limits.
- The package carries posts, pages and drafts, the category tree with its parent-child structure, tags, authors with their bios, approved comments, menus, media files, SEO titles and descriptions from Yoast, Rank Math or All in One SEO, and a redirect map from every old URL to its new address.
- Two ways to bring the package in: the setup wizard has a third scenario ("Import a WordPress package") for brand-new installs, and an existing site takes it from Admin panel -> Import -> WordPress package. Both use the same import engine, so both apply exactly the same rules.
- Imported images are copied into your own uploads folder and the addresses inside the content are rewritten to those local copies -- including the scaled variants WordPress writes into post bodies. Your images keep working after the old site goes offline.
- Old WordPress URLs are installed as 301 redirects during the import, so links in search results and on other sites keep working.
- The plugin is in the Downloads section of your customer portal, in English and Turkish.

---

## [2.61.0] - 2026-07-24  ·  _Minor_
**Google Console Grows Up: Connect With One Click -- No Cloud Console -- and Real Performance Charts**

### Added
- Connect with your Google account in one click -- like the big-name SEO plugins. Press "Connect with Google", sign in, approve; done. No Google Cloud project, no API enabling, no client ID/secret. The flow runs through jekcms's central OAuth relay: tokens are handed to your site server-to-server with a one-time code and never appear in a browser URL. The old "your own Cloud app" method remains as an advanced option.
- Search Console now shows real charts and breakdowns: a clicks-and-impressions performance chart over the whole period, separate CTR and average-position trend charts, plus device and country breakdown tables -- alongside the existing top queries and top pages.
- Analytics gained a daily users-and-sessions chart for the selected period.

### Fixed
- The indexing-coverage scan tested page URLs with the redirecting /page/ prefix, so static pages were wrongly flagged as errors; it now checks the canonical /slug address.

---

## [2.60.5] - 2026-07-24  ·  _Patch_
**Content Wizard Tuned Like Clockwork: A Bulletproof AI Prompt, Multi-Part Imports, and a Working "Start Fresh"**

### Improved
- The copy-paste AI prompt now works like clockwork on ChatGPT, Claude and Gemini alike: hard JSON-validity rules (single-string escapes, plain quotes, first/last character contract) plus a chunking protocol for long batches -- the AI closes each part as valid JSON on its own and continues with only the remaining articles.
- The single-draft AI Content generator was upgraded from its v1 prompt to the wizard's quality standard: zero-fabrication rule, banned AI-tell phrases, honest handling of volatile figures, and the site language as the default -- with a larger response budget so long drafts no longer get cut off.

### Fixed
- The wizard's "Start fresh" button appeared to do nothing: it reloaded the page and the browser silently restored the old form values. It now performs a clean reset via a fresh navigation -- saved parameters are wiped and the wizard truly starts over.
- Importing the AI's answer in multiple parts overwrote the earlier batch: only the last part got scheduled. Imported items now accumulate across parts, the input box clears for the next part, and the calendar step covers every article.
- The AI Content page rendered the model's raw HTML straight into the admin preview. The preview now passes through a strict sanitizer (tag whitelist, event handlers and script URLs stripped).

---

## [2.60.4] - 2026-07-24  ·  _Patch_
**Single-Post Publishing Hardened: Clean Structured Data, and Scheduled Posts That Fire Every Publish Signal**

### Improved
- The editor's SERP preview and pixel meter now measure the full rendered title -- including the theme's " | Site Name" suffix -- matching what Google actually truncates.
- The permalink bar and SEO snippet preview now show the real canonical URL (/slug) instead of the redirecting /post/ prefix, and the SEO analyzer no longer marks empty FAQ rows as an applied FAQ schema.

### Fixed
- Hidden "enable" fields in the editor submitted even while invisible, so every save quietly wrote empty Product/Event/Review/Course/Recipe/LocalBusiness objects into the post's schema data -- and picking a type without filling its fields could emit an incomplete schema node on the live page (a Search Console error waiting to happen). Blocks are now saved only for the selected type when they carry real content, and the live output also skips all-empty legacy blocks.
- Selecting the Recipe or Local Business schema type showed no fields until the post was saved and reloaded; both panels now appear instantly, and the live JSON-LD preview covers them too.
- Scheduled publishing ran outside the content quality gate and stamped a fake 400-3000 view count on every calendar-published post. All scheduler entry points now converge on one gated engine: PublishPolicy decides, the recorded publish date is the planned time, and view counters stay untouched.
- Posts published by the calendar went out silently -- no social auto-share, newsletter, push or search-engine ping ever fired. The scheduler now runs the same post_published pipeline as a manual publish.
- A post marked as scheduled without a date could hang in the queue forever; it is now date-stamped on save and goes live on the next scheduler pass.

---

## [2.60.3] - 2026-07-24  ·  _Patch_
**Deep SEO Audit Pass: Correct Page Schemas, One Canonical URL per Post, and a News Sitemap That Respects Publish Time**

### Improved
- Static pages (About, Contact...) no longer declare themselves as blog articles in structured data: the misleading BlogPosting node is gone and the WebPage node gained a description. Posts keep their full Article graph untouched.
- More tracking parameters are now stripped with a 301 (gclid, msclkid, twclid, igshid, mc_eid and friends), and UTM parameters are caught anywhere in the query string -- fewer duplicate URLs reach the index.

### Fixed
- Uppercase or otherwise-cased URL variants of a post used to render as a 200 page pointing the canonical at the wrong variant -- a duplicate-content opening. Any request whose path differs from the stored slug now 301-redirects to the single canonical URL, in every theme.
- The Google News sitemap used the creation date instead of the publish date: scheduled posts could miss the 48-hour news window or report the wrong publication_date. It now keys on the actual publish time, and the keywords list is truly capped at five.

---

## [2.60.2] - 2026-07-24  ·  _Patch_
**Traffic & Distribution Untangled: One Flat Tab Bar Instead of Nested Menus, and Three Publisher Cards per Row**

### Improved
- The Traffic & Distribution screen dropped its inner module sidebar: modules are now a single horizontal tab bar, ending the confusing nested navigation.
- Publisher cards in News Publishers now lay out three per row (two on narrow screens), so the catalogue scans much faster.

---

## [2.60.1] - 2026-07-24  ·  _Patch_
**Traffic & Social, Sharpened: Full-Text Feeds Repaired, Fresh 2026 Backlink and Publisher Sources, and Far Less Text to Wade Through**

### Added
- New verified backlink sources in the Authority Builder: #JournoRequest tracking (X/Bluesky), the AllTop curated directory, product testimonial outreach, Product Hunt and Indie Hackers for tech sites, and the WalletHub expert panel for finance sites.
- New publisher channels in News Publishers: Refind (curated link digests) and Techmeme (the tech industry news river), each with honest, step-by-step guidance.

### Improved
- Much less text to wade through: publisher cards now show a two-line summary with full details folded away, backlink source cards fold their "why & how" paragraphs, and the Social Connections screen gained a status strip with a "connected channels only" filter.
- The News Publishers readiness checklist now performs real HTTP checks on your RSS feed and sitemaps (cached for 10 minutes) instead of always showing green.

### Fixed
- Critical: the main feed generator was silently failing on every request and falling back to a minimal RSS without full article content -- breaking the full-text requirement of platforms like NewsBreak and SmartNews. Full-text feeds are restored, and the "full content in feed" switch now defaults to on.
- Saving Traffic or Social settings on installs where the plugin tables were never created used to fail (silently or with a server error); both plugins now create their own tables on demand.
- The Hashnode documentation link in News Publishers pointed to a page that no longer exists.

---

## [2.60.0] - 2026-07-24  ·  _Minor_
**Cloud Backups Arrive: A Tabbed Backup Center, Truly Complete Backups, and an Import That Survives Every Broken CSV**

### Added
- Cloud backup: send backups to S3-compatible storage (AWS S3, Cloudflare R2, Backblaze B2, Wasabi, MinIO) or an FTP/FTPS server -- with a one-click connection test, encrypted credential storage, per-backup "send to cloud" buttons and an option to auto-upload the daily backup. Step-by-step setup guides for each provider are built into the page.
- The Backups screen is now a tabbed center: Backups, Cloud Backup and Schedule. Creating a backup shows a modern toast notification and the new backup appears right in the history list -- no more hunting at the bottom of the page.
- Import safety options: "skip existing content" (re-running the same CSV never creates duplicates) and an optional old-site address that rewrites internal links to your new domain.

### Improved
- Full backups are now truly full: themes and plugins are included alongside the database and media, and restore puts them back safely. Automatic maintenance keeps cleaning old auto-backups per your retention setting.
- The importer now handles real-world files: semicolon-separated Excel exports, Turkish Windows-1254 encoding, rows with missing or extra columns (repaired and reported instead of silently dropped), and huge CSVs are streamed without exhausting memory. Wrong files get a clear upfront error listing the missing columns.
- The import button locks while running with a progress note, so an impatient double-click can no longer import everything twice. The setup wizard's finish screen now offers a direct "Import Content" shortcut.

### Fixed
- Admin profile photos showed as broken images in the user list, user editing and the top bar when the avatar was stored with an absolute uploads path -- the admin now resolves avatars exactly like the site front end.
- Error messages on admin pages could silently vanish: the shared admin header overwrote the page's error variable while rendering flash notices. Import errors (wrong file, security token) are now actually visible.
- Custom S3 endpoints with a port number (e.g. MinIO) lost the port and the upload went to the wrong server.

---

## [2.59.3] - 2026-07-24  ·  _Patch_
**One Tidy General Tab: Media and Social Move In, and the API Tab No Longer Crashes on Fresh Installs**

### Improved
- Settings -> General now hosts seven sub-tabs: Site Info, Branding, Localization, Reading, Discussion, Media and Social Media. The sidebar got two entries shorter; old links redirect automatically and saving returns you to the same sub-tab.

### Fixed
- Settings -> API & Automation could crash halfway with a server error on installs where the AI tables were never created (the setup wizard did not install them). The tables now ship with the installer, are self-created on first visit, and the page renders safely even if creation fails.
- Daily background maintenance now also repairs the AI tables on existing installs, so the fix reaches every site without any manual step.

---

## [2.59.2] - 2026-07-24  ·  _Patch_
**Tidier Settings and Serious Spam Defense: General Now Has Sub-Tabs, and Bot Floods Can No Longer Bloat Your Database**

### Added
- Settings -> General is now organized into sub-tabs: Site Info, Branding, Localization, Reading and Discussion. Reading and Discussion moved out of the sidebar into General -- fewer clicks, less clutter; old links redirect automatically.
- Flood guard: comments, the contact form and newsletter signups now have hourly and daily per-IP caps plus a site-wide hourly ceiling. Requests over the cap are silently dropped without ever touching the database -- a bot army can no longer pump millions of rows into your site. Limits are adjustable under Comments -> Spam Protection.
- Newsletter hardening: a honeypot field catches bots, blacklisted addresses are filtered, and any single email address can receive at most 3 subscription emails per day -- so nobody can weaponize your signup form to mail-bomb a victim.

### Improved
- The spam filter got sharper: it now also scores bot-like browser signatures, missing user agents and shortened URLs (bit.ly and friends), on top of the existing link, keyword and timing checks.
- Definite spam is no longer stored: spam comments used to be written to the database and pile up -- now they are rejected outright, with only a compact trace kept in a self-pruning log (30-day retention, hard row cap). The contact form now runs through the same spam engine too.
- Automatic maintenance now also clears spam comments older than 30 days and stale rate-limit counter files.

### Fixed
- Database maintenance cleanup was silently doing nothing on MariaDB servers (the table checks always failed), so old logs and view records never got purged -- cleanup now actually runs.
- The logo and social-image generators read the site name from a field that now lives on another sub-tab; they fall back to your saved site name instead of a generic placeholder.

---

## [2.59.1] - 2026-07-24  ·  _Patch_
**Settings, Audited: Maintenance Mode, Static Homepage, Comment Rules, Media Sizes and Cache Controls Now Actually Work**

### Added
- Static homepage: Settings -> Reading can now show a published page as the homepage, with a page picker; switch back to latest posts anytime.
- A master "Comments" switch: turn commenting off site-wide and both the comment blocks and the submission endpoint respect it.
- Maintenance mode is real now: visitors get a proper 503 maintenance page (theme template when available) while signed-in admins keep browsing the site.

### Improved
- Comment rules are wired end to end: moderation on/off decides approved vs pending, "must log in to comment" is enforced on submit, and the default comment status applies to newly created posts.
- Media settings drive real processing: max image size, JPEG quality, thumbnail/medium/large dimensions and the WebP/AVIF conversion switches now control uploads (verified with real uploads).
- Cache controls are honest: the toggle and lifetime now set the Cache-Control header on visitor pages, and the lazy-load switch truly adds or removes lazy loading (LCP promotion preserved).
- The feed "full content" switch works across RSS, Atom and JSON feeds; the timezone setting is now applied to date handling.
- Dead settings that controlled nothing were removed: HTML minify and defer toggles, comments-per-page, time format, and the unused Google OAuth / n8n / ElevenLabs API fields.

### Fixed
- Comment submission could crash with a server error at the spam-check step because the spam filter was never loaded on that path -- submissions now always reach the spam check.
- Changes made on the Settings screen were missing from Settings History; every save from the form is now recorded with old and new values.
- Settings whose stored row lived under a different group could silently fall back to defaults (e.g. cache lifetime); readers are now group-agnostic.

---

## [2.59.0] - 2026-07-24  ·  _Minor_
**Every Theme Is Now Modular: Drag-and-Drop Sections, Menu Designs and Real Color Controls Across every theme**

### Added
- The modular layout engine now covers every theme. Every homepage is built from reorderable cards in Customize → Homepage: drag to reorder, toggle sections on or off, and tune each one (post counts, titles, category lists) from its gear panel.
- New universal sections in the engine: category spotlights, opinion row, edition strip, video row, CTA band, photo gallery strip, plus sidebar widgets for popular posts, trending, search, social links, an about box and a free info box.
- A Menu tab in the customizer for every converted theme: pick between menu designs (classic, centered, slim and theme-specific variants), toggle sticky behavior, search and the light/dark switch.
- Sidebar control where the theme has one: choose whether it shows on the homepage and post pages, pick left/right placement, and manage the widget stack with the same cards.

### Improved
- Color and typography controls now bind to each theme's real CSS variables with defaults that match the current look exactly - changing a color changes the site, and not changing anything changes nothing.
- Themes that declared menu locations but never rendered them now consume them: primary menus you build in Appearance → Menus finally drive the header in News, Finance, Lifestyle and Recipes, and footer menus render as footer columns.
- Turkish sites get a Turkish storefront on News and Entertainment: section titles, dates, comment forms and newsletter copy now follow the site language instead of being hard-coded English.
- Dead customizer fields that controlled nothing (fake tickers, chart colors, unused archive filters) were removed across themes - every remaining control does something.

### Fixed
- Finance: the Related Posts section always came back empty - it now queries real related content by category and tags.
- News: the comment form silently attached comments to the wrong article (the last related post on the page). Comments now always land on the article you are reading.
- Crypto: trending and article vote counters showed fabricated numbers; they now display the real vote totals from the voting API.
- Lifestyle: menu items built in the admin now resolve page and category URLs correctly instead of printing raw stored links.

---

## [2.58.0] - 2026-07-24  ·  _Minor_
**Branding, Done Right: Generated Logos Publish for Real, OG Images, SERP-Safe Favicons**

### Added
- Social share (OG) image module under Settings → General → Branding: upload your own 1200×630 image or generate one from four professional templates (dark gradient, light minimal, color band, monogram) in your brand color - with live preview and one-click apply.
- Generated favicons now also produce real PNG files (48px + 180px Apple touch icon). Google's SERP crawler does not read SVG/data-URI favicons; the PNG link is emitted first so your icon shows up in search results.

### Improved
- The automatic logo generator was rebuilt: rounded monogram marks, balanced typography, two-letter initials, duotone and pill styles, and two new palettes (slate, rose). Same six styles, distinctly more professional output.
- Settings → General was redesigned in the theme customizer's card language: grouped cards with clear descriptions, two-column field rows, pill source toggles and round color swatches.
- Organization/Person schema now falls back to your site logo when no schema logo is set - search engines get a logo either way.

### Fixed
- Generated logos and favicons never reached the live site - they lived only as admin-side SVG settings while themes read the URL fields. On save, generated assets are now written to real files under uploads/branding and the URL fields are updated; the logo, favicon, OG image and schema all pick them up.
- The Health and Minimalist themes hard-coded favicon links in their header, overriding whatever favicon you uploaded. Removed - the favicon you set in Settings now always wins.
- The footer description text (Settings → General → Site Info) now actually renders under the footer logo on the Health theme.
- Footer customizer on themes that manage their footer via the Theme Customizer (e.g. Health) no longer shows a dead-end notice - it takes you straight to the right Footer section.

---

## [2.57.5] - 2026-07-24  ·  _Patch_
**Health Theme: The Footer Menu Location Now Actually Renders in the Footer**

### Fixed
- On the Health theme, a menu assigned to the Footer location never appeared - the footer columns were fixed. When the footer menu has items, it now replaces the "For You" column, titled with your menu's name; when empty, the footer keeps its current layout exactly.

---

## [2.57.4] - 2026-07-24  ·  _Patch_
**Menu Manager Redesigned: The Customizer's Card Language, Applied to Menus**

### Improved
- The Menus screen now speaks the same visual language as the theme customizer: menu items are drag-handle cards showing the title and a muted path, with a rotating chevron opening each item's settings; the menu list uses count badges and calm hover states; the add-item panels became clean scrollable pickers. Everything reads clearly in dark mode.
- Admin copy on this screen was tightened to short, direct statements.

---

## [2.57.3] - 2026-07-24  ·  _Patch_
**Menu Manager Repaired: No More Phantom Items, Instant Frontend Sync, One Save That Saves Everything**

### Fixed
- The menu manager silently re-created sample items ("Home, Recipes, About, Contact" in English, with categories nested under Recipes) every time the page was opened while a menu was empty - deleted menus kept coming back and the skeleton did not match the active theme or site language. That auto-seeding is gone; an empty menu simply falls back to the theme's own navigation, and the explicit "Fill Default Items" button remains for those who want a starter set built from real categories.
- Menu changes now reach the site immediately: every menu save clears the navigation cache. Previously the frontend could keep serving the old menu for up to half an hour, so the admin and the site disagreed.
- Menu name, display location and items are now one form with one save - pressing the items' save button used to silently discard a just-changed display location, which snapped back to "Primary" after refresh.

---

## [2.57.2] - 2026-07-24  ·  _Patch_
**Theme Switching Hardened: Switch as Often as You Like, Every Switch Lands Clean**

### Fixed
- Switching between certain theme pairs could crash mid-switch: the activation step loaded the new theme's helper functions into the same request as the old theme's, and shared helper names collided fatally, leaving the site half-switched. Activation now loads only the new theme's configuration - the next page load brings its helpers in cleanly. Verified with a new behavior test that cycles through all 13 themes twice, checks homepage, post and archive rendering on each, and asserts zero residue after returning to the original theme.

---

## [2.57.1] - 2026-07-23  ·  _Patch_
**License Activation and Heartbeat Restored on the Server, Plus Menu Tab Polish**

### Improved
- The Menu tab is tidier: the sizing sliders sit on one row and the four element switches (sticky, search, light/dark, social icons) align on a single row beneath them - powered by a new per-tab column layout theme authors can reuse.

### Fixed
- The license server's activation and heartbeat endpoints were failing with a server error due to a wrong database-call signature - activations could not complete and installs never got their periodic license confirmation, which surfaced as a persistent "license could not be verified" notice. Both endpoints now respond correctly; installs re-validate automatically on their next check-in.
- On the Personal theme, the menu's logo size slider had no effect when a wide brand logo was uploaded - the slider only drove the compact brand mark. It now sizes the wide logo too.
- Slider tracks in the customizer were invisible in dark mode - only the thumb showed. Sliders now use themed tracks and thumbs that read clearly in both light and dark.

---

## [2.57.0] - 2026-07-23  ·  _Minor_
**The Menu Tab Grows Up: Five Designs Including Floating Box and Two-Tier, Plus Logo Size and Padding Controls**

### Added
- Two new menu designs join the visual picker (Personal and Health): Floating Box - the menu sits in a rounded, softly-shadowed bar detached from the page edge - and Two-Tier, a classic editorial layout with the logo and tools on top and a full-width menu strip beneath.
- Fine-grained header sizing: a logo height slider and a vertical padding slider let you make the top menu as compact or as commanding as you want. The Slim design scales both proportionally.

---

## [2.56.0] - 2026-07-23  ·  _Minor_
**A Menu Tab for the Customizer: Visual Design Picker, Sticky Behavior and Element Switches**

### Added
- A new Menu tab sits between Post Page and Sidebar in the customizer (Personal and Health themes). Its centerpiece is a visual design picker - mini header mockups you click to switch the top menu between three layouts: Classic, Centered (logo on top, menu below) and Slim (a lower, quieter bar).
- Menu behavior and elements are now switches: keep the menu sticky or let it scroll away, and show or hide the search, the light/dark switch and social media icons (accounts come from Settings → Social). The Personal theme learned to show header social icons for the first time - off by default.
- The visual picker is a new reusable field type for theme authors (choice_cards): any theme option can now be presented as clickable design cards instead of a plain dropdown.

---

## [2.55.0] - 2026-07-23  ·  _Minor_
**Health Customizer, Brought Up to Par: Page-First Tabs, a Real Appearance Tab and Post-Page Structure Controls**

### Added
- The Health theme now has the same customizer structure as Personal: the tab bar reads Homepage, Post Page, Sidebar, Appearance, Advanced. Colors and typography live in Appearance, the newsletter widget copy sits inside the Sidebar tab, and footer texts moved under Advanced.
- Post-page structure controls for Health: header style (classic or compact), breadcrumb, excerpt lead, reading progress bar and a featured-image switch - new elements ship switched off, so nothing changes until you opt in.
- Appearance controls that actually work: Health's color pickers now drive the theme's real palette (primary, accent, text, muted, backgrounds, border) with separate light/dark values, and heading/body fonts, content text size and line height apply across the whole theme. Defaults match the current design exactly.

### Fixed
- The old Branding color fields on Health pointed at CSS variables the theme never used - they looked adjustable but changed nothing. They were replaced by the wired Appearance controls above.

---

## [2.54.3] - 2026-07-23  ·  _Patch_
**Customizer: The Variant Dropdown Panel Is No Longer Clipped by Its Card**

### Fixed
- The admin's styled dropdown component draws its option panel inside the layout card, and the card's overflow clipping was cutting the panel off - sometimes leaving just a sliver visible. A card now releases its clipping while its dropdown is open (the same proven rule the post editor's publish box uses), so the full option list always appears.

---

## [2.54.2] - 2026-07-23  ·  _Patch_
**Customizer: The Variant Dropdown Now Opens Cleanly on Layout Cards**

### Fixed
- The variant dropdown on layout cards could open glitched or misplaced. Cause: the whole card was permanently marked as draggable, which interferes with native dropdowns in Chrome. Cards now become draggable only while you are actually holding the drag handle - dropdowns open exactly like everywhere else in the admin, and the menus got the same arrow icon as the rest of the panel.

---

## [2.54.1] - 2026-07-23  ·  _Patch_
**Customizer: Live Sidebar Preview and a Dropdown Fix**

### Added
- The Sidebar tab now has its own live preview: the widget stack on the right mirrors your changes instantly - switch a widget on or off or drag it to a new spot and the preview follows.

### Fixed
- Opening a layout card's variant dropdown could nudge the card's content upward and clip its title. Cards no longer scroll internally, so the dropdown opens cleanly every time.

---

## [2.54.0] - 2026-07-23  ·  _Minor_
**The Health Theme Goes Modular: Drag-and-Drop Homepage, Widget Sidebar and Post-Page Blocks**

### Added
- The Health theme now runs on the modular layout engine - the second theme after Personal. Its homepage sections (hero, trending topics, most popular, recommended, latest articles) become drag-and-drop cards in the customizer: reorder them, switch them off, and tune hero autoplay and cycle speed, posts-per-tab and posts-per-page from each card's gear.
- A real sidebar for Health post pages: the About Me card and table of contents are now widgets you can reorder or disable, joined by five optional ones - latest articles, categories, tags, a newsletter mini-form and a free-form custom content box. Widget-level sticky control and a right/left position switch included.
- Post-page blocks are modular too: the author box, related posts (with a post-count setting) and the comments section can be reordered or turned off from the Post Page tab.

### Improved
- The layout engine learned per-theme capability declarations: a theme now lists exactly which variants and settings each section really supports, along with its own defaults - so the customizer only ever shows controls that actually do something in the active theme.
- The Health customizer was cleaned of controls that had no effect: leftover fields from an earlier design (hero texts, category row options, archive grid and disclaimer toggles among others) are gone, replaced by the working layout cards. Existing sites keep their exact current look until they change something.

---

## [2.53.2] - 2026-07-23  ·  _Patch_
**Customizer Polish: A Unified Appearance Tab with Rich Typography, One Toggle Language and Pixel-Aligned Cards**

### Added
- A new Appearance tab gathers Colors and Typography in one place - and both grew up. Typography now controls body text size, heading size, line height, paragraph spacing and content column width; Colors gained muted text, border and content-link colors. Defaults match the current look exactly, so nothing changes until you change it.
- The homepage hero and categories cards absorbed their text options (kicker tag, button label, section title) into their gear settings - the loose, confusing text-field pile at the bottom of the Homepage tab is gone.

### Improved
- The tab bar is now truly page-first: Homepage, Post Page, Sidebar, Appearance, Advanced. Layout cards align pixel-perfect - variant menus have a fixed width (no more shifting when you pick an option), and every card reserves the same columns so all toggles line up vertically.
- One toggle language everywhere: the customizer now uses the same switch component as the rest of the admin. The layout preview also reflects your variant choice by name, and the Reset Layout button moved up into the tab header where it belongs.

---

## [2.53.1] - 2026-07-23  ·  _Patch_
**Detail Controls, WordPress-Grade: Block Design Variants, Sticky Widgets and Post-Header Structure**

### Added
- Design variants for post-page blocks: the author box can render classic (horizontal) or as a centered card, comments come in classic or minimal (compact, avatar-free) style, and related posts switch between a card grid and a row list - each picked right on its layout card, with a round/square avatar shape option for author cards.
- Per-widget sticky control in the sidebar: every widget's gear now has a "Sticky" switch - decide whether the table of contents, share box or any other widget stays on screen while scrolling or flows with the page.
- Post-header structure controls: header style (classic centered or compact left-aligned), plus switches for the breadcrumb, the excerpt lead, the "continue reading" indicator and the reading progress bar.

### Improved
- The Advanced tab got tidier: a short description explains what lives there, its own fields are grouped under a "Custom Code" heading, and the Branding and Author sub-sections sit clearly separated below.

---

## [2.53.0] - 2026-07-23  ·  _Minor_
**The Customizer Thinks in Pages Now: Modular Sidebar with Widget Cards, a Modular Post Page, and a Cleaner Tab Structure**

### Added
- A brand-new Sidebar tab: the sidebar is now a widget stack you compose with cards - author card, table of contents, share, plus new widgets: recent posts, categories, tag cloud, a mini newsletter form and a Custom Content box for your own HTML. Drag to reorder, toggle, tune counts.
- Sidebar visibility matrix: decide where the sidebar appears - post pages, archive/category pages, search results and author pages each have their own switch, and you can dock the sidebar left or right. Pages without it get the full width automatically.
- The post page went modular too: the author box and comments are reorderable below-content blocks, related posts is a tunable end-of-page block, and a new toggle controls the featured image.

### Improved
- The customizer tabs were reorganized around pages: Colors and Typography first, then Homepage, Post Page and Sidebar - each page tab contains its own layout cards and options in one place. Branding and Author collapsed into Advanced as sub-sections, so the tab bar stays short and every control lives exactly where you would look for it.

---

## [2.52.1] - 2026-07-23  ·  _Patch_
**Layout Cards Grow Up: Per-Section Settings and a Live Page Preview**

### Added
- Every layout card now opens its own settings via a gear icon. The hero slider is fully tunable: slide count, autoplay on/off, seconds per slide, optional prev/next arrow buttons and dot indicators. Popular and Latest sections control their post counts from the card. Settings that only apply to one variant appear only when that variant is selected.
- A live page skeleton preview beside the cards: the final page is mirrored box by box in the order you arrange, updating instantly as you drag, toggle or retune sections - plus a one-click link to open the real site in a new tab. A page selector is in place for the post-page layout coming in the next phase.

### Improved
- The layout cards were rebuilt on a solid grid: no more overlapping variant menus or squeezed labels; existing slider preferences (like slide count) migrate into the new settings automatically, so nothing changes until you change it.

---

## [2.52.0] - 2026-07-23  ·  _Minor_
**Your Homepage, Your Order: Modular Layout Engine Arrives - Drag, Toggle and Restyle Sections**

### Added
- A new section-based layout engine turns theme pages into reorderable building blocks. In Customize → Layout, every homepage section (hero, intro grid, categories, popular, latest posts, newsletter band) is a card you can drag to reorder, switch off, or restyle with a variant - the page then renders top to bottom in exactly that order. No theme files are touched, and one click restores the theme default.
- Section variants: the hero can now run as a multi-post slider or a calm single-post opener, chosen from the layout card. The variant system is built into the engine, so future sections and themes gain variants without new UI work.
- The Personal theme is the first to go fully modular: its homepage is now composed of six independent sections. Existing sites look identical until you change something - saved settings and the classic order carry over untouched. Remaining themes migrate to the engine in upcoming releases.

### Improved
- The theme customizer got tidier: the newsletter tab moved out - newsletter design (email templates, signup placements, popup) is managed on its own Newsletter → Appearance page, and the customizer now links there. Legacy per-section show/hide toggles are absorbed into the Layout tab so each control exists in exactly one place.

---

## [2.51.3] - 2026-07-23  ·  _Patch_
**One Brand Voice: jekcms Now Introduces Itself the Same Way Everywhere**

### Added
- EULA 2.1: the agreement now records the jekcms trademark application before the Turkish Patent and Trademark Office (Application No. 2026/095211, Nice Classes 09 and 42), turning the trademark clause from a general statement into a verifiable fact.

### Improved
- jekcms now speaks with one voice: the positioning is "Next-Generation Blog CMS", the homepage slogan is "Start Your Blog. Publish Your Posts." and a single product definition explains what it manages (posts, pages, images and comments in one panel). The same wording now appears on the marketing site, the admin login screen, the license screen and site metadata - replacing four different, jargon-heavy taglines that each described the product differently.
- Technical qualifiers like "self-hosted" and hosting requirements moved out of the first impression and into the feature and comparison sections where technically minded buyers actually look for them.

---

## [2.51.2] - 2026-07-23  ·  _Patch_
**License Protection Hardened: Installations Now Report Their Integrity, and Every Copy Stays Traceable**

### Added
- License heartbeats now include a signed-manifest integrity summary: an installation whose protected core files have been modified is flagged on the license server, so tampered or cracked copies surface automatically instead of going unnoticed.
- Every release now carries a SHA-256 manifest of its source tree as timestamped evidence of authorship - the record that backs your licence if a copy of jekcms ever turns up where it should not be.

### Improved
- Official core updates now regenerate the file-integrity manifest automatically, so a legitimate update is never mistaken for tampering.
- The footer credit is now generated through the integrity layer and tied to the installation's fingerprint, strengthening the traceability chain of every deployed copy.
- The pricing page now explains, in plain language, how the license you pay for is protected: traceable copies, non-functional pirated installs, and the legal guarantees of EULA 2.0.

---

## [2.51.1] - 2026-07-23  ·  _Patch_
**EULA 2.0: A Hardened License Agreement with Stronger Electronic-Acceptance Evidence**

### Improved
- The End User License Agreement was upgraded to version 2.0 with maximum commercial protection: explicit bans on publishing the source code to public repositories, sharing or publishing license keys, and using the code to train AI models or build datasets - each now covered by the liquidated-damages clause. New sections cover electronic acceptance as a binding signature (with an evidence agreement), agency/third-party installations, trial/developer license limits, personal-data processing grounds (KVKK), the no-withdrawal rule for instantly delivered digital goods, and standard severability/no-waiver/entire-agreement terms. Domain limits now correctly reflect the purchased plan.
- Acceptance records got stronger evidentiary value: both the checkout consent and the first-login admin consent now record the agreement's own version (EULA 2.0) and a SHA-256 hash of the exact text accepted, alongside the existing timestamp, IP, browser and identity records.
- The agreement is now readable at a public /eula page rendered from the very same file that ships with the product, showing the version and text hash; the checkout consent link points there instead of the general Terms of Service.

---

## [2.51.0] - 2026-07-23  ·  _Minor_
**Newsletter Grows Up: 6 Email Templates, Selectable Signup Placements and a Scheduled Popup; Contact Form Admin Rebuilt**

### Added
- Six selectable email designs for campaigns and newsletters - Signature, Clean, Bold, Editorial, Dark and Minimal - chosen from a visual picker with live previews (Newsletter → Appearance), applied to the campaign template with one click. All designs are email-client-safe (table layout, inline CSS).
- Signup form placements you control: choose where the newsletter form appears - end of every post, top of the sidebar, a band above the footer, and/or a popup. No theme files are touched; the plugin injects the form on every theme through one universal point.
- A polite newsletter popup: shown after a delay you set (in seconds), at most once per day per visitor, never again after subscribing, with four selectable styles - centered card, corner card, bottom bar or mini card.

### Fixed
- The Contact Form admin link no longer 404s: its pages moved to the standard plugin-admin location and the inbox was rebuilt as a tabbed page (Inbox + Settings in one place) with unread badge, filters, search, mark-all-read and the message settings alongside.

---

## [2.50.4] - 2026-07-23  ·  _Patch_
**Theme/Plugin Updates No Longer Resurface After a Core Update; Admin Visits Now Drive the Scheduler Too**

### Improved
- The visitor-triggered scheduler (scheduled publishing + automatic updates, no cron required) now also fires on admin panel visits - on a low-traffic site, simply logging into the admin is enough to keep automation running. A real cron job remains optional.

### Fixed
- Fixed an update loop where an already-applied theme update kept coming back: the core package carries a version ledger, and a stale entry in it could mark an up-to-date theme as outdated again after every core update. The updater now rebuilds the theme/plugin ledger from what is actually on disk after each core update, and the release pipeline generates the packaged ledger from the real component versions - so the loop cannot recur from either side.
- Automatic updates now apply the core first and then theme/plugin updates (with a fresh check in between), so a core update can no longer overwrite the version records of components updated in the same run.

---

## [2.50.3] - 2026-07-23  ·  _Patch_
**Automatic Updates Now Work from Real Cron Jobs**

### Fixed
- Update downloads triggered from a real (CLI) cron job were rejected by the license check: without a web request there is no host header, so the download request reported "localhost" instead of the licensed domain and the server refused it - automatic updates could never actually install from cron. The updater now always uses the domain stored with the license activation (matching how the update check already behaved), so scheduled automatic updates install correctly. Verified end-to-end: a live install auto-updated its core from cron with the license intact.

---

## [2.50.2] - 2026-07-23  ·  _Patch_
**Your License Now Survives Core Updates; Plugin Cards, System Menu and AdSense Intro Polished**

### Improved
- Plugin cards are aligned and consistent: the action button row now sits at the same height on every card, descriptions are standardized to a fixed length range (with a display clamp as a safety net), and previously unlocalized plugins (Stories, Cloudflare, AdSense Readiness, ZeroTrack) got proper Turkish/English names and descriptions.
- The System section of the sidebar is reordered by frequency of use: Settings, Updates, License, Import, Backups, Users.
- The AdSense Readiness first-run screen was redesigned to match the admin design language: a calm card with the scan scope listed as chips and a single standard primary action, replacing the dashed box with duplicate oversized dark buttons.
- The automatic-updates note on the Updates page now stays on a single line on desktop.

### Fixed
- Critical: applying a core update no longer wipes the license activation. The core package ships its own version file and overwriting it dropped the stored license - the panel fell back to "activate your license" and theme/plugin update buttons disappeared. The updater now preserves the license (and a custom update-server address) across core updates. A related latent bug was fixed too: database migrations no longer overwrite the new package version metadata while recording their progress.
- The header update banner now says what is actually pending: the core version when a core update is ready, otherwise the number of theme/plugin updates - instead of a bare "Update available!" that lingered confusingly after a core update.

---

## [2.50.1] - 2026-07-23  ·  _Patch_
**Plugin Cards Now Show a Distinct Icon per Plugin**

### Improved
- Every plugin card on the Plugins page now has its own recognizable icon (newsletter envelope, SEO magnifier, social share graph, analytics bars, cloud, quiz, recipe and more) instead of the same generic circle repeated on every card. Plugins without a dedicated icon fall back to a package icon.

---

## [2.50.0] - 2026-07-23  ·  _Minor_
**Automatic Updates Arrive; the Updates Page Gets Even Simpler**

### Added
- Automatic updates: on the Updates overview you can now choose "Off", "Plugins + Themes" or "Everything (core included)". With it enabled, the scheduler checks once a day and applies pending updates through the same signed channel - backup first, automatic rollback on failure, and every run is recorded in the History tab.

### Changed
- The Updates page is simpler by design: the in-panel ZIP install form was removed. Updates are applied with one click from the overview (or automatically); releases arrive through the signed update channel, so there are no ZIPs to juggle. Update history and release notes keep their own tabs.

### Fixed
- Fixed a server-side configuration blind spot dating back to the security hardening that moved secrets out of the web root: the update/license API could no longer load its database credentials, so the component update catalog silently served empty results. The API now searches the relocated secrets directory as well - theme and plugin updates published to the channel are actually visible to installations again, verified end-to-end against the signed manifest.

---

## [2.49.1] - 2026-07-23  ·  _Patch_
**Updates Page Reorganized into Tabs; Package Install Stays Visible (Locked) on Managed Sites**

### Improved
- The System Updates page now uses the same tabbed layout as Settings: Overview (status strip + available updates + installed components), Install Package, History (updates + backups) and Release Notes each have their own tab, instead of one long scrolling page. The Overview tab shows a pending-update count badge.
- Package type selection on the install tab is now a visual card picker (Plugin / Theme / Core) with the SHA-256 field appearing only for core packages.
- On centrally-managed installations the Install Package tab is no longer hidden: it explains why ZIP installs are disabled there and how they can be enabled when genuinely needed (JEK_ALLOW_SELF_UPDATE); with the flag set, the full install form is available with an overwrite warning.

---

## [2.49.0] - 2026-07-23  ·  _Minor_
**System Updates Page Rebuilt: Plugin/Theme/Core Package Installs, Update History and In-Panel Release Notes**

### Added
- The System Updates page can now install packages by ZIP upload - plugins and themes as well as the core. Plugin and theme packages are structure-validated before install (single safe root folder, a real plugin.php version header or theme.json), a backup is taken automatically and a failed install rolls back. Core packages keep the stricter rule: the official release SHA-256 digest is required.
- A local update history now records every applied update - component, old and new version, whether it came from the update channel or a manual upload, and whether it completed, failed or was rolled back. The history survives cache clears and deployments.
- Release notes are now readable inside the panel: the page shows the full recent core changelog (bilingual, categorized) plus published theme and plugin releases, fetched from jekcms.com and cached for 12 hours. Centrally-managed sites see them too, so operators and site owners follow the same history.
- The installed themes and plugins lists moved into their own collapsible "Installed Components" card with counts, so a site with many themes no longer stretches the version summary into a full-page column.

### Fixed
- Backup folders no longer appear as installed components: a leftover directory like "Trends.bak-20260430-210630" was listed as a theme on the updates page and even reported to the update server. Backup-named folders (.bak/.old/.backup) are now excluded everywhere.
- Live sites no longer display a stale core version: the per-site version file was left behind by deployments (a site could show 2.16.20 while actually running the current release), and it is now synchronized on every release.
- The update report sent after a core update now carries the real previous version instead of always reporting "unknown".

---

## [2.48.0] - 2026-07-23  ·  _Minor_
**Update Notifications Across the Admin: Sidebar Badges, Plugin/Theme Cards and a Dashboard Core Alert**

### Added
- WordPress-style update notifications throughout the admin panel. When an update is published for an active plugin, the "Plugins" sidebar item shows a numbered badge; installed-theme updates show the same badge on "Themes", and the "Updates" item now shows the total pending count instead of a generic mark.
- Plugin and theme cards now show an "Update available vX.Y.Z" notice (with the current → new version in the tooltip) linking straight to the Updates page. The notice appears on every installed plugin, active or not - the sidebar badge only counts active ones.
- A core update now shows a clear notification band on the dashboard with the installed and available version, including a "critical update" emphasis for security releases. Centrally-managed installations receive updates from the operator, so they intentionally show none of these prompts.
- All notifications are fed by a single per-request status helper sitting on top of the existing 12-hour update-check cache, so no extra requests are made to the update server.

### Fixed
- Repaired a disconnect in the update release channel: versions uploaded through the release management panel were stored in a legacy catalog that the client update API never read, so published releases were invisible to installations. The panel now writes to the same catalog the update API, the signed manifest and the download endpoint all read, and lists the SHA-256 of every uploaded package.
- Contact Form 1.0.1: server-side responses (validation errors, rate-limit and security messages) now follow the site language - English sites no longer show Turkish error messages to visitors. Field length limits are now counted in characters rather than bytes, so messages with accented or non-Latin characters near the limit are no longer rejected even though the form allowed them.

---

## [2.47.10] - 2026-07-22  ·  _Patch_
**Content Quality Gate Now Blocks Leaked Rewrite Notes and Stray Image Markers**

### Added
- The Content Quality Gate now blocks publishing when a post contains a leaked editorial process-note - the kind an automated rewrite step can leave behind, e.g. a fake "Kaynak" (Source) section whose text is "metindeki … temizlendi/çıkarıldı" (commentary about what was edited) rather than a real citation. The check is precise: it triggers only on the "Kaynak"+"metindeki" leak signature, so legitimate uses of the word "metindeki" (e.g. in a regex or text-processing article) are never blocked.
- The gate also blocks any post still containing an unresolved [IMAGE:] placeholder marker, which would otherwise leak into the published page as raw text instead of an image.

---

## [2.47.9] - 2026-07-22  ·  _Patch_
**Cloudflare Safety: "Apply Recommended" Is Now Origin-Aware and Can Never Take Your Site Down**

### Fixed
- Fixed a serious bug where "Apply recommended settings" could take a live site offline. It set the Cloudflare SSL mode to Full (Strict) unconditionally; if the origin server's certificate was expired the site returned 526, and if the origin had no HTTPS certificate at all the site returned 525 (SSL handshake failed). Both make the whole site unreachable.
- The recommended SSL mode is now Full (not Full/Strict). Full encrypts browser-to-Cloudflare with a valid certificate and Cloudflare-to-origin as well, but does not reject an expired or self-signed origin certificate, so it can never cause the 526 that Strict does. If your origin certificate is valid you can still upgrade to Full (Strict) manually in the Cloudflare dashboard.
- Added an origin-HTTPS safety gate: before touching the SSL mode the plugin checks whether your origin server can complete a TLS handshake at all. If it cannot (no certificate installed), the SSL setting is skipped entirely and the plugin explains that you need to install a certificate (e.g. free Let's Encrypt) in your hosting panel first. All the other recommended settings still apply. The connected panel also shows this warning up front.

---

## [2.47.8] - 2026-07-22  ·  _Patch_
**Accessibility: Primary Navigation No Longer Trips the "aria-hidden Contains Focusable Elements" Audit**

### Fixed
- Fixed an accessibility violation flagged by page audits (and the newer AI-agent accessibility scan): the shared mobile-navigation script set aria-hidden="true" on the primary unconditionally, but that same element is the visible horizontal menu on desktop. An element with aria-hidden="true" must not contain focusable links, so on desktop the audit reported a malformed accessibility tree.
- aria-hidden (and inert) are now applied only while the mobile panel is genuinely hidden on small screens, and removed on desktop where the navigation is visible and focusable. Also removed a redundant static aria-hidden="true" from the lifestyle theme mobile-nav so it can never leak into the desktop tree. Applies across every installation via the shared, cache-busted navigation script.

---

## [2.47.7] - 2026-07-22  ·  _Patch_
**Cloudflare Panel: Consistent Status Icons and a Truthful Exception-Rule State**

### Fixed
- The two checklists in the connected panel now use the exact same status icons. Previously the recommended-settings list used a plain checkmark while the exception-rules list used a different check-in-a-circle icon, which looked inconsistent.
- The exception-rules list now reflects its real, live state instead of always showing green. The panel reads the current custom rules from Cloudflare and marks each jekcms exception as applied (green check) or not-yet (empty), with an "ALL APPLIED" badge and a re-apply / apply-count button that mirror the recommended-settings card.

---

## [2.47.6] - 2026-07-22  ·  _Patch_
**Cloudflare Exception Rules Now Actually Apply: Right Permission, Modern API, Your Own Rules Preserved**

### Improved
- Removed the colored left-rail line from the sidebar warning cards (a design-system rule) and reworked them into clean, softly tinted alert cards -- amber for attention, blue for info -- that fit the rest of the admin.

### Fixed
- Fixed "Apply exception rules" failing with an Authentication error even when the token had "Firewall Services -> Edit". Diagnosed against the live Cloudflare API: the legacy Firewall Rules API is now frozen (maintenance mode, no new rules), and modern WAF custom rules (Rulesets API) require the separate "Zone WAF" permission -- which "Firewall Services" does not grant. The setup wizard now asks for "Zone -> Zone WAF -> Edit" (with a note explaining why), and every permission error message names the exact permission needed.
- The jekcms exception rules now use a proper skip action that bypasses the relevant Cloudflare security products (WAF managed, browser integrity check, security level, rate limiting, UA/zone lockdown) for the automation and crawler paths, instead of an ineffective placeholder.
- Applying the exceptions no longer wipes your own custom WAF rules. The plugin now reads the existing rules first, refreshes only the jekcms ones, and preserves everything else -- so re-applying is safe and idempotent.

---

## [2.47.5] - 2026-07-22  ·  _Patch_
**Cloudflare Wizard: "Connect" Now Really Connects, Clearer Token Steps, Calmer Sidebar**

### Improved
- The token step now walks through Cloudflare's real screens in order: My Profile -> API Tokens -> Create Token, then explicitly "under Custom token click Get started" (so users do not pick a template that grants the wrong permissions), then naming the token (Token name, e.g. jekcms) before the permission table. This closes the most common wrong-permission trap.
- Reworked the setup wizard into the same calm two-column layout as the connected panel: the step-by-step guide on the left, the critical warnings in a refined right-hand sidebar. Removed the remaining red boxes in the wizard (red read as an error); warnings are now amber "attention" / blue "info" with a clean left-rail accent instead of the previous generic colored icon tiles.

### Fixed
- Fixed a bug where the setup wizard's "Connect" button never actually connected. The test-mode toggle was accidentally nested as a <form> inside the connect <form>; browsers flatten nested forms, so pressing Connect submitted the toggle action instead -- the token was never saved or verified and the panel stayed stuck in test (mock) mode no matter what. The two forms are now separate, and connecting with a real token always runs a real verification (and clears any leftover test mode).

---

## [2.47.4] - 2026-07-22  ·  _Patch_
**Cloudflare Panel: Real Action Feedback, Permission Diagnostics and a Calmer Layout**

### Improved
- Reworked the connected Cloudflare panel into a two-column layout: the actionable cards (status, recommended settings, automation exceptions, your own rules) sit in the main column, and the "Critical warnings" moved into a calm right-hand sidebar. The warnings are no longer shown as loud red error boxes -- red read like something was broken; they are now amber "attention" and blue "info" notes.
- Unified the panel header (title + description on one clean band with a direct "Open Cloudflare dashboard" button once connected), and the marketing value strip now only shows before you connect, so the connected panel leads with live status instead of a sales pitch.

### Fixed
- Fixed missing feedback on the Cloudflare panel: Purge cache, I'm Under Attack, Apply recommended and Apply exceptions all reloaded the page silently with no confirmation. The panel was writing its flash message under one key while the admin renderer read another, so nothing ever showed. Every action now shows a clear success / warning / error banner.
- Fixed the SSL and Security tiles showing a bare "?" with no explanation when the connected API token lacked the Zone Settings permission. The panel now detects the read failure, shows a plain-language notice telling you to recreate the token with "Zone Settings -> Edit" (and surfaces Cloudflare's own error), instead of a silent question mark.

---

## [2.47.3] - 2026-07-22  ·  _Patch_
**Cloudflare Setup Wizard: Cleaner Layout and a Token Table That Mirrors Cloudflare**

### Improved
- The token step now shows the required permissions as a table that matches Cloudflare's real "Create Token" screen one-to-one (Group / Item / Access), plus a matching Zone Resources row (Include / Specific zone / your domain). You can copy each dropdown value straight across instead of decoding a run-on sentence.

### Fixed
- Fixed a layout bug in the Cloudflare setup wizard where the click-path chips (Domains, Add domain, Overview, etc.) were placed inline inside wrapping paragraph text; their padding was taller than the line, so wrapped lines overlapped and the guide looked jumbled. Each navigation path now sits on its own dedicated breadcrumb row with chevrons, so the text stays clean at every width.

---

## [2.47.2] - 2026-07-22  ·  _Patch_
**Cloudflare Wizard Matched to the Real Onboarding Flow: DNSSEC, AI Policies, and the MX/TXT Nuance**

### Improved
- The Cloudflare setup wizard now mirrors Cloudflare's current add-site flow step by step: Domains → Add domain → "Connect a domain", the new "AI training & search policies" screen (with a jekcms recommendation - Search: Allow and Agent: Allow so you stay visible to search and AI answer engines, matching your llms.txt), picking the Free plan, and reviewing the auto-scanned DNS records before activation.
- Two easy-to-miss but breaking details are now called out explicitly. Turn DNSSEC OFF at your registrar before switching nameservers - leaving it on while you move NS to Cloudflare makes the site completely unreachable. And keep email records (MX, SPF/DKIM TXT) grey "DNS only" while web records (A/AAAA/CNAME) go orange (proxied) - proxying mail records breaks delivery.
- The token step now points at the shorter path too (Overview → API → "Get your API token", or My Profile → API Tokens), and the step indicator reflects the real four phases: Connect, Plan + DNS, NS, Token.

---

## [2.47.1] - 2026-07-22  ·  _Patch_
**Cloudflare Wizard Leveled Up: Polished Steps, Current Dashboard Paths, and a Bot Fight Mode Warning**

### Improved
- The Cloudflare setup wizard was rebuilt to feel like a real onboarding flow: a visual step indicator, a value strip (protection / speed / jekcms-aware), and richer step content with breadcrumb-style dashboard paths that match Cloudflare's current interface - creating a custom token now lists the exact permissions to grant (Zone Read, Zone Settings Edit, Cache Purge, Firewall Services Edit) scoped to the one site, and each step points at the right menu (Overview, DNS, My Profile → API Tokens).
- A critical-warnings block now surfaces two things the API can't safely automate: keep Free-plan Bot Fight Mode OFF - it is aggressive and does NOT honor the jekcms skip rules, so turning it on breaks scheduled publishing, n8n and search/AdSense crawling - and make sure your DNS records are proxied (orange cloud) or the whole CDN/WAF layer is bypassed. The advanced panel also links straight to Cloudflare's Bot settings and WAF custom-rules pages.

---

## [2.47.0] - 2026-07-22  ·  _Minor_
**New Plugin: Cloudflare - a CDN + WAF Edge Layer With a jekcms-Aware Setup Wizard**

### Added
- A Cloudflare plugin puts an optional CDN + WAF layer in front of your site - extra protection and speed on top of jekcms's built-in security (2FA, encrypted keys, signed updates), not instead of it. A four-step wizard walks you through it: create a free Cloudflare account and add your domain, change your nameservers (with the exact NS to set at your registrar), create a scoped API token (the wizard lists the precise permissions - Zone Settings, Cache Purge, Firewall - limited to this one site), then paste the token to connect. The token is stored encrypted with the same AES-256-GCM vault used for AI keys, and is never shown again.
- One click applies the settings that actually fit jekcms - and each one explains why: SSL Full (Strict) because "Flexible" would loop against the server's own http→https redirect; Always Use HTTPS; a TLS 1.2 floor; HTTP/3 and Brotli for speed; a sensible security level and browser integrity check.
- A second one-click step writes the exception rules that keep jekcms working behind Cloudflare - the part a generic plugin gets wrong. Cloudflare's bot/challenge layer is told to skip /api/v1 (n8n and integrations), the scheduled-publishing loopback and the analytics beacon, and robots/sitemap/ads.txt - without these, scheduled posts, automation and search/AdSense crawling silently break. The real visitor IP is already restored safely from CF-Connecting-IP for rate limiting and logs.
- The status panel shows zone/SSL/security state live, offers one-click cache purge and an "I'm Under Attack" switch, and deep-links to Cloudflare's own WAF editor for your custom rules - deliberately kept there, since a mis-written rule can lock you out. Publishing, updating or deleting a post now purges the affected URLs from the edge automatically. A test (mock) mode lets you preview the whole flow before connecting a real token.

---

## [2.46.5] - 2026-07-22  ·  _Patch_
**Dark Theme Pass: the Root Cause of White Boxes Fixed, With a Permanent Guard**

### Improved
- The SERP Identity report's code window now uses a fixed GitHub-dark palette - identical and fully readable in both the light and the dark admin theme, instead of inheriting ambient colors that could lose contrast.

### Fixed
- Several admin screens kept glaring white patches in dark mode - the contact messages card, the sticky "Save settings" bar, the social-profiles box on the user form, the backup info strip. The root cause was one pattern, not many bugs: pages referenced CSS variables under local names (--card-bg, --admin-surface, --bg-subtle…) that the admin stylesheet never defines, so their light fallback color won in every theme. Those names are now bridged to the real theme tokens in one place, the remaining hardcoded light strips were converted to tokens, and a static guard runs with the release gate: any future undefined variable with a light fallback fails the build before it can ship a white box.
- Browser autofill was punching light-lavender fields into dark forms (social connections, backup inputs). Autofilled inputs now keep the admin theme's own background and text color.

---

## [2.46.4] - 2026-07-22  ·  _Patch_
**SEO Tools Accuracy Pass: ads.txt False Negative, Honest Heading Warnings, Stale-Year Scanner, and a Code-Style SERP Report**

### Improved
- The SERP Identity Check turned from a raw text dump - unreadable on the dark admin theme - into a GitHub-style code window: line numbers, syntax coloring on the admin's own theme tokens (correct in light and dark), a clean/review status chip, one-click copy, and the old plain-text output still available for support scripts.

### Fixed
- SEO Health Check could report ads.txt (and favicon) as missing while the file was live: the checker requests a byte range, and web servers answer static files with HTTP 206 Partial Content - which the check treated as failure. 206 is now recognized as success and redirects are followed, so sites with a physical ads.txt are reported truthfully.
- The Heading Fixer's "starts lowercase" warning looked wrong because it never said WHICH heading it meant - it checks subheadings inside the article body, not the post title, so a flag on "Linux RAID Setup: mdadm…" read like a false alarm. The warning is now honest twice over: the label says "a content subheading", the message quotes the actual heading text, and the technical-term whitelist grew by ~40 commands (mdadm, vmstat, iostat, netsh, adb and friends) so command-titled sections are no longer flagged at all.
- The Year Updater only suggested last year by default, quietly missing older leftovers. It now scans every title and slug for any past year and shows them as clickable chips - "2021: 4 posts, 2019: 2 posts" - one click selects that year for the bulk update.

---

## [2.46.3] - 2026-07-22  ·  _Patch_
**Advanced SEO Ships Active by Default - the Single SEO Panel Works Out of the Box**

### Improved
- The Advanced SEO hub - the single panel that 2.46.2 made the one way into every SEO tool - used to require manual activation on a fresh install, which would have left new sites with the old scattered entry points until someone flipped the switch. The plugin now activates itself on first install, so the sidebar entry, the module menu and the single-navigation routing are all there from minute one. Existing installs are untouched: whatever activation state you chose stays exactly as it is.

---

## [2.46.2] - 2026-07-22  ·  _Patch_
**One SEO Panel: Duplicate Entry Points Now Route to the Advanced SEO Hub, Legacy Duplicate Screens Retired**

### Fixed
- The standalone SEO Optimizer page and the Advanced SEO hub were the same tool with two front doors: the dashboard's "SEO score" tiles opened /seo-optimizer.php directly, where the sidebar showed no active section and the hub's module menu was missing. Every tool embedded in the Advanced SEO hub (optimizer tabs, health check, heading fixer, content optimizer, auto-linker, redirects and friends) now routes its direct URL into the hub with the right module selected - old links and bookmarks keep working, the sidebar highlights correctly, and there is exactly one way in. The routing is careful: POST requests, embedded (iframe) loads and unknown internal tabs are never redirected, and if the Advanced SEO plugin is deactivated the standalone pages behave exactly as before.
- Two hidden screens left over from old versions were retired into safe redirects, found by a full inbound-link scan of the admin: "Advanced Ad Manager" duplicated banners.php on the same database table, and "Content Scheduler" duplicated the Content Queue - worse, it carried its own outdated CREATE TABLE that could seed a fresh install with the wrong schema. Both now 301 to their successors; nothing was deleted, old bookmarks land in the right place.
- The WordPress REST API migration tool existed but was linked from nowhere - you could only reach it by typing the URL. It now has a visible entry on the Import screen, next to the SQL/CSV path it complements.

---

## [2.46.1] - 2026-07-22  ·  _Patch_
**Customizer Polish: Light/Dark Color Rows Are Now One Aligned Component**

### Fixed
- The light/dark color pair introduced in 2.46.0 looked cluttered: the disabled dark swatch was squeezed into a thin gray sliver by the flex layout, the two rows didn't line up, and the override checkbox floated awkwardly at the end. Each color is now a single aligned component - a fixed four-column grid (sun/moon tag, swatch, hex, control) shared by both rows, so swatches and hex fields sit exactly under each other; the checkbox became a proper toggle switch; and a disabled dark row dims cleanly with a "theme default" placeholder instead of collapsing.

---

## [2.46.0] - 2026-07-22  ·  _Minor_
**Theme Customizer, Reworked: Separate Light & Dark Palettes, New Theme-Specific Sections**

### Added
- Every color in the theme customizer can now be set separately for light and dark mode. Each color shows a Light and a Dark picker; the dark value is written under the theme's real dark mechanism - the data-theme attribute on ten themes, the .dark-mode class on Finance, and the system preference (prefers-color-scheme) on Lifestyle. An "override" switch per color keeps the theme's own dark tone until you opt in, and themes without a dark mode (Crypto is light-only, Tech is dark-native) simply don't show dark pickers - no fake settings. All twelve theme-specific schemas gained the pairing automatically, without a single line changed in their definitions.
- Minimalist and Lifestyle - the two themes that had been falling back to a thin generic panel - got full, hand-written customizer schemas wired to their actual stylesheets: every color maps to the variable the theme really uses (defaults read from the CSS itself, including Minimalist's dark block), font pickers, layout controls (content width; on Lifestyle also section spacing and grid gap), and real section toggles that were wired into the templates - hero, categories bar and newsletter on the homepage; breadcrumbs, share buttons, author card and related posts on articles (Lifestyle additionally: table of contents and the popular-posts widget). Toggles physically remove the markup, they don't just hide it.
- The default schema for future themes also grew: heading, border and surface colors, body line-height, and font pickers that emit their CSS variables directly.

### Improved
- jekcms.com now tells both stories on the features page: the reworked Theme Customizer (with its light/dark palettes) and the AdSense Readiness plugin shipped in 2.45 - described honestly, including that approval is always Google's call.

### Fixed
- The Lifestyle theme's customizer had never actually worked: the theme's header never printed the customization stylesheet, so every saved setting was silently ignored. The calls are now in place - and covered by a behavior test that catches any theme dropping them again.
- The customizer spoke Turkish to English admins in two themes: Personal and Trends had their panel labels written in Turkish inside the theme definition, and the translation dictionary only worked in one direction. All their labels are now bilingual at the source, help texts pass through localization too, a reverse mapping catches any legacy Turkish label, and a new two-language scan across all fourteen themes runs with the test suite - zero leakage, permanently guarded.

---

## [2.45.3] - 2026-07-21  ·  _Patch_
**AdSense Readiness: Stored Scans Auto-Refresh After a Plugin Update**

### Fixed
- After updating the plugin, the dashboard could keep showing the previous version's stored scan - old wording, and no "Show posts" modal button, because that list simply doesn't exist in the old result. The panel now compares the stored scan's plugin version on load and silently re-runs the audit when it's stale, so a new feature never appears to be "missing" just because the visible result predates it. The scan is measurement-only and changes nothing on the site.

---

## [2.45.2] - 2026-07-21  ·  _Patch_
**AdSense Readiness: Sticky Insight Panel, Full-Width Header, and a Post-List Modal**

### Added
- Checks that carry a post list - thin content first - now open a modal: every affected post is listed by title with its word count, and clicking a row opens that post's edit screen in a new tab. No more hunting post IDs from a summary sentence; the list is capped at 200 rows with an honest "first N of M shown" note beyond that.

### Improved
- The empty right side of the AdSense Readiness dashboard is now a sticky insight panel that follows you as you scroll. It carries the full "maturity - honest note" (why green checks alone don't guarantee approval, with your site's first-publish date and last-30-days output), an application-process card with the key numbers (2–14 day review, ~1 week wait after a rejection), and an application-day checklist: single-source AdSense snippet, automatic ads.txt verification, Search Console, and keep-publishing-during-review.
- The header now spans the full layout: the intro paragraph is no longer truncated into a narrow column, and the Re-scan button sits at the far right of the title row.

---

## [2.45.1] - 2026-07-21  ·  _Patch_
**AdSense Readiness: 5 New Checks, a Legal-Page False Negative Fixed, and a Polished Dashboard**

### Added
- Five new checks in the AdSense Readiness audit. SSL certificate: a real TLS handshake verifies the chain and reports the issuer and days until expiry (expiring within 14 days warns, expired fails). Domain: the site must live on a real domain - an IP address or a bare host fails, and IDN (unicode) domains get a punycode heads-up. Google bot access: the homepage is actually requested with Googlebot and Mediapartners-Google user agents to prove the server doesn't block the crawlers AdSense review depends on (honestly labeled as an in-server test - a CDN/WAF in front should also be verified externally). noindex is now its own heavyweight check covering both the homepage meta tag and the SEO setting. Meta description: presence and length of the homepage description (target 120–160 characters).

### Improved
- The dashboard got a design pass: the five category cards now sit in a single equal-width row with ellipsized titles (no more ragged two-line wrapping), and the previously empty right side of the score hero hosts a compact "maturity - honest note" summary with a link to the full text. Status filters became a proper segmented control, fix buttons are now solid primary actions, cards gained consistent depth and hover states, and the score ring color follows the overall verdict instead of the raw number - no more green ring next to "fix the gaps".

### Fixed
- Legal pages were reported missing on sites that serve them through the built-in route templates instead of database pages. jekcms renders complete, AdSense-compliant legal texts at /privacy-policy, /cookie-policy and friends even when no page row exists - the audit now recognizes both paths (plus every slug alias, Turkish and English), and the About/Contact checks follow the same logic: a database page, a theme template or the contact-form plugin all count; only sites left with the bare built-in fallback get a warning.
- Clicking a category card scrolled the section heading under the fixed admin header, landing mid-section. Anchor targets now reserve headroom, so every jump lands with the section title fully visible.

---

## [2.45.0] - 2026-07-21  ·  _Minor_
**New Plugin: AdSense Readiness - a Full Site Audit Through a Reviewer's Eyes**

### Added
- AdSense Readiness plugin: one click scans your site the way an AdSense reviewer would - about 30 real measurements across five areas. Content: published post count against the 25+ target, average post length, thin posts under 300 words listed one by one, category structure (no empty or 3-post-starved categories), duplicate titles, publishing freshness, leftover "lorem ipsum" and still-installed sample content. Legal & trust: all four legal pages (privacy, cookie, terms, disclaimer - the built-in generator creates them in one click if missing), a real About page, a reachable contact channel and the cookie-consent banner. Authors: every active author checked for a real bio in the 3–5 sentence sweet spot (overlong "epic" bios are flagged too), job title, photo, and posts piled onto a single admin account. Technical: HTTPS, site name/tagline/logo, live homepage fetch (indexability, schema, og:site_name, single H1), sitemap.xml, robots.txt access for Googlebot and Mediapartners-Google, 404 behavior and Search Console verification. AdSense: snippet detection with an explicit double-loader warning, and ads.txt validation against your pub-id.
- Every finding shows the measured value - "18 posts (target: at least 25)", not a vague tip - and ships with a direct fix link into the right admin screen: legal page generator, user profiles, category manager, settings. A weighted 0–100 readiness score with an animated gauge, per-category progress bars and status filters (missing / warnings / passed) make the gap list actionable at a glance.
- The report is honest by design: an unscored "maturity" panel states clearly that technical hygiene is necessary but not sufficient - real traffic, site age and perceived content value drive the final decision - and documents the typical 2–14 day review window and the wait-before-reapplying rule. The plugin never promises approval; it removes every reason to be rejected on the measurable side.

---

## [2.44.0] - 2026-07-21  ·  _Minor_
**Person Publisher Support, an SEO Signal Test Matrix for All Themes, and Single-H1 / Language Fixes**

### Added
- Publisher type setting: a personal site can now publish its structured-data publisher as a Person instead of an Organization. Pick "Person" under Settings → SEO and the WebSite node, article publisher references and the about-page reference all switch to a single Person identity - with the contact e-mail expressed the way a Person node expects it. Business sites are untouched: the default remains Organization, and nothing changes unless you opt in.
- An SEO signal regression matrix now guards every release. It activates all fourteen themes in sequence on a live test install and asserts, for each one: exactly one WebSite JSON-LD node; the site name - Turkish characters included - reproduced identically in WebSite.name, og:site_name and the page title; no auto-generated alternateName; the correct publisher type (both Organization and Person modes are exercised); exactly one visible H1; the right html lang; canonical equal to og:url; valid JSON-LD; and no character corruption. The harness ships in the repository and runs as part of the release gate.

### Improved
- One positioning sentence, everywhere: jekcms is a self-hosted blog CMS with built-in SEO and image optimization, running on standard PHP + MySQL hosting. The vague "Next-Gen Smart CMS" phrasing is gone from the homepage, metadata, structured data and the admin login - and so are claims we can't prove: "24/7 support" now reads as support actually works (e-mail, response within 24–48 business hours), "Enterprise Security" now names the real controls (2FA, CSRF protection, rate limiting), and the theme count says exactly 14. The n8n integration is described in one place, as what it is: content arrives as drafts and publishes only after your editorial approval. A security.txt contact file is now published as well.

### Fixed
- The minimalist theme's homepage rendered two H1 headings - the brand in the header and the featured post title. The featured post title is now an H2, so every page has exactly one visible H1 and the brand heading keeps carrying the site-name signal to Google.
- Seven themes read the site language through a helper that falls back to Turkish, while the other themes fell back to English - on a fresh install where no language row existed yet, the same site could declare html lang="tr" on one theme and lang="en" on another. All fourteen themes now read the same source, which follows the language chosen during installation.
- The crypto theme's error and maintenance pages hardcoded lang="tr" regardless of the site's language; they now follow the site language setting.
- The "Powered by jekcms" footer credit across all themes now carries rel="nofollow". It is a technology credit for readers, not an SEO signal - sitewide template links from one network shouldn't pass link authority, and search engines discount them anyway.

---

## [2.43.4] - 2026-07-21  ·  _Patch_
**Theme Switching Verified End-to-End - About and Contact Now Work on Every Theme**

### Improved
- Theme switching itself was exercised the way a real user would do it: all fourteen themes were activated in sequence on a live test install - each activation running the theme's own migration hook - and after every switch, eight real pages (home, a post, a category, search, about, contact, a static page, and the 404 page) were fetched over HTTP and checked for errors. 112 page loads, zero failures. Per-theme customizations were also verified to survive a switch away and back, without leaking into the other theme's settings. The test harness ships in the repository so this can be re-run before any release.

### Fixed
- Switching themes no longer breaks the About and Contact pages. Eleven themes ship without their own about template (and two without a contact template); on a site that hadn't created those pages yet, switching from a theme that had the template to one that didn't turned working footer links into 404s. The router now falls back to an honest built-in default rendered through the theme's page template - with the contact form auto-injected - and the moment you create a real "about" or "contact" page in the admin, your content takes over.
- Three themes (crypto, minimalist, health) ignored page content handed to them by the router and re-queried the database by slug, which broke the new built-in defaults and any router-provided page. They now use the provided content first, exactly like the other eleven themes.

---

## [2.43.3] - 2026-07-21  ·  _Patch_
**AI Keys Encrypted at Rest Everywhere, and the Main CI Pipeline Now Runs Every Quality Gate**

### Improved
- The main GitHub deployment pipeline now runs the same quality gates as a local release: the fresh-install acceptance test, the hardening regression suite, the schema linter and the i18n linter all execute on every push to main - a regression in any of them stops the deployment before it reaches production. The hardening suite itself grew to 37 checks, including real cryptographic behavior tests for the new key vault (plaintext never lands in the stored JSON, legacy entries migrate, masked hints never leak the full value).
- The fresh-install schema now includes the multi-key AI columns, which previously existed only in a secondary schema file - saving multiple Gemini keys on a brand-new install could fail with a database error.

### Security
- AI provider API keys are now stored encrypted everywhere. The multi-key Gemini list and the flat provider key fields (OpenAI, Groq, Cohere, Claude) are encrypted with authenticated AES-256-GCM before they touch the database, the settings form shows only a masked hint and never echoes a stored key, and every consumer - content tools, cron, connection tests - reads through the same decryption gate. A one-shot migration converts existing records automatically on the next cron pass, verified end-to-end on a real database.
- Signing out is a pure POST form now. The interim design carried the CSRF token in a GET link, which could land in access logs, browser history and prefetchers; the admin logout links are now styled POST forms, so the token never appears in a URL.
- A short mixed-version window could crash AI key reads: the migration check called a brand-new method without guarding against the older class still being loaded mid-deploy. All migration detection now runs behind a guarded helper and inside its own try block, with failures logged instead of swallowed.

---

## [2.43.2] - 2026-07-21  ·  _Patch_
**Review Follow-up: Crypto Edge Case, Transparent Secret Migration, CSRF-Protected Logout, and Permanent Hardening Tests**

### Fixed
- Decrypting an encrypted empty value works again. The new authenticated-encryption format rejected the shortest valid packet (a zero-byte ciphertext), breaking the encrypt/decrypt round-trip contract for empty strings.
- The schema linter's success message now reports the number of currently open findings instead of the raw baseline line count, which had kept showing already-resolved entries.

### Security
- Stored secrets now migrate to authenticated encryption on their own. When an AI provider key or a Google OAuth token stored in the legacy format is read successfully, it is transparently re-saved in the new integrity-checked format - long-lived secrets no longer wait for the user to re-enter them.
- Signing out is now CSRF-protected. A plain GET to the logout address could previously be triggered by an external page to force-end an admin session; logout now requires a valid token (admin links carry it - still one click) and shows a small confirmation page otherwise.
- The audit fixes are locked in by a permanent hardening test suite that runs on every release: encryption round-trips including the empty-value and tampering cases, route targets that must exist, fail-closed API role checks, the cron result contract, and error-message masking. A regression in any of these now blocks the release.

---

## [2.43.1] - 2026-07-21  ·  _Patch_
**Audit Fixes: Reliable Cron Output, Working /login Route, and Authenticated Encryption**

### Fixed
- The cron runner no longer crashes when a run is already in progress. The lock branch returned a bare error string while the CLI reporter expected structured results, producing a fatal error on every overlapping run - and the shutdown path then tried to send an HTTP status from the command line, masking the original error. The result contract is now uniform, the reporter is defensive, and CLI errors go to stderr with a proper exit code.
- The public /login and /logout routes work again. They pointed at an auth/ directory that never shipped, so every hit returned a server error; they now redirect to the admin login and logout pages.
- The optional AI bulk worker no longer logs database errors on installations without its table: the web-side tick now checks for the table first, exactly like the cron side always did.
- Two more fresh-install schema gaps closed by the new acceptance test: scheduled task results and the social queue's completion timestamp now exist in the shipped schema, and failed tasks write to the correct error column.

### Security
- Stored secrets are now protected with authenticated encryption. Encrypted values (AI provider keys, Google OAuth tokens) are written as versioned AES-256-GCM with integrity checking; existing records keep decrypting and migrate transparently as they are re-saved.
- The API's write authorization is now fail-closed: a user record with an empty or unknown role gets no write capabilities.
- API error responses no longer echo raw exception details. Clients receive a fixed message with a correlation ID; the full detail goes only to the server log.

---

## [2.43.0] - 2026-07-20  ·  _Minor_
**Offline Documentation in Every Package, and Fresh-Install Schema Repairs**

### Added
- The installation package now ships the full documentation offline. All 37 guides are bundled as self-contained HTML in both English and Turkish under documentation/ - no external assets, readable without an internet connection. The admin panel's "How to use this" links open the local copy first and only fall back to jekcms.com when the folder is absent, so in-product help keeps working even if the vendor site is unreachable.
- One-click sample content. On an empty site, the Posts screen now offers to load six short, well-formatted starter articles across three categories - with generated cover images - so a fresh install shows what your theme really looks like. The samples double as a formatting guide (headings, lists, quotes, images) and are removed with a single click, covers and categories included, without touching anything you created yourself.
- Fresh-install acceptance testing joined the release pipeline. Every release now installs the shipped database schema into a clean MySQL and runs the product's critical write paths against it in strict mode - the class of bug where code writes a column the packaged schema doesn't know is caught before a package ever reaches a customer. The internationalization check runs in the same pipeline, so untranslated admin text can no longer slip into a release unnoticed.

### Fixed
- Creating an API key on a fresh install works again. The admin screen stores API keys as a SHA-256 hash, but the shipped schema still described the old plaintext-token layout, so the very first "Create key" click on a new install failed with a database error. The schema now matches the code, and existing installations are repaired automatically on their next cron pass.
- Automation logging and the social share queue no longer lose data on strict-mode databases. The automation log rejected entries whose source was "system" or "admin" (values the code actually writes), and the social queue had nowhere to store the published-at time and the platform's post ID after a successful share. Both tables are aligned with the code and heal themselves on existing installations.
- The pricing page FAQ no longer claims online payments are "coming soon" while the checkout buttons on the same page are live - it now explains card payment, instant delivery, and the invoice/bank-transfer option honestly, in both languages.

---

## [2.42.0] - 2026-07-14  ·  _Minor_
**Auto-Activated Plugins Now Create Their Tables, a Rate-Limited License Endpoint, and Gates That Are Honestly Green**

### Fixed
- Auto-activated plugins now install their database tables on a fresh install. A plugin marked AutoActivate was switched on automatically, but its activate.php - which creates the tables - only ever ran when you toggled the plugin by hand in the admin. On a brand-new install Newsletter therefore appeared active while newsletter_campaigns, email_templates, newsletter_queue, newsletter_clicks and email_logs were never created, and the Campaigns screen died with a fatal error. Activation now runs once per plugin version, is idempotent, adds no query on the hot path, and repairs installations that are already in the broken state on their next request. If one plugin fails to install its schema, the site stays up and the attempt is retried.
- Author social links, the reader-facing editorial box and the similarity gate carry the fixes shipped since 2.41.0: social profiles were invisible on author archives in seven themes, and the similarity gate now uses roughly a quarter of the memory it used to on large sites (measured: 64MB → 16MB on a 2,000-post blog).

### Security
- License activation is rate limited (20 attempts per IP per hour), matching the limiter the heartbeat already had.

---

## [2.41.0] - 2026-07-13  ·  _Minor_
**Editorial Transparency Readers Can See, Paraphrase-Aware Similarity, and a Test That Actually Runs**

### Added
- "How this content was made" box: the editorial fields you fill in (AI usage disclosure, original-contribution note, sources, YMYL flag) are now shown to readers under the post - in every theme, with no template edits. Sources also continue to be emitted as schema.org citations. The box appears only when you have filled the fields in, and it can be turned off in Settings.
- Editorial fields are now part of the REST API: every post response carries an "editorial" object (ai_disclosure, original_notes, sources, ymyl), so external editors, archives and n8n flows can read and act on them.
- Editorial checklist in the post editor: missing sources, missing original-contribution note or an undisclosed AI usage are listed as informational reminders. YMYL-flagged posts without sources or without a human approval are called out. Nothing here ever blocks publishing.

### Improved
- Content-similarity protection now catches rewrites, not just copies. Three measures work together: verbatim overlap (5-gram), partial copy (containment - a copied section buried inside an otherwise original post), and term overlap (TF-IDF cosine - the same article rewritten with different sentences). Each has its own threshold in Settings. The comparison window grew from the last 120 posts to a configurable 500, and each post is compared over its first 12,000 characters (chunked, so a wider scope does not raise memory use).
- Honest naming: this is lexical near-duplicate and term-overlap protection, not embedding-based semantic analysis. It catches verbatim copies, near-duplicates, reordered sentences, embedded partial copies and same-term rewrites; it does not claim to catch two posts that target the same search intent with entirely different wording. The acceptance test fails the build if the product ever over-claims this.

### Fixed
- The publishing-policy acceptance test now proves behaviour instead of matching text. It builds an isolated MySQL fixture and measures the real decisions on real SQL: publish/block outcomes, gate_state persistence, the absence of fabricated approvals, approval invalidation on edit, seven content-similarity scenarios (verbatim, near-duplicate, reordered, partial, paraphrase, false-positive control, and window depth) and the editorial-field consumers. It runs on every push in CI. Previously it could report success while a fatal error had occurred; a fatal now fails the build.

---

## [2.40.0] - 2026-07-12  ·  _Minor_
**Editorial Transparency, Near-Duplicate Protection, and a Tighter CSP**

### Added
- Editorial Details panel in the post editor: declare the sources a post is based on (one URL per line - they are emitted as schema.org citations on the published page), record an original-contribution note, disclose AI usage (none / AI-assisted / AI-generated, human-reviewed), and flag YMYL content. Everything is optional, stored per post, and requires no theme changes.
- Content-similarity protection in the quality gate: in addition to the existing title checks, the gate now measures body-level overlap between a new post and the last 120 published posts. Content that overlaps above the threshold (default 80%, configurable in Settings) is blocked before publishing; noticeably-similar content produces a cannibalization warning. This closes the near-duplicate class that title checks alone cannot see.
- The publishing-policy acceptance test now runs automatically: it is wired into both the local release gate and the CI pipeline, so no future change can silently reopen a publish path around the quality gate.

### Security
- Content-Security-Policy hardened: 'unsafe-eval' removed from script-src after a full inventory (no first-party or third-party script in use requires eval). 'unsafe-inline' remains by documented decision - themes use inline scripts and the Custom Header Scripts feature outputs user-pasted snippets that cannot carry nonces.

---

## [2.39.0] - 2026-07-12  ·  _Minor_
**Publishing Policy: One Gate, Your Choice, an Honest Record**

### Added
- A single publishing policy now governs every path that can put a post live - the AI draft screen, the content queue, scheduled publishing, the REST API and n8n webhooks. Automatic publishing remains entirely your choice: if you turn it on, posts go live without review, exactly as you asked. What changed is that no path can quietly skip the quality gate while it is switched on, and every publication is recorded honestly.
- Publication audit trail: each post now records how it reached the reader - its source (manual, AI, JSON, n8n, API, queue) and its publication mode (draft, scheduled, automatic, reviewed). When a human editor approves a post, jekcms stores who approved it, when, and a fingerprint of the exact content they approved. Automatic publishing never fabricates a human approval - it is recorded as automatic, plainly.
- Approval invalidation: if an approved post is edited afterwards, the stored fingerprint no longer matches and the old approval is treated as void.
- Risk notices in the admin: the AI Draft, JSON Import and content automation screens now carry a permanent, non-blocking note explaining that generated or imported content can be inaccurate or low-value, that publishing without review can affect search visibility, and that the choice of draft, schedule or direct publish is yours. Turning auto-publish on, or turning the quality gate off, shows a visible warning next to the setting - never a modal, never a forced checkbox.

### Fixed
- The AI draft screen wrote posts straight to the database and never consulted the quality gate, even when the gate was switched on. It now goes through the same publishing policy as every other path; if the gate holds a post back, it is saved as a draft and the reasons are shown.

---

## [2.38.0] - 2026-07-12  ·  _Minor_
**Honest Freshness Signals, a Content Quality Gate for Automation, and Full-Document Revision Restore**

### Added
- Editorial date model: posts now track "last meaningful content change" separately from internal system touches. Schema.org dateModified, article:modified_time and sitemap lastmod are generated from the new signal - so bulk SEO passes, counters and cache refreshes no longer make hundreds of posts look "updated today" to search engines. When editing a published post you can also override the automatic detection: mark a save as a content update or a technical fix.
- Content Quality Gate: every automated publish path - content queue approval and publish (single and bulk), scheduled publishing, REST API and n8n webhooks - runs the same deterministic quality checks before anything goes live: minimum content length, duplicate and near-duplicate titles, and broken local image references block publication with visible reasons; missing featured image, internal links or headings raise warnings. The gate re-runs at the moment of publishing (so post-approval edits are re-checked), and fails closed: if the check itself errors, nothing is published. Thresholds are configurable in Settings.
- Full-document revisions: each revision now stores a complete snapshot - SEO meta, categories, tags, featured image, author, status and dates - and restoring one brings back the content, SEO, taxonomy, featured image and author. Publication status and dates are deliberately not restored, so restoring never unpublishes a live post or rewrites its history. The state before a restore is saved as its own revision, and the revision limit is now configurable (default raised from 10 to 50).
- Author Person schema now includes verifiable sameAs links built from the author's social profiles and website, alongside the job title, bio and photo added in the previous release.

### Improved
- The REST API now returns explicit ISO 8601 editorial dates (content_modified_at, reviewed_at) on post endpoints and accepts content_modified_at on writes, so migrations and rewrites can preserve original dates.

### Fixed
- Schema dateModified and sitemap lastmod could report a date earlier than the publish date on scheduled posts; both are now clamped so a modification date never precedes publication.
- The sample admin account seeded by a manual database import now ships with an unusable password hash, and the installer sets real credentials as before.

---

## [2.37.0] - 2026-07-10  ·  _Minor_
**Legal Pages Repaired and Expanded, Author Archives Fixed, Tag Indexing Made Consistent**

### Improved
- The default Cookie Policy was rewritten to be genuinely comprehensive in both languages: cookie categories with purposes, legal bases and durations in a table, first/third-party and session/persistent distinctions, named third parties with opt-out links, consent management and withdrawal, browser instructions, Do Not Track / Global Privacy Control, and a legal-basis section (KVKK on Turkish sites, GDPR/ePrivacy on English ones).

### Fixed
- The built-in legal page templates shipped with corrupted text in all 13 themes - Turkish characters and arrow symbols rendered as garbage ("â†’", "Çerez") on fresh installs that had not saved their own legal pages. The templates were re-encoded and every character now renders correctly in both languages.
- Opening an author archive on the Personal theme returned a server error: a routing variable leaked into the template and shadowed the real author record. Author pages now render on every theme, and a non-existent author correctly returns 404.
- Tag archives could be indexed by search engines even while tag archives were disabled in SEO settings - the sitemap respected the setting but the page-level robots meta did not. With tag archives off (the default), every tag page is now noindex.
- On the Finance theme, the author box at the end of a post showed the author's name as plain text; it now links to the author's archive page, and the Pets theme's archive pages now emit a proper page title and meta description instead of just the site name.

---

## [2.36.0] - 2026-07-10  ·  _Minor_
**Personal Theme: Full-Width Brand Logo with Automatic Light/Dark Switching**

### Added
- The Personal theme now supports a full-width brand logo in the header: upload your logo (and an optional dark variant) under Settings → Branding and it replaces the icon + site-name pair, switching automatically with the visitor's light/dark preference. The site name stays in the markup as a visually-hidden heading, so the Google site-name signal is preserved. Nothing changes for sites without an uploaded logo.

---

## [2.35.0] - 2026-07-10  ·  _Minor_
**Stories, the Instagram Way: One "Latest Posts" Bubble That Plays Your Recent Content**

### Improved
- Automatic post stories were redesigned around how Instagram actually works: instead of one bubble per post crowding the strip, there is now a SINGLE "Latest Posts" bubble - tap it and the posts from your chosen window (3, 7, 15, 30 days… up to 90) play as slides, newest first, each with its featured image, title and a "Read Post" button. The bubble is fully virtual: nothing is written to the stories database, new posts appear in it the moment they are published, old ones drop off as they leave the window, and the ring lights up again whenever a new post arrives.
- The bubble's name follows the site language ("Son İçerikler" / "Latest Posts") and can be customized in settings. Bubbles you created by hand are untouched and keep their place next to it; the per-post bubbles generated by the previous version are cleaned up automatically.

### Fixed
- Opening the Stories admin page by its direct URL (without a module parameter) returned a server error - a strict-mode array access crashed before the page could render. The page now opens correctly from anywhere.

---

## [2.34.0] - 2026-07-10  ·  _Minor_
**Stories Strip Becomes a True Latest-Posts Showcase**

### Improved
- With auto-stories enabled, the strip now carries EVERY post published within the story lifetime window (7 days by default) - not just posts published after the feature was switched on. Older posts are backfilled automatically every hour, each story retires based on its post's publish date, and the newest post always sits first in the strip, Instagram-style.
- The strip now announces itself: when auto-stories are on and no custom heading is set, a heading in the site's language appears above the circles - "Son İçerikler" on Turkish sites, "Latest Posts" on English ones. Set your own heading to override it, or enter "-" to hide it entirely.

---

## [2.33.0] - 2026-07-10  ·  _Minor_
**Image Captions Done Right: Visible Captions Are Now a First-Class Editor Feature**

### Added
- New "Caption" field in the image details dialog: add a visible caption under any image, shown identically on every theme via self-contained styling. The dialog now clearly separates the two concepts - alt text is invisible and for search engines and screen readers; the caption is the text readers actually see. Captions render live in the editor and are editable with one click.

### Fixed
- Editing a post that contained figure-wrapped images could leak the old caption markup as a visible plain paragraph under the image - the editor did not understand the figure/figcaption structure, so saving unwrapped it and turned caption text into body text. The editor now parses figures natively: real captions survive editing round-trips intact, and legacy captions that merely duplicated the alt text are dropped automatically instead of becoming visible.
- Opening the image details dialog could scroll the page behind it, so you lost sight of which image you were editing. The background now stays exactly where it was while the dialog is open and after saving.

---

## [2.32.0] - 2026-07-10  ·  _Minor_
**Click, Resize, Align: Full Image Editing Inside the Editor**

### Added
- Images in the post editor are now fully editable in place, the way WordPress users expect. Click an image and a floating toolbar appears right on it: size presets (Small 300px / Medium 600px / Full width), left-center-right alignment, a details button and remove - plus four corner handles you can drag to resize freely, with a live pixel readout while you drag. Aspect ratio is always preserved.
- New image details dialog (toolbar pencil or double-click the image): see and edit the alt text, title tooltip, exact pixel width and the image URL in one place, with a live preview. Alt text finally gets a proper editing home after insertion - good for accessibility and image SEO.
- Sizing and alignment are written into the content as self-contained inline styles, so they render identically on every theme - no theme CSS support required, and images never overflow on mobile (max-width is built in).

### Fixed
- The alt text label in the image insert dialog was hardcoded in Turkish and appeared untranslated on English admin panels.

---

## [2.31.2] - 2026-07-10  ·  _Patch_
**Posts List: One-Click SEO Score Refresh, Editor and List Finally Agree**

### Added
- New "Recalculate SEO Scores" button on the posts list: refreshes every post's stored SEO score with the current scoring engine - in batches of 100 with live progress, so a 1,000-post site takes seconds instead of hitting a timeout. Useful after upgrading, since scores saved by older versions used the old scoring rules.

### Fixed
- The score in the editor and the score in the posts list could differ: the editor's live analyzer inspects the actual page structure (headings, tables, snippet blocks) while the save-time engine cannot, so recomputing on save produced a different number. The editor now passes its own score along when you save - the list shows exactly what the editor dial showed.
- The "Analyze All" AI button appeared on every installation, including ones with no AI provider configured, where clicking it could only show a setup notice. The button now appears only when AI is actually configured.

---

## [2.31.1] - 2026-07-10  ·  _Patch_
**SEO Score You Can Trust: Fixed Budgets, No More Reward for Leaving Fields Empty**

### Improved
- Each check group in the SEO widget now shows its point contribution (e.g. "20/25p" next to Keyword) so you can see exactly where a score comes from and which section is worth fixing first.

### Fixed
- A post with NO focus keyword could score 80-90, and the score DROPPED the moment you entered one - the old ratio model removed the keyword checks from the denominator when the field was empty, so withholding information was mathematically rewarded. Scoring now uses fixed category budgets (keyword 25, content 20, structure 15, basics 15, readability 10, visuals 10, schema 5): an empty keyword field burns its whole 25-point budget, and filling in information can only raise your score, never lower it. The same flaw existed in the score saved on every post update (an even stronger version: keyword-less posts were graded out of 50 and could reach 100) - post saves now use the same fixed-budget engine as the SEO Optimizer page, so all scores finally speak the same language.
- Turkish keywords containing İ/I (e.g. "İçerik Pazarlaması") silently failed every match - title, content and density checks all reported "keyword not found" because of a Unicode case-folding quirk. Keyword matching is now Turkish-aware across the editor widget, the save-time score and the SEO Optimizer. Density also counts whole words only (a short keyword inside longer words no longer inflates the percentage) and word counting is UTF-8 correct.
- The title length check said "good" up to 70 characters while the SERP preview's pixel meter showed the same title being cut at ~580px - the two now agree (60-character budget), and a keyword missing from the title is no longer punished twice.

---

## [2.31.0] - 2026-07-10  ·  _Minor_
**SEO Assistant: Content Structure Checks, Pixel-Accurate SERP Preview, Wider AI Analysis**

### Added
- New "Content Structure" check group in the editor's SEO assistant - seven checks that mirror how editors actually review a draft: duplicate H1 in the body (your title is already the page H1), skipped heading levels (H2→H4), a too-thin intro before the first heading, a missing conclusion/summary section on long posts, table and list usage, and a featured-snippet readiness check that looks for a question heading followed by a concise 40–60 word answer.
- The SERP preview now measures your title and description in pixels, the way Google actually truncates them (~580px for titles, ~990px for descriptions on desktop). Character counts stay, pixel widths appear next to them and turn red when the limit is exceeded - no more titles that pass the character check but still get cut in results.
- AI deep analysis covers four new dimensions: overall content quality (informativeness, originality, freshness), Google Helpful Content fit, AI-search readiness (would an AI Overview cite this page?), and AdSense policy suitability - including thin-content and clickbait-mismatch warnings before you publish.

### Fixed
- The SERP preview showed a broken icon instead of your favicon: it pointed at a file path that only exists on jekcms.com, not on customer installations. The preview now resolves the site's real favicon through the same priority chain the front end uses (uploaded favicon, site-root favicon files, generated icon), with a letter-badge fallback so the slot is never empty.

---

## [2.30.0] - 2026-07-09  ·  _Minor_
**Google Console: PageSpeed Tab, Fresh Search Data, Stability Fixes**

### Added
- New PageSpeed tab: measure any page of your site with Google PageSpeed Insights (Lighthouse) right from the panel - mobile and desktop scores for Performance, Accessibility, Best Practices and SEO, lab metrics (FCP, LCP, TBT, CLS, Speed Index) and real-user Core Web Vitals (CrUX) when Google has field data for your site. Works without a Google connection; results are cached for 24 hours. An optional API key setting raises the measurement quota.

### Fixed
- Search Console reports were consistently thinner than the GSC interface: the API omits the last ~2 days by default ("final" data), so recent queries and clicks simply never appeared - the exact "my search terms don't show up" complaint. All Search Console reports now request fresh data, matching what the GSC UI shows.
- The Top Queries and Top Pages cards swallowed API errors and displayed a misleading "No data" - a quota or permission problem now shows its actual, actionable message on the card itself (same for the Analytics tables).
- When Google was unreachable, every page load fired the full set of live API calls with 20-second timeouts each, freezing the panel; failed responses are now briefly cached so the page stays responsive, and the Refresh button retries immediately. The response cache table also cleans up its expired rows, which previously accumulated forever.

---

## [2.29.1] - 2026-07-09  ·  _Patch_
**ZeroTrack Analytics: Data Collection Restored on Production Sites**

### Fixed
- ZeroTrack silently stopped recording visits on production installations: the standalone beacon endpoint read database credentials only from .env, but production installs keep the real credentials in .env-production (the installer writes them there). The endpoint could never connect, answered every beacon with a polite 204, and the dashboard showed zeros while the site had traffic. The endpoint now uses the same environment-file priority as the rest of the CMS (.env-production first), and a failed database connection is written to the error log instead of disappearing without a trace.
- Page views could be counted twice: both the plugin hook and the core footer injected the tracker script, and the plugin side ignored the once-per-page guard. The guard is now honored on both paths - one tracker, one beacon, one count per view.

---

## [2.29.0] - 2026-07-09  ·  _Minor_
**SEO Analyzer: Turkish-Correct Matching, Keyword Cannibalization Warning, New Checks**

### Added
- Keyword cannibalization warning: as you type a focus keyword, the analyzer checks whether another post already targets it and names that post - the classic premium-plugin feature, built in.
- Three new checks: a warning when the meta description merely copies the title, a nudge when no image alt text contains the focus keyword, and a heads-up for slugs containing Turkish/special characters.

### Fixed
- Turkish focus keywords were silently failing: JavaScript lowercases dotted İ into a combining character, so a title like "İçerik Rehberi" never matched the focus keyword "içerik" - the analyzer wrongly reported the keyword missing from the title, description, headings, and first paragraph. A Turkish-aware folder now backs every comparison, and the slug check ascii-folds the keyword ("beslenme önerileri" correctly matches "beslenme-onerileri").
- Keyword density counted substrings ("spor" also counted "sporcu"); it now counts whole words. Internal/external link detection resolves the real hostname instead of matching the site name anywhere in the URL. The analyzer also stopped re-rendering every 2.5 seconds, which used to force categories you had collapsed back open.
- On installations without the AI settings table, the editor died mid-page with "Server Error" while rendering the AI tab; the check is now failure-safe and the editor always loads.
- The social preview card showed a broken image for uploads-relative featured paths; description length limits were aligned to 160 everywhere.

---

## [2.28.3] - 2026-07-09  ·  _Patch_
**Health Theme Speaks Your Site Language on the Frontend**

### Fixed
- On Turkish sites the Health theme still printed dozens of hardcoded English strings - section titles (Most Popular, Trending Topics, Latest Articles, Recommended), the entire footer navigation (About, Categories, For You, Editorial, Connect and every link inside them), the author card (About Author, View All Articles), the comment form (Leave a comment, Name, Email, Post comment), search, 404, tags, and the fallback header menu (Home, About). All of them now follow the site language setting: Turkish sites read fully Turkish, English sites are unchanged.

---

## [2.28.2] - 2026-07-09  ·  _Patch_
**Health and Travel Headers No Longer Leak Broken Markup**

### Fixed
- On the Health and Travel homepages the brand link's H1 was printed inside the aria-label attribute, breaking the attribute and leaking a literal « - home"> » text next to the logo (most visible on fresh installs without a logo). The H1 now renders inside the link body where it belongs; the accessibility label and the SEO site-name signal both work as intended.

---

## [2.28.1] - 2026-07-09  ·  _Patch_
**Wizard Polish: Come Back Days Later, Nothing Is Lost**

### Improved
- Take the prompt, close the browser, come back next week with the AI's JSON: the wizard now remembers every choice, greets you with a "Jump to import" shortcut, and the step chips are clickable so you can move to any step directly - no more starting over.
- The Content Studio menu is now one flat list in a clear order (Overview, Content Wizard, AI Content, Automation, Content Queue) - the confusing "Advanced" sub-group is gone - and it stays visible inside the Content Queue and Automation pages too, so sub-pages no longer feel like leaving the studio.
- The Pinterest and external-link option cards were realigned (checkbox beside the title instead of floating above it) and light up when selected.

### Fixed
- The sample JSON no longer carries a fixed example date in scheduled_at - some AIs copied that stale date into every article. Scheduling belongs to the wizard's own final step.
- The old JSON generator form inside the import tab was removed (the wizard replaced it); the tab now cleanly hosts the raw import tools (JSON file, Google Sheets, CSV) with a pointer to the wizard.

---

## [2.28.0] - 2026-07-09  ·  _Minor_
**Content Wizard: Plan, Create, and Schedule in One Guided Flow**

### Added
- The new Content Wizard (Content Studio → Content Wizard) replaces the old maze of JSON wizard, batch planner, and import tab with one step-by-step experience: how many articles → topic and keywords → richness (word count, images, Pinterest, authority links) → who creates it → schedule. Your theme profile is auto-detected, so recipe, travel, and finance themes automatically request their special fields.
- Two creation paths, same quality contract: use your own ChatGPT/Claude/Gemini account for free (copy one prompt, drop the returned JSON back - the wizard imports and validates it), or let jekcms generate everything through your API key, article by article with a live progress bar. Both land in the same review queue.
- The final step schedules the whole batch on a rhythm (daily, every 2-3 days, weekly) with a randomized time window, and explains the image workflow plainly: every article ships with a ready image plan (per-image generation prompts); generate covers automatically via the AI Images plugin, or create them anywhere, name them by slug, upload to uploads/temp and press Match Images.

### Improved
- Content Studio's inner menu was decluttered (Posts and New Post moved back to the main sidebar where they belong) and it now stays visible on every studio sub-page, so you never lose your bearings. The n8n automation planner and raw queue live under a clearly labeled "Advanced" section.
- The single-draft AI tool now shares one AI client with the wizard (Gemini, Groq, and OpenAI - OpenAI upgraded to gpt-4o-mini).

---

## [2.27.6] - 2026-07-09  ·  _Patch_
**The Finance Footer Shows Your Logo Instead of Plain Text**

### Fixed
- The Finance theme footer always printed the site name as plain text and never used the logo you uploaded. It now shows the logo, preferring the dark-mode variant because the footer background is dark in both themes. Sites without a logo keep the text heading exactly as before.

---

## [2.27.5] - 2026-07-09  ·  _Patch_
**A Newly Uploaded Logo Now Appears Immediately**

### Fixed
- Replacing your logo from Settings → Branding could leave visitors looking at the old one for a long time. Uploads are served with a one-year "immutable" cache header, so once a browser or CDN had the file at that address it never asked again - and a CDN could keep serving a stale copy even after the file on the server changed. Logo URLs now carry the file's modification time, so a new upload is a new address and every visitor sees it on the next page load.

---

## [2.27.4] - 2026-07-09  ·  _Patch_
**Author Pages Get Photos and an Archive Layout Fix**

### Improved
- Author archive pages now show the author's photo next to their name in both Finance and Pets - the header no longer reads as an anonymous text block.

### Fixed
- Finance archive pages (category, tag, author) stacked the sidebar full-width below the article cards because the layout container had no grid rules; the sidebar is back in its right-hand column. The archive breadcrumb also lost its detached white band, matching single posts.
- Author archive pages claimed every author was a "Financial Analyst" when no credential was set; the fabricated fallback was removed and only real credentials render.
- On the Pets homepage, when the newest post was the only one published, the grid below the featured card rendered as a large blank area; a short "more articles on the way" note now fills it.

---

## [2.27.3] - 2026-07-09  ·  _Patch_
**Finance Theme: Sans Headings, Breadcrumb Fix, Dark-Mode Readability**

### Improved
- The default heading font switched from the serif Fraunces to Inter: every heading across the theme now shares one modern sans family. Sites that picked a custom heading font in the Customizer keep their choice.

### Fixed
- On single posts the breadcrumb sat in a detached band that ended up unreadable behind the colored post header; it now lives inside the header as light, legible text.
- In dark mode, links inside articles and the table of contents used the light-mode teal and nearly disappeared against the dark background; dark mode now switches them to a bright, readable tone without touching buttons or the hero.

---

## [2.27.2] - 2026-07-09  ·  _Patch_
**Finance Theme: Sticky Table of Contents, Author Bio, Tidier Cards**

### Improved
- The "In This Article" table of contents no longer pushes the article down from the top of the content: it moved into the right sidebar, where it stays visible (sticky) while the reader scrolls through long articles.
- Article cards were tidied up: date and reading time sit on one muted line separated from the content, and the author appears as an aligned chip with a round photo instead of a loose letter placeholder. The homepage now also loads author photos for its cards.
- More breathing room between the homepage hero and the "Latest Articles" section.

### Fixed
- The author box under articles rendered without the author's biography because the router does not pass it; the template now loads the bio itself, so the full author card (photo, name, bio) appears.

---

## [2.27.1] - 2026-07-09  ·  _Patch_
**Finance Theme: Design Consistency Pass and Author Byline Fix**

### Fixed
- Every Finance article showed "Staff Writer" as the byline and skipped the author box entirely, even when the post had a real author. The template expected author data in a nested array while the router provides flat fields; the template now reads both, so the correct name, avatar and author box render on every post.
- The Finance theme received a design consistency pass: the serif display font is now reserved for article headlines while all interface labels use the sans family, the color palette was unified around the theme's navy and gold (the off-brand purple button and blue underlines are gone), the newsletter box no longer blends into the hero, the unused gray band between header and hero was removed, the trending numbers and footer fine print are readable, the author avatar aligns with its name, and archive pages say "1 Article" instead of "1.00 Articles".
- Hardcoded newsletter and footer texts that promised "market analysis and investment tips" were replaced with neutral wording that fits any finance site built on the theme.

---

## [2.27.0] - 2026-07-09  ·  _Minor_
**Logo Variants: Dark-Mode and Retina Logos, Uploaded from the Panel**

### Added
- Settings → Branding now accepts three optional logo variants alongside your main logo: a dark-mode logo and 2x (retina) versions of both. When the visitor switches to dark mode the logo swaps instantly - no page reload - and high-density screens automatically receive the sharper file. If you never upload a dark logo, nothing changes: the light logo is used everywhere, exactly as before.
- Themes with permanently dark areas (like the Pets footer) automatically prefer the dark-mode logo there when one is uploaded, so a dark-text logo no longer disappears into a dark background.

### Fixed
- The Finance homepage never listed articles on any installation: the home route loaded the template without passing it data, so the "Latest Articles" section always claimed the site was empty. The template now queries published posts itself, with pagination.
- A sweep of rough edges reported on fresh installs: the tagline no longer duplicates next to the logo in the Finance header, raw emoji icons were removed from category chips and lists in both Finance and Pets, a literal "NULL" tag and a "0.00 views" line no longer render in the Finance sidebar, empty tag boxes hide themselves, the featured-post category badge no longer overlaps the title in Pets, and legal pages regained a readable header in all themes.

---

## [2.26.1] - 2026-07-09  ·  _Patch_
**Theme Honesty: Placeholder Stats Removed, Fresh-Install Language Fixed**

### Fixed
- The Finance theme homepage shipped with hard-coded placeholder claims - invented reader counts, satisfaction percentages and a fake "expert analysts" figure. All of it is gone: the hero now speaks with your site name and tagline, and the stats strip only appears once it has real numbers from your own database to show.
- Fresh installs now seed the site language from the setup wizard. Previously the language row was never written, so every new site quietly fell back to Turkish in the footer and legal pages - even when everything else was in English.
- Finance and Pets headers printed the logo and the site name side by side, doubling the brand. With a logo set, the text is now kept for screen readers only; without a logo, the text brand still shows.
- The Pets homepage listed every category - including empty ones and the seeded "Uncategorized" - each with a "0" badge. Category lists now show only categories that actually have published posts, without count badges.

---

## [2.26.0] - 2026-07-09  ·  _Minor_
**Zero-Setup Scheduling: Posts Publish On Time Without a Server Cron**

### Added
- Scheduled posts and the content queue no longer depend on a server cron job. A built-in scheduler keeps a "next job due" timestamp and, when that moment arrives, runs the publishing engine right after a page response has been delivered to the visitor - so a post scheduled for 14:37 goes live on the first visit at or after 14:37, and the visitor never waits for it. On hosts that cannot detach the response, the work is handed to a lightweight background request instead.
- A real cron job is still first-class: when one is configured it takes over completely and the visitor-triggered scheduler switches itself off, adding zero overhead. It can also be disabled explicitly with the JEK_DISABLE_PSEUDO_CRON constant.

### Improved
- The old fallback rolled a dice on every request (a 1% chance), which meant late posts on quiet sites and wasted database work on busy ones. The new scheduler is deterministic: on a normal request it reads one or two tiny files and does nothing else - no database queries, no guesswork.

---

## [2.25.0] - 2026-07-09  ·  _Minor_
**First-Publish Journey: Redesigned Welcome Guide**

### Improved
- The dashboard welcome guide was rebuilt as a slim one-line journey rail: a circular progress ring, five connected step dots and a single call-to-action for whatever comes next. It takes a fraction of the space of the old checklist and reads at a glance.
- The five steps now follow the real order of setting up a site: site identity (name and tagline), logo, first category, first published post, and securing your admin password. Every step updates live as you complete it anywhere in the admin, and each links straight to the right screen.
- "Pick a theme" and "connect an AI provider" are no longer setup steps - keeping the theme you chose during installation is a perfectly good choice, and AI is optional.

---

## [2.24.2] - 2026-07-09  ·  _Patch_
**Featured Image Path Fix in Theme Templates**

### Fixed
- A handful of theme templates (Recipes cards and pages, Starter posts, Pets error page) printed the featured image path exactly as stored in the database. Relative paths then resolved against the site root and returned 404, so those images never showed. All of these now resolve through the central image helper, which builds the correct uploads URL and serves the best available format.

---

## [2.24.1] - 2026-07-09  ·  _Patch_
**Logo Aspect Ratio & Accessibility Fixes**

### Fixed
- Site logos in the Health and Travel themes now declare their real pixel dimensions instead of fixed placeholder values, so uploaded logos of any shape render at the correct aspect ratio without distortion or layout-shift warnings.

---

## [2.24.0] - 2026-07-08  ·  _Minor_
**Setup Wizard 2.0: WordPress Migration at Scale & Smart Recovery**

### Added
- Resumable WordPress migration: progress is saved on the server after every batch - if your browser closes or the connection drops mid-migration, reopening the wizard offers to continue exactly where it left off.
- Same-server fast path: when WordPress lives on the same hosting account, images are copied directly from disk instead of downloaded over HTTP - large media libraries migrate in a fraction of the time.
- Smarter server pre-check: disk space, memory limit, upload size and next-gen image support are now verified up front, with plain-language guidance for anything that needs attention - required items block, optional ones just warn.
- Full WordPress fidelity: pending, private and scheduled posts keep their status, comment reply threads are preserved, comment author links are carried over, and your site logo is localized automatically.

### Improved
- Wizard actions are protected with a per-session token, and the legacy parameter that allowed re-running installation on an already-installed site has been removed.

### Fixed
- In-place migrations (same domain) now migrate images correctly: previously same-domain image URLs were skipped as "already local", and removing the old WordPress files afterwards broke every image in your content.
- Large sites no longer risk server timeouts: imports run in time-budgeted batches with keyset pagination, and comments are imported in batches too - sites with tens of thousands of posts and comments migrate reliably on shared hosting.
- Tag and category names containing commas are no longer split into separate terms, and long tag lists are no longer truncated.
- Your existing .htaccess is backed up before installation replaces it, featured images resolve from WordPress metadata instead of unreliable legacy URLs, and stale responsive image attributes pointing at the old site are cleaned up.
- The setup wizard now speaks your language end to end - every server-side message is available in English and Turkish, and unrecoverable server errors return a readable explanation instead of a blank response.

---

## [2.23.1] - 2026-07-08  ·  _Patch_
**Managed-Install Indicator Hardening**

### Fixed
- Centrally-managed installations without the license enforcement stack no longer show a dead-end "Update Available" banner and sidebar badge - the managed-install marker is now honored everywhere the update UI is rendered.

---

## [2.23.0] - 2026-07-08  ·  _Minor_
**Commerce Core: Updates, License Portability, Plan Upgrades & Support**

### Added
- License portability from the customer panel: see every site bound to your license, remove one to free the slot, add a new domain, and activate there - moving a license between sites takes a minute and needs no support ticket.
- Theme and plugin updates now flow through the same signed channel as core: RSA-signed manifest covers every package, one-click theme/plugin updates work in the admin panel, and a publish pipeline ships them (package → verified upload → catalog).
- Plan upgrades from the customer panel: pay only the difference, your license key stays the same, and your site limit rises the moment payment completes - no re-activation on your sites.
- Support hardening: ticket confirmation emails to customers, staff notifications on replies, customer file attachments, priority support wired to your plan (Pro+ can open urgent tickets), and contact-form messages now land in the support queue instead of a write-only table.

### Improved
- Core update notes in the admin panel now show the real release changelog instead of a generic package label.
- Update access tier is now read from the license record, so plan upgrades take effect on the update channel instantly.

### Fixed
- License seat operations no longer depend on the execution context - the customer panel, admin, and API all use the same database seam (previously the panel path could fail fatally).
- Support tables are now guaranteed with self-healing schema (including legacy installs), so the customer portal cannot hit a missing-table error.

---

## [2.22.0] - 2026-07-08  ·  _Minor_
**Site-Wide SEO Hardening**

### Added
- Archive pages (category, tag, author, search) now generate their own unique titles, meta descriptions, and Open Graph tags - no more duplicate-title clusters across archives, on every theme, with no theme changes required.
- Optional tag archives: a new SEO setting turns /tag/ pages into real, sitemap-listed archives (thin tags stay auto-noindexed). Off by default, matching modern crawl-budget guidance.
- Feeds now declare a WebSub hub, so feed readers and discovery services get real-time update pushes; uploaded images receive an automatic humanized alt text when none is provided.

### Improved
- The first large content image on each page is now promoted to eager loading with high fetch priority - a direct LCP (Core Web Vitals) win on image-led pages.
- Meta descriptions no longer cut words in half: automatic descriptions now end on word boundaries with clean punctuation.
- Retired Google/Bing sitemap-ping calls were removed from the publish path (they only added seconds of dead waiting), and duplicate IndexNow submissions were deduplicated to a single ping per publish.
- Sitemap accuracy: real last-modified dates in the index, paginated post sitemaps are announced above 50k URLs, and video sitemaps join the index when video posts exist.

### Fixed
- Structured data output is hardened: post content is now escaped everywhere a schema is written, so no article can break the schema block.
- Open Graph URLs on archive pages pointed to the homepage; they now match the canonical URL. og:locale now always agrees with the html lang attribute.
- On subdirectory installs the og:image check failed silently and social cards shipped without an image; the base path is now resolved correctly.
- Non-existent category and author URLs returned an empty page with HTTP 200 (soft-404); they now return a real 404. Duplicate Recipe/FAQ schema emissions are prevented page-wide.

---

## [2.21.2] - 2026-07-08  ·  _Patch_
**Stories: Consistent Emoji Art, Reaction Switching & Live Reaction Stream**

### Improved
- Reactions now use embedded SVG emoji art (Twemoji) instead of OS emojis - the same crisp, modern look on every device and browser, with no external requests.
- You can now change your reaction: tap a different emoji and the previous one is replaced, with counts adjusted correctly behind the scenes.
- Earlier reactions are now visible to every viewer as a subtle ambient stream - tiny emojis float up the story while it plays, proportional to how many reactions the slide collected.
- The Statistics page was redesigned: KPI tiles on top, per-slide view bars, CTR column, emoji-by-emoji reaction breakdowns, inline poll result bars, and a visual completion meter per story.

---

## [2.21.1] - 2026-07-08  ·  _Patch_
**Instagram-Style Story Reactions**

### Improved
- Story reactions were redesigned in Instagram's quick-reaction language: six bare emojis (❤️ 😂 😮 😢 🔥 👏) with a springy pop on tap and a shower of emojis floating up the story - no button chrome, no grey chips.

---

## [2.21.0] - 2026-07-08  ·  _Minor_
**Stories v1.1 - Auto-Stories, Polls, Reactions & Analytics**

### Added
- Auto-stories: when you publish a post, a story is created automatically from its featured image, title, and link - and retires on its own after a configurable lifetime. Your story strip stays fresh with zero manual work.
- Poll slides: ask a question with 2–4 answers; visitors tap to vote and instantly see live percentage bars. One vote per visitor, no login required.
- Emoji reactions (🔥 ❤️ 👏) on every slide - a single tap, cookie-free, one reaction per slide, with a satisfying burst animation.
- Statistics tab: per-slide views with a 7-day column, link clicks with CTR, reactions, poll result breakdowns, and a completion rate showing how many viewers reach the last slide.

---

## [2.20.2] - 2026-07-08  ·  _Patch_
**Stories Cache Fix & Cleaner Admin**

### Improved
- The Stories admin was decluttered: slide editing is now collapsed behind an Edit toggle, add-slide tools are grouped into tidy accordions, and settings use aligned rows with inline inputs.

### Fixed
- The Stories viewer script is now served with a server-cache bypass, so viewer fixes reach visitors immediately after an update instead of being pinned to a stale cached copy.
- Closing the viewer is hardened at the style level as well - the close button, Escape, and swipe-down work even if a theme stylesheet interferes.

---

## [2.20.1] - 2026-07-08  ·  _Patch_
**Stories Viewer Fixes & Inline Links**

### Fixed
- The story viewer close button (and Escape / swipe-down) now reliably closes the overlay.
- Slide links are now clickable text instead of a separate button: the caption or card text itself opens the link, and inline links can be placed on any word with [visible text](url) syntax.
- The story-age indicator in the viewer header now shows explicit units (e.g. "3 h"), so it can no longer be mistaken for the slide duration.

---

## [2.20.0] - 2026-07-08  ·  _Minor_
**Stories - Instagram-Style Stories for Your Site**

### Added
- New Stories plugin: a tappable story strip with a full-screen viewer - image, video (MP4/WebM), and text-card slides with auto-advancing progress bars, swipe/keyboard navigation, and hold-to-pause. Mobile-first, dependency-free, and zero page weight when no story is live.
- Every slide can carry a caption, a custom duration, and a call-to-action link with its own label - turn announcements into traffic.
- Scheduling and auto-expiry: stories go live and retire on their own; permanent "Highlight" stories pin to the end of the strip. View counts are tracked per story, cookie-free.
- Placement is yours: choose the strip position (below header, top of content, top of page, above footer, or a custom CSS selector) and target pages from settings - saved per theme, works on every theme without touching theme files.
- Appearance controls with live preview: circle or vertical-card shape, three sizes, classic gradient / solid / no ring, alignment, optional strip heading, and automatic gray rings for already-watched stories.

---

## [2.19.4] - 2026-07-08  ·  _Patch_
**License Enforcement Gap-Closing**

### Improved
- The managed-install marker is now cryptographically signed and bound to its domain. Legitimate managed installs are unaffected.

---

## [2.19.3] - 2026-07-08  ·  _Patch_
**License Enforcement & EULA Hardening**

### Improved
- Licence verification records which distribution a copy came from, so an unauthorised redistribution of a licensed copy can be identified. Legitimate installations are unaffected.
- The End User License Agreement (EULA) was strengthened with explicit clauses on embedded copy-tracking, its evidentiary value, liquidated damages, and reverse-engineering/rebranding bans; checkout now records EULA acceptance.

---

## [2.19.2] - 2026-07-08  ·  _Patch_
**Install Integrity Hardening**

### Improved
- The install-integrity subsystem was strengthened so unauthorized modification or redistribution of a licensed copy is detected and traceable more reliably. Legitimate installs are unaffected.

---

## [2.19.1] - 2026-07-08  ·  _Patch_
**Traffic & Distribution: Web Push Repair, Single IndexNow Key and Outreach Pacing**

### Improved
- The weekly opportunity limit in the backlink workspace is now actually enforced: once the week's quota is used, new additions are paused with a clear message - keeping outreach deliberate, exactly as the screen promises.
- Traffic Health now includes a Web Push row: service-worker reachability, subscriber count and the last send at a glance.

### Fixed
- Web Push now works end-to-end. The public endpoints the browser needs (service worker, key, subscribe) were never wired into the router, so enabling push could not deliver a single notification. They are now first-class routes, subscriptions are validated before being stored, and sending respects a time budget so a large subscriber list can never stall publishing.
- One IndexNow key per site. The plugin and the core search pinger each generated their own key, leaving two key files in the site root and duplicate submissions. Both layers now share a single key; changing or regenerating it updates everything and removes the stale key file.
- Saving a setting after a test or an error no longer shows a generic "Saved." - the real result (test outcome, error detail) is now displayed.
- If VAPID keys could not be generated during activation, Web Push stayed permanently broken with no way to recover; the settings screen now regenerates them automatically and reports failures clearly.

---

## [2.19.0] - 2026-07-08  ·  _Minor_
**Social Auto-Publish: Instagram Stories, Discord, Evergreen Re-sharing and Reliability**

### Added
- Instagram Stories. Every new post can now also be shared as a 9:16 story a few minutes after the feed post - the image is prepared automatically from the featured image. On by default, one toggle in settings.
- Discord channel publishing. Zero-friction: paste a channel webhook URL and every new post lands in your community as a rich embed (title, description, image, link). No app registration, no OAuth.
- Evergreen re-sharing. Opt-in: older evergreen posts are periodically re-shared to your text channels for steady archive traffic - age threshold and daily cap are configurable, visual channels are excluded, and the same post is never repeated within the window.
- Failed-item recovery. The queue screen now lets you retry or delete failed items (one or all) and shows a 7-day per-platform success-rate table.

### Improved
- Adding a new token-based platform no longer requires editing the admin screen: connection forms are generated from the platform registry.
- Facebook Page connections now exchange for a long-lived token and refresh themselves - previously the token silently died within hours and the account broke on first publish.
- The queue is now claimed atomically per item, so overlapping schedulers can never double-publish; stuck items self-recover after 30 minutes, and web-cron runs respect a time budget.

### Fixed
- Pinterest "Diagnose" results were never written to the log (a status value the table did not accept was silently dropped).
- Expired connections are now labeled as expired with a clear reconnect signal instead of a generic error.
- The X/Twitter authorization no longer requests a media permission the adapter never uses.

---

## [2.18.34] - 2026-07-07  ·  _Patch_
**Admin Raw-Key Repair: 249 Missing Translations Restored**

### Fixed
- Several admin pages showed raw translation keys instead of text (e.g. "admin_blog_posts.th_title") - in both languages. 249 missing dictionary entries were authored in Turkish and English across the blog posts, licenses, email templates, order detail, invoices, backups and login screens; a new linter check now blocks any future use of an undefined key.
- The theme catalog page and the sidebar's First-Install Package label were hardcoded in Turkish; they now follow the admin language.
- The invoices screen crashed on load: its overdue-count query referenced a column that never existed (due_at → due_date).

---

## [2.18.33] - 2026-07-07  ·  _Patch_
**Customer Portal Fully Bilingual + a Language-Leak Shield**

### Improved
- A new internal language-leak linter guards every future change: any new user-facing string that is not born as a TR/EN pair is caught before release, so this class of bug cannot silently return.

### Fixed
- Turkish text no longer leaks into the English customer portal (and vice versa). Every remaining single-language page was made properly bilingual: security settings, email verification, forgot/reset password, checkout and its success/cancel pages, support tickets, downloads and order details.
- The setup wizard now speaks English. The first screen a new buyer sees was almost entirely Turkish; it is now fully bilingual with a TR/EN switcher, follows the browser language by default, and all of its error messages are translated too.

---

## [2.18.32] - 2026-07-07  ·  _Patch_
**Site Name Signal Completed Across every theme**

### Fixed
- Every theme's homepage now marks the site name as an H1 heading - completing all four signals Google documents for choosing the site name shown in search results, so Google stops falling back to the bare domain. The heading renders with zero visual change; inner pages keep their content H1. (Personal shipped in the previous release; the remaining 13 themes are covered now.)
- The Minimalist theme's header brand was hardcoded to a specific site name; it now follows the Site Name setting like every other theme.
- The Finance theme showed no brand at all when no logo was uploaded, and its homepage detection could mislabel search or paginated pages; both were corrected.
- The Recipes theme rendered its brand as an H1 on every page, giving articles two H1s; the brand is an H1 on the homepage only now.

---

## [2.18.31] - 2026-07-07  ·  _Patch_
**Personal Theme: Site Name Signal Completed for Google (Homepage H1)**

### Fixed
- Google could fall back to showing your domain instead of your site name in search results. The Personal theme's homepage had no H1 heading - one of the four signals Google documents for choosing a site name (WebSite structured data, og:site_name, title, and a prominent heading). The header brand now renders as an H1 on the homepage only, with identical visual styling; inner pages keep their content H1.

---

## [2.18.30] - 2026-07-07  ·  _Minor_
**Buying Goes Live: Pricing-Page Checkout and a Discount Campaign Manager**

### Added
- The pricing page now sells. Every plan's button opens the secure checkout with that plan preselected; signed-in customers get their email and name prefilled, and the checkout language follows the site language.
- Discount campaign manager. Define campaigns in the admin - percentage or fixed amount, date windows, redemption limits, per-plan restrictions and special-day presets (New Year, Black Friday, and more). Campaigns sync to the payment provider automatically; the pricing page shows a campaign banner and can apply the code at checkout without the customer typing anything.

### Fixed
- Plan prices defined in code had drifted from the public pricing page; they are aligned again.

---

## [2.18.29] - 2026-07-07  ·  _Minor_
**International Payments via Polar, Instant License Delivery, and an Account Security Overhaul**

### Added
- International card payments via Polar (Merchant of Record). Every paid Polar order automatically creates the customer account, issues the license key, generates the invoice and emails the key - no manual steps. Deliveries are idempotent, webhook signatures are verified, and the checkout thank-you page shows the license key the moment it is ready.
- Email verification for customer accounts. New registrations receive a verification link (sign-in is never blocked); changing your email re-requires verification of the new address and notifies the old one. A new resend-verification page replaces links that previously led nowhere.
- Account deletion (GDPR/KVKK). Customers can permanently anonymize their account from the Security page with password confirmation; order and invoice records are retained as required by law.
- Real login history. The Security page now shows actual sign-in attempts (date, IP, outcome) - the old list was wired to a table nothing ever wrote to.

### Improved
- Brute-force protection is now database-backed. The old limiter counted attempts inside the visitor's own session, so clearing cookies reset it; limits are now enforced per email and per IP across sessions, and every attempt is audit-logged.
- Changing your password now confirms it by email and refreshes the session; the non-functional "Remember me" checkbox was removed (sessions already persist for 30 days).

### Fixed
- The email verification page queried columns that never existed in production, so verification links could not work; it now uses the real schema.
- Viewing a support ticket linked to an order could fail due to a query against a non-existent table.
- Site-validation bots of payment providers were blocked by an over-broad user-agent filter, which made provider onboarding fail with "could not reach this URL".

---

## [2.18.28] - 2026-07-07  ·  _Patch_
**Sign-In Flow Streamlined: Session-Aware Header and Google-Only Social Login**

### Improved
- The site header now recognizes signed-in customers. After signing in or registering, the "Sign In / Get Started" buttons are replaced with "Dashboard" and "Sign Out" - on desktop and in the mobile menu.
- Signing in no longer pulls you away from the page. Logging in or registering from the site keeps you where you were instead of forcing a redirect to the customer dashboard; Google sign-in returns you to the page you started from.
- Your language choice follows you into the customer portal. Browsing the site in English opens the dashboard in English after sign-in; browsing in Turkish opens it in Turkish.
- Social sign-in is now Google only. The rarely used GitHub, Facebook and Microsoft sign-in options were removed from the sign-in modal, the portal pages and the admin settings.
- Signing out now returns you to the homepage instead of the login screen.

### Fixed
- Google sign-in errors are now shown. The login page listened for the wrong URL parameter, so OAuth errors (cancelled sign-in, misconfiguration, inactive account) were silently swallowed; all error codes now surface with bilingual messages.
- The registration modal accepted submissions without the Terms of Service checkbox being ticked; acceptance is now enforced.
- Sign-in and registration API calls resolved to the wrong path on subfolder installations; they now respect the site base path.
- Password reset now works on installations missing its table. The password_resets table only existed in a development migration; when absent, the forgot-password form crashed. The table now self-heals on first use, and a mail delivery failure no longer breaks the flow.
- Login error messages mixed English and Turkish regardless of the chosen portal language; they now follow it.

---

## [2.18.27] - 2026-07-05  ·  _Patch_
**Content Tables Are Now Styled in the Personal Theme**

### Fixed
- Tables inside articles now have proper borders, a header row and spacing. The Personal theme had no table styling, so tables rendered as plain unbordered columns that were hard to read. They now have cell borders, a shaded header row, comfortable padding, zebra striping and horizontal scrolling on small screens.

---

## [2.18.26] - 2026-07-05  ·  _Patch_
**Schema Gaps Closed for Voting, AI SEO Analysis and IP Blocking**

### Fixed
- Article voting now works. The up/down vote feature (used by the crypto theme) wrote to a post_votes table and a posts.votes column that the schema never created - and an old migration even defined the table with mismatched column names. The table and column are now part of the schema, self-heal on existing sites, and the stale migration was corrected.
- AI SEO analysis is now saved. The editor's AI analysis wrote to seo_meta columns (ai_score, ai_analysis, ai_analyzed_at) that did not exist, so results were never persisted. The columns were added to the schema and self-heal on existing sites.
- The IP block list has a proper schema table. Previously it only existed when an admin happened to open the Security Center; it is now part of the core schema and self-heals.

---

## [2.18.25] - 2026-07-05  ·  _Patch_
**Schema Consistency: Silent Database Errors Fixed + Drift Guard**

### Improved
- A schema drift guard now runs in the release pipeline. A new tool cross-checks every table/column written by the code against the schema and plugin definitions; any newly introduced mismatch fails the release, preventing this class of fresh-install error from recurring.

### Fixed
- Comment replies and API comment creation now save reliably. Both wrote to a column name (ip_address) that did not exist on the comments table (the correct column is author_ip), so these paths failed on every install. They now use the correct column.
- Automatic IP blocking now actually blocks. The security module wrote a non-existent blocked_at column, so blocks were silently dropped; it now uses the correct column.
- Theme switching and settings saves are safe on fresh installs. The settings table gained created_at/updated_at columns (added to the schema and self-healed on existing sites) - code wrote these timestamps but the fresh-install schema lacked them.
- ZeroTrack registers correctly on activation. Its plugin record used the wrong column names (active/core instead of is_active/is_core).

---

## [2.18.24] - 2026-07-05  ·  _Patch_
**Log and Data Hygiene: A Self-Limiting CMS**

### Improved
- Automatic maintenance now covers every accumulating store. Raw view records (180 days), auto-link logs, SEO ping logs and expired Google Console cache entries are pruned on the existing maintenance schedule, and oversized log files (including php-errors.log) are rotated centrally with 30-day cleanup of old rotations.

### Fixed
- The database error log can no longer grow without bound. It now rotates at 5 MB with a single backup kept, matching the application log. A recurring cron error had been able to grow this file indefinitely.
- Two chronic error sources were silenced at the root. The webhook queue self-heals missing api_tokens columns on older installs (and the webhook feature starts working), and the AI bulk worker skips quietly when its table is not installed - both had been writing an error entry every minute.

---

## [2.18.23] - 2026-07-05  ·  _Patch_
**ZeroTrack: Interactive Trend Chart and Full Localization**

### Improved
- The trend chart was redesigned from scratch. The bare line chart is now an interactive bar chart: hovering highlights the bar and its neighbors, shows a tooltip with views and unique visitors, and updates the live value in the header. Days with no data render as zero instead of being skipped, and the "Today" range now shows an hourly breakdown.
- KPI cards now compare against the previous period. Page views, unique visitors and sessions show a rise/fall percentage next to the label.
- The whole plugin follows the admin design system and language. Every label on the dashboard and settings pages is fully localized (Turkish admin shows Turkish everywhere), and hard-coded light-theme colors were replaced with design tokens so dark mode renders correctly. Top pages gained proportional usage bars.

---

## [2.18.22] - 2026-07-05  ·  _Patch_
**Google Console: Consistent Reports and a Permanent-Connection Guide**

### Improved
- Search Console and Analytics now report the same date window. GA4 requests previously ended "today" while Search Console ended yesterday, so overview KPIs compared different periods. Both now use the identical range, making trends directly comparable.
- Keyword and page tables show up to 50 rows (previously 20), and indexing-coverage scans now cover up to 2,000 URLs (previously 500) in line with Google's URL Inspection daily quota.
- Reconnect banner now explains the most common cause. When Google drops the connection with invalid_grant - typically because the OAuth app was left in "Testing" mode, which expires grants after 7 days - the panel says so and walks through publishing the app to production for a permanent connection. The setup guide covers this too.
- Search Console site addresses are normalized on save. Entering a bare domain becomes a proper domain property (sc-domain:), and URL-prefix properties get their required trailing slash - malformed values used to fail silently with empty reports.

---

## [2.18.21] - 2026-07-05  ·  _Patch_
**Newsletter Result Pages Work on Every Theme, in Both Languages**

### Fixed
- Newsletter subscribe/confirm/unsubscribe pages no longer crash on non-Personal themes. These pages called a Personal-theme helper directly, which caused a server error on any other active theme. They now use a theme-safe helper and render their texts in the site language (Turkish or English) instead of hard-coded Turkish.

---

## [2.18.20] - 2026-07-05  ·  _Patch_
**Visible Spam Protection, Reliable Newsletter Signup, Consistent Plugin Naming**

### Improved
- The built-in spam filter is now visible and explainable. The Comments screen links directly to Spam Protection settings, flagged comments show their spam score with the reasons that triggered it, and the spam tab offers a one-click "Not Spam" action. The filter itself (link limits, keyword/IP/e-mail blacklists, submit-speed and repeat-offender checks) was already scoring every comment behind the scenes.
- Plugin names and ordering are consistent everywhere. The sidebar now uses the same localized plugin names as the Plugins screen, and both lists are sorted alphabetically by the displayed name.
- Theme customizer is fully localized. Tab and theme descriptions now appear in Turkish on Turkish admin panels, and the page title follows the admin language.

### Fixed
- Newsletter signup now works from every theme. Several themes posted their subscribe forms to endpoints that did not exist (/newsletter, /api/v1/newsletter/subscribe), so signups silently failed. Both endpoints now reach the newsletter plugin, and the API works in sub-directory installs too.
- Fresh installs no longer break on comments or subscribers. The installer schema was missing the spam-score columns on comments and the subscribed_at column on newsletter subscribers; both are now in the schema and self-heal on existing sites.
- New-post notification e-mails render correctly. The notification campaign stored post data as raw JSON that would have been printed into the e-mail; the sender now resolves it into the template placeholders.
- Crypto theme footer now obeys the customizer. The "Brand blurb" field is actually rendered, the social-icons toggle works, the site name is no longer hard-coded, and the footer subscribe form posts to the correct endpoint.

---

## [2.18.19] - 2026-07-05  ·  _Patch_
**Instant Admin Asset Updates, Dropdown Clipping Fix**

### Fixed
- Admin CSS/JS updates now reach the browser immediately. Stylesheet and script URLs are versioned by file modification time instead of the CMS version number, so hotfixes no longer require a hard refresh or a version bump to become visible.
- Custom dropdown panels are no longer clipped by their card. When a select panel (such as the Author picker in the post editor) is open, its containing card temporarily allows overflow so the full option list is visible.

---

## [2.18.18] - 2026-07-05  ·  _Patch_
**Author Picker on the Post Editor, Sentence-Aware Excerpts**

### Added
- Posts can now be assigned to a different author from the editor. A new Author dropdown in the Publish box lists the site's writers; the change is saved with the post. Autosave and quick-edit paths are unaffected.

### Fixed
- Auto-generated excerpts no longer cut off mid-phrase. The generator now prefers the last full sentence within the window, ignores version-number dots (like "GPT-3.5"), is UTF-8 safe for Turkish characters, and inserts spaces where block tags met. Existing truncated excerpts across all sites were regenerated from content.

---

## [2.18.17] - 2026-07-04  ·  _Minor_
**Pro Theme Customizer: Font Previews, Import/Export, Turkish UI, Deeper Options**

### Added
- Theme settings can now be exported and imported as JSON - move a finished design to another install in one click, with schema-validated import, cross-theme confirmation and a one-click "Reset to defaults" that preserves footer-builder data.
- Font pickers became real font pickers. A central 38-family library backs every font field (empty dropdowns are gone), the current font sits selected at the top, every option renders in its own typeface, and a live preview line updates as you browse.
- Deeper per-theme options, all wired to real output: the Personal theme gained homepage controls (hero slide count, popular section and count, categories toggle, posts-per-page for the latest grid) and a Post Page tab (sidebar, author card, related posts and count, comments) - every switch verified to change the rendered page.

### Improved
- The customizer speaks Turkish now. Over a hundred remaining English field and tab labels across all theme schemas were translated for Turkish admin sessions.

---

## [2.18.16] - 2026-07-04  ·  _Patch_
**Fresh-Install Audit: Theme Switching, Customizer and Setup Hardened End-to-End**

### Fixed
- A full customer-journey audit (installer → theme switching → customizer → import) fixed nine fresh-install bugs. Subdirectory installs no longer hit an infinite redirect on About/legal pages; single-post pages now receive author data, so the News theme no longer crashes; the Tech theme's missing helper, the Finance theme's missing comments partial, and Health theme null-image crashes are all resolved.
- Search works on every host now. Reusing one SQL placeholder twice broke search with an SQL error on servers where PDO prepares are not emulated - fixed in the core query builder, the Health theme and the quiz plugin.
- Saving the Theme Customizer no longer wipes other settings. It used to replace the theme's whole customization record, silently deleting footer-builder data; it now updates only its own fields. The footer builder likewise activates only on themes that render it, instead of corrupting other themes' footer settings.
- Setup polish: application logging now creates its log directory on first use (it was silently dead on fresh installs), broken absolute-path ErrorDocument rules were removed, and session ini warnings on first requests are gone.

---

## [2.18.15] - 2026-07-04  ·  _Patch_
**Media Library: Click-to-Edit Restored, Smarter Alt Text Editing**

### Improved
- Alt text editing got a live character counter and guidance (ideal ≤125 characters) so image SEO fields are filled properly, not just filled.

### Fixed
- Clicking an image in the media library opens its detail/edit screen again. The lightbox was capturing every click on image cards, so the screen where alt text, caption and description are edited had become unreachable. Zooming now has its own magnifier button on the card (and clicking the preview on the detail page).

---

## [2.18.14] - 2026-07-04  ·  _Patch_
**Ad Placements Standardised Across All Themes, Honest Slot Panel**

### Improved
- Every theme now renders the standard ad placement set. An audit found the personal and trends themes rendered no ad slots at all, health and recipes only one or two - ad code pasted in the admin simply never appeared. All themes now support: below navigation, above/inside/below the article, between archive cards and above the footer.
- The ad manager now tells the truth per slot. Each slot card shows whether the active theme actually renders it ("In theme" / "Not in theme" badge), and the four legacy slots that no current theme uses are hidden unless they hold saved code.

---

## [2.18.13] - 2026-07-04  ·  _Patch_
**Hotfix: Footer Customizer Save No Longer Rejected**

### Fixed
- The real root cause of the footer customizer's "CSRF token mismatch" was a field-name mismatch, now fixed at the core. The form emits its token as `_token` while the handler read `csrf_token` and passed an empty string, which blocked the fallback lookup - so every save was rejected even in a fresh session. The validator now treats an empty token as "not provided" and falls back to all accepted field names; invalid tokens are still rejected.

---

## [2.18.12] - 2026-07-04  ·  _Patch_
**Footer Customizer Redesign, Newsletter Styling, Session-Lifetime CSRF**

### Improved
- The footer customizer got a visual overhaul. Templates are now picked from illustrated layout thumbnails instead of a text list, sections follow a consistent card design, and a sticky save bar keeps the action always in reach.
- The footer newsletter block is now fully configurable. Besides the title and intro, you can set the input placeholder, the button text and a display style - plain, boxed card or accent-tinted card - with matching styles for dark footers and mobile.

### Fixed
- "CSRF token mismatch" on save is gone. Security tokens used to hard-expire after one hour, so any admin form left open longer - the footer customizer, a long post edit - died on submit. Tokens are now valid for the whole login session, per the standard per-session pattern.

---

## [2.18.11] - 2026-07-04  ·  _Patch_
**One-Click Edit for Every Legal Page**

### Improved
- Every row in the legal page status table now has an Edit button. For pages still served from the theme's built-in template, clicking Edit creates the page from the ready-made text using your site settings and opens the editor immediately - no detour through the generator form. The explanatory text on the screen was also rewritten in plain language.

---

## [2.18.10] - 2026-07-04  ·  _Patch_
**Pages Hub With Inner Navigation, Legal Pages Finally Editable at a Glance**

### Improved
- The Pages screen is now a proper hub with an inner sidebar - the same pattern as Settings. Modules are grouped under headings: Pages (all pages, new page) and Legal Pages (status & edit, generator). The old single-scroll screen that mixed the generator, a status table and a legacy record list into one confusing page is gone.
- Every legal page now has a clear path to editing. Pages backed by a CMS record show an Edit button; pages currently served from the theme's built-in template are labelled "theme default" and offer a one-click Create action that jumps to the generator with that page preselected.

### Fixed
- Hover row actions (Edit | View | Trash) in content lists are left-aligned under the title again. A shared action-cell style had pushed them to the right edge of the title column in posts, categories, tags and quiz lists.
- The legacy legal-records block was removed from the CMS admin. It edited a marketing-site table that has no effect on a CMS site's public pages, which made the screen genuinely misleading.

---

## [2.18.9] - 2026-07-04  ·  _Patch_
**Category Slug Renames Get Automatic 301s, 404 Logging Heals Itself**

### Added
- Renaming a category slug now creates a 301 redirect automatically - in both the admin panel and the REST API. Combined with v2.18.8's post-slug redirects, no rename anywhere in jekcms can silently orphan an indexed URL anymore.

### Fixed
- 404 logging works on every install now. The not-found log table was only created when an admin first opened the Redirects page; on sites where that never happened, every 404 was silently discarded and the "suggest redirect" list stayed empty forever. The logger now creates its own table on first use.

---

## [2.18.8] - 2026-07-04  ·  _Patch_
**Automatic 301 on Slug Change, Legacy URL Guard, Cleaner Crawl Budget**

### Added
- Renaming a published post now creates a 301 redirect automatically. Previously every slug change silently left the old URL as a 404 in Google until someone noticed and added a manual redirect - a across every installation Search Console audit found exactly this pattern in the wild. The redirect is created on save, existing chains pointing at the old slug are re-pointed at the new one, and duplicate sources are never inserted.
- Built-in guard for legacy WordPress URL families. Retired Turkish tag archives (/etiket/…) now return 410 instead of soft-404 redirects, taxonomy AMP leftovers (/author/…/amp, bare /amp, /amp/page/N) redirect in a single hop, so migrated sites stop accumulating Search Console errors.

### Improved
- Crawlers no longer waste budget on write-only endpoints. robots.txt now disallows the analytics beacon (/zt-track) and webhook paths, which previously showed up as "other 4xx" noise in Search Console.

---

## [2.18.7] - 2026-07-04  ·  _Patch_
**Search Console Cleanup: Retired Tag URLs Are Now Crawlable (410)**

### Fixed
- Retired /tag/ URLs can now leave Google's index. robots.txt disallowed /tag/ while the pages correctly returned 410 Gone - but a crawler that is blocked can never see the 410, so hundreds of dead tag URLs stayed frozen in Search Console error reports indefinitely. The disallow is removed; Google can now crawl the 410 responses and drop the URLs for good.

---

## [2.18.6] - 2026-07-02  ·  _Patch_
**Comprehensive Legal Pages, Unified Footer Credit, Author Card Fix**

### Improved
- Legal pages are now comprehensive and professional out of the box. The default Privacy Policy, Terms of Service, Cookie Policy and Disclaimer texts were rewritten editorially in both languages: data categories, legal bases, retention periods, Google AdSense/analytics disclosures with opt-out links, a cookie category table, permitted-use and liability sections. Sites that publish their own legal pages are unaffected - defaults apply only when no custom page exists.
- One footer credit everywhere. The footer bottom bar now reads "Powered by jekcms" in every language - the former Turkish translation of the credit was dropped in favor of a single brand-standard phrase.

### Fixed
- Legal pages are readable on dark-bodied themes. The universal legal template had no background of its own, so themes with a dark page body rendered near-invisible headings on a dark surface. The template now pins an explicit light panel with fixed text colors, plus proper list and table styling.
- Author card uses its full width. The author bio in the crypto theme was capped at 480px, wrapping sentences into a cramped column next to the avatar; the cap is removed.

---

## [2.18.5] - 2026-07-02  ·  _Patch_
**Crypto Theme: Legacy TOC Cleaner No Longer Swallows Article Bodies**

### Fixed
- Articles no longer render truncated. A legacy WordPress-import cleaner in the single template removed inline tables of contents with overly broad patterns: any H2 merely containing the word "içerik" - e.g. "AI content production" - triggered deletion of everything up to the next list, silently cutting up to 90% of an article at render time (the database content was intact). The cleaner now only scans the first 3000 characters, matches exact TOC phrases, and caps the removal window.

---

## [2.18.4] - 2026-07-02  ·  _Patch_
**Crypto Theme: Full-Width Layout and Styled Content Tables**

### Improved
- Homepage post grid and single articles now align with the header width. The "All Posts" section and the article layout previously used a narrower container, and the article body was additionally capped at 736px - both now follow the site's full 1400px line, so wide screens are actually used.

### Fixed
- Content tables render properly in articles. Table styling was scoped only to static pages, so tables inside posts appeared bare (no borders, no header background). Article bodies now get the same professional table look, with zebra rows and horizontal scrolling on mobile.

---

## [2.18.3] - 2026-07-02  ·  _Patch_
**Winning Content: Traffic Trends on Your Dashboard**

### Added
- Winning Content card on the dashboard. Your top 5 posts of the last 30 days with rise/fall indicators, powered by the built-in privacy-first ZeroTrack analytics - no external service, no cookies. Appears automatically once traffic data exists.
- Content Trend report in ZeroTrack. A rising/falling comparison (last 30 days vs the previous 30) at post level; falling posts are labelled as refresh candidates, so you know exactly which articles need attention before rankings slip further.

---

## [2.18.2] - 2026-07-02  ·  _Patch_
**Uniform Row Actions Across All SEO Lists**

### Improved
- List action buttons follow one clean standard. In Heading Fixer, Content SEO, Content Optimization and Orphan Content, row actions (Preview / Fix / Save / Edit) no longer wrap onto multiple lines or mix button styles - they sit in a single compact row with a consistent look; secondary validator shortcuts (Rich Results, Schema) are now subtle links instead of heavy buttons.
- Less noise in the Content SEO list. The redundant content-type label before each slug was removed; pages are marked with a small badge only when relevant.

---

## [2.18.1] - 2026-07-02  ·  _Patch_
**Advanced SEO Panel v2: One Navigation, Auto-Linked Orphans, Brand-Safe Headings**

### Added
- Orphan content fixes itself. The Orphan Content module gained an Auto-Link action: for every post with no inbound internal links, related posts (same category first) are scanned and a natural internal link pointing at the orphan is injected automatically - no manual editing, with the full markup-safety net and at most one new link per source post.
- SEO Health Check is now tabbed. Identity, AdSense, content, files and HTTP checks each get their own tab with issue-count badges - no more scrolling through long card columns.

### Improved
- One navigation, zero duplication. The Advanced SEO panel sidebar is now grouped (Overview, Content, Images, Links, Site) and each optimizer tab is its own module; inside the panel the old duplicate top tab bar is gone, and confusingly-named entries were renamed (Image SEO vs. Featured Images).
- Redirects & 404 opens clean. The module previously rendered the whole Settings page - including its own settings menu - inside the panel; it now opens as a standalone tool.
- Year Updater and Content Optimization follow the design line. Cards, tables and buttons match the rest of the admin; action buttons no longer wrap into circle-shaped blobs, and the Edit button got its missing style.

### Fixed
- Technical terms are no longer "fixed" into broken casing. Heading checks flagged titles like "cPanel Guide" or "iptables and ufw" as lowercase errors, and title-case would mangle them (cPanel → Cpanel). Brand-like words - mixed-case names, terms with digits or dots, and a broad list of lowercase tool names - are now left untouched in both detection and repair; Turkish conjunctions (ve, ile, için…) also stay lowercase in title case, in both languages.

---

## [2.18.0] - 2026-07-02  ·  _Minor_
**Advanced SEO Overhaul: Internal Linking Repaired, Turkish-Aware Matching, New Modules**

### Added
- Turkish-aware internal linking. On Turkish sites the linker now recognizes inflected forms ("e-posta pazarlamasında" matches "E-posta Pazarlama"), and posts' multi-word tags become anchor candidates - noticeably more natural internal links, with the same markup-safety net that reverts anything suspicious.
- Orphan Content module. Lists published posts with no inbound internal links and uncategorized posts, with linking-candidate suggestions from the same category.
- Bulk meta editor. Edit meta title/description inline in the post list with live character counters; scores recompute on save. CSV export is one click away.
- The panel now surfaces SEO Health Check, Redirects & 404 log and the SERP Identity test - previously hidden in Settings.

### Fixed
- Posts that matched no links are no longer excluded from future scans. A "processed, no links" marker made such posts invisible to the incremental scan forever and miscounted the panel statistics; they are now retried as your library grows, and the stats distinguish processed, linked and awaiting posts.
- Internal-linker silence is over. Every skipped, failed or successful on-publish linking attempt is now recorded to a dedicated log, so "why did this post publish without links?" is answerable - a read-only diagnostic page shows settings truth, log distribution and a live dry-run.
- The SEO panel no longer breaks inside its frame. Saving a form could render a second admin shell inside the panel, and edit links trapped you inside the frame; both fixed.
- Turkish content scores are measured correctly. Word counting was not UTF-8 aware, so Turkish posts scored artificially low; generated meta titles also respect your title separator and site name now.
- All SEO tools require administrator rights and use a single heading-hierarchy engine, ending inconsistent results between modules.

---

## [2.17.6] - 2026-07-02  ·  _Patch_
**No More Style Flash on Inner Pages, Analytics Beacon Restored**

### Fixed
- Pages no longer flash unstyled for a split second. The Personal theme async-loaded its full stylesheet while the inline critical CSS did not fully cover any page type; navigation briefly rendered bare. The stylesheet now loads normally - it is same-origin, versioned and immutable-cached, so the change costs nothing after the first visit.
- ZeroTrack page views are recorded again. The tracker posted to a plugin route that 404'd in production; it now uses the standalone /zt-track endpoint that works independently of plugin bootstrap.
- Cloudflare Insights no longer triggers console CSP errors. Its beacon origin was missing from the Content-Security-Policy script allowlist.

---

## [2.17.5] - 2026-07-02  ·  _Patch_
**Zero Validator Errors: noscript Guard & Footer Style Leftovers**

### Fixed
- The font-defer optimizer no longer touches noscript fallbacks. It could wrap the fallback link inside an existing noscript block, producing nested noscript markup and a dead stylesheet for no-JS visitors.
- Personal footer layouts dropped their duplicate legal bar. All eight variants carried a leftover legal-links block and an in-body stylesheet from before the standard bottom bar; links were doubled and the markup failed validation.

---

## [2.17.4] - 2026-07-02  ·  _Patch_
**Three Gaps Caught by the New Live Signal Checks**

### Fixed
- Health theme now emits the WebSite/Organization schema. Its header never called the central schema emitter, so sites on this theme published no structured data - invisible to Google's site-name and rich-result systems.
- Personal theme search pages are noindexed again. The header skipped the robots-meta helper entirely, leaving search results indexable.
- News-theme language attribute reads the correct setting. A legacy key left Turkish sites reporting lang="en".

---

## [2.17.3] - 2026-07-02  ·  _Patch_
**Theme Integrity: Every Theme File Now Ships From One Source**

### Fixed
- Recipe featured images resolve to the correct URL everywhere. A media-path fix that lived on a single install (cards/hero images could 404 when stored without the uploads prefix) is now part of the core Recipes theme.
- Theme copies can no longer silently drift. Previously only ~30 hand-picked theme files were integrity-checked; now every theme template and stylesheet is verified against the canonical source, and deliberately customized installs are tracked explicitly instead of being overwritten.
- Hardened against a class of update crashes. Syncing a theme's function file onto a customized install could remove helpers its templates still call, cutting pages off mid-render. Sync tooling now knows about customized theme sets and never overwrites them.

---

## [2.17.2] - 2026-07-02  ·  _Patch_
**Valid Markup, Correct Language Tags & Faster Font Loading**

### Improved
- Fonts no longer block first paint. Google Fonts and icon stylesheets across all themes now load with the non-blocking preload pattern, improving Core Web Vitals.

### Fixed
- Turkish search pages are no longer indexable. The /arama route escaped the noindex rule that /search already had, leaving thin search results crawlable - a "low value content" risk for ad-network review.
- Removed the hidden duplicate H1 from homepages. An old experiment injected an invisible site-name heading on every homepage, producing two H1 elements on themes that render their own. Each page now has a single, visible heading.
- Article pages no longer break on customized Entertainment installs. A sidebar helper call could crash mid-page on sites with a customized theme copy, cutting the page off before the footer. The sidebar now degrades gracefully.
- Markup validates cleanly. Headings inside inline wrappers, a mis-scoped ARIA label and the footer bar's in-body stylesheet (now emitted in the head) were the last W3C validator errors.
- Language attribute now follows your site language. Five themes hard-coded lang="en"; Turkish sites reported the wrong language to browsers and crawlers.

---

## [2.17.1] - 2026-07-02  ·  _Patch_
**Your Site Name Now Reaches Google Exactly As You Typed It**

### Fixed
- Google could show your domain instead of your site name in search results. The system auto-generated a spaceless copy of your site name as a schema alternate name, and a Turkish-character comparison bug let this domain-lookalike value slip into the page. Google's site-name algorithm could then fold your brand into the bare domain. The auto-generated alternate name is gone, the comparison now transliterates Turkish characters correctly, and existing installs clean up the stray value automatically - the Site Name setting is now the single source of truth, emitted verbatim.
- Removed weaker duplicate schema emitters from five themes. Personal, Trends, Recipes, News and Lifestyle carried their own WebSite/OpenGraph generators missing fields Google uses for site-name selection; all themes now use the central, complete emitter.
- Admin SEO preview now matches the real page output. The preview showed a different homepage title pattern than what the site actually emitted.

---

## [2.17.0] - 2026-07-02  ·  _Minor_
**Content Rendering, Performance & AdSense-Ready Theme Pass**

### Improved
- Faster pages with responsive images. Article cards and thumbnails now load an appropriately sized image variant instead of the full-resolution original, cutting page weight significantly.
- Navigation and footers are data-driven. Menus, category bars and footer links now come from your real categories, so a fresh site never shows dead example links - better for visitors and for ad-network review.
- Dark mode stays correct with custom colors. Setting brand colors no longer overrides the dark theme; dark mode renders reliably regardless of customization.
- Cleaner article intros. The first paragraph is auto-capitalized at publish, so content never starts lowercase.

### Fixed
- Markdown headings no longer leak as raw “###” text. Content that mixed HTML with Markdown could print literal “### Heading” or merge a heading and its first paragraph into one oversized block. Headings are now correctly separated and rendered, both at publish time and on render - across every theme.
- Queued articles that silently failed to publish now go out reliably. A session-cookie error during manual publishing could leave items stuck as “failed”. The underlying call is now guarded, so publishing completes instead of aborting mid-way.
- Removed placeholder/demo content from themes. Sample authors, demo article bodies, fabricated statistics and dead example links could appear on real pages; these are gone, so only your real content is shown.
- Legal links now appear in the Personal theme footer. The standard bottom bar (copyright · legal links · credit) was missing from all Personal footer layouts, so privacy/terms pages existed but were unreachable from the footer. Every footer variant now renders the shared bottom bar.
- Theme stylesheets update reliably after an upgrade. Tech, Entertainment and Pets linked their CSS without a version stamp, so browsers could keep serving a cached stylesheet indefinitely; the link is now stamped per file change.

---

## [2.16.37] - 2026-06-23  ·  _Patch_
**No More Dead-End Update Banner on Centrally Managed Sites**

### Fixed
- The “Update available / Update Now” banner no longer appears on centrally managed sites. On these installations self-update is disabled and new versions are delivered by operator deployment, so the banner, the header update icon and the sidebar update badge were a dead end - clicking “Update Now” did nothing. They are now hidden whenever the install is centrally managed, matching the System Updates page which already showed “Central deployment ready”.

---

## [2.16.36] - 2026-06-23  ·  _Patch_
**Professional Single-Bar Footer & Permanent CSS Cache Fix**

### Improved
- The footer bottom is now a single clean bar - copyright, legal links and the credit line share one row instead of a separate, duplicated legal strip below the copyright. Legal links used to render twice (in the footer columns and again in an injected bar); the redundant strip is removed across all themes.

### Fixed
- Theme CSS no longer serves a stale cached copy after an update - the stylesheet is cache-busted by its file modification time, so visitors get the current styles without a hard refresh.

---

## [2.16.35] - 2026-06-17  ·  _Patch_
**Canonical Cleanup: /page Redirects, Alias Consolidation & AdSense Readiness**

### Improved
- robots.txt is now AdSense- and Google-safe - the Googlebot group mirrors the base disallow rules (a crawler obeys only its most-specific group, so admin/api paths were previously left crawlable), and the AdSense crawler `Mediapartners-Google` is now explicitly allowed.
- The site now serves a valid `ads.txt` declaring the authorised AdSense publisher, resolving the “authorised sellers” warning that appears when the ad code is present but ads.txt is missing.

### Fixed
- The duplicate `/page/{slug}` URL now 301-redirects to the clean `/{slug}` and is no longer emitted in the sitemap - previously every static page was reachable at two URLs (a soft-duplicate that dilutes ranking signals and trips content-quality audits). The clean slug is now the single canonical address.
- Legal, about and contact aliases consolidate onto one canonical URL with a 301 - language and spelling variants (e.g. `/privacy`, `/privacy-policy`, `/gizlilik`) used to each return 200 with their own canonical, signalling duplicate pages. They now redirect to the page’s real address and the canonical tag matches the redirect target.
- About/Contact pages that have no content now return 404 instead of an empty soft-200 - an alias with no template and no published page no longer renders a blank page whose canonical pointed at the homepage.

---

## [2.16.34] - 2026-06-16  ·  _Patch_
**Image SEO: In-Content Images in Schema & Sitemap**

### Improved
- Article structured data now lists every image, not just the featured one - the Article/BlogPosting `image` property is now an array of ImageObjects covering the featured image plus the images embedded in the article body, each resolved with width, height and caption from the media library. This gives the in-content images a real shot at ranking in Google Images.
- The image sitemap now includes in-content images - previously only the featured (and gallery) image of each post was submitted; the images inside the article body are now listed too, so Google can discover and index them.
- Fixed a silent bug where the featured image carried no dimensions in structured data - the media lookup queried a non-existent column, so width/height/caption were always dropped. Image objects now include their real dimensions.

---

## [2.16.33] - 2026-06-11  ·  _Patch_
**SEO: Archive Canonicals, Unique Titles & Schema Fixes**

### Improved
- The homepage FAQ is now eligible for rich results - FAQPage structured data is emitted from the marketing site’s FAQ section.

### Fixed
- Category, tag and author pages now point their canonical to themselves - in the travel theme these archive pages were inheriting the homepage’s canonical, title and description, which told search engines they were duplicates of the home page and effectively dropped them from the index. They now emit their own canonical URL, a unique title and description, and correct rel=prev/next for pagination.
- Every page now has a unique title and meta description - the recipes and finance themes were falling back to the site name on all pages (and recipes single posts had no meta description at all). Titles and descriptions now come from the page’s own content.
- The finance theme showed a hard-coded “FinancePro” heading regardless of the site’s real name, and rendered a second H1 on article pages - both fixed (real site name, single H1 per page). The news theme’s duplicate H1 was also resolved.
- News article structured data is now generated by the central engine - replacing an older version that referenced a missing logo file and could emit an invalid date, so news articles now carry correct Article/NewsArticle schema with the configured logo.

---

## [2.16.32] - 2026-06-11  ·  _Patch_
**PageSpeed: Responsive Images, Accessibility & Security Headers**

### Improved
- Images now download at the size they are displayed - the responsive image engine was emitting wrong width descriptors, so browsers fetched the 1600px version into ~800px slots. Descriptors now match the real variants (800/1600) and the size hint reflects the actual layout, cutting roughly 500 KiB from a typical page. Tip-card and recipe-card covers, which shipped a single full-size source, now serve responsive variants; continent illustrations were resized to their display size and the footer logo serves AVIF/WebP.
- Accessibility fixes across the travel theme and marketing site - section labels, hero chips and the newsletter button use an accent that meets WCAG AA contrast; decorative continent images no longer repeat adjacent link text; tip “Read” links carry the article title for screen readers; footer headings follow proper heading order.
- Smoother homepage animation - the step progress bar animates with a compositor-friendly transform instead of width, and the FAQ accordion no longer triggers a forced reflow on open.

### Security
- Content-Security-Policy now declares `script-src` and a Cross-Origin-Opener-Policy header is sent - script sources are restricted to the site itself plus the required Google advertising, analytics and font origins, closing the “missing script-src / COOP” findings without affecting ads.

---

## [2.16.31] - 2026-06-11  ·  _Patch_
**Security Hardening from a Full Code Audit**

### Security
- Hardened the content scheduler's status filter - it now uses a strict allow-list and a parameterized query.
- The post listing helper now enforces a column allow-list - sort field, direction and limits are validated and type-cast before they touch the query.
- The automation webhook secret falls back to an installation-unique key - when no webhook secret is configured it is now derived from the per-install security key instead of a guessable time-based value.

---

## [2.16.30] - 2026-06-11  ·  _Minor_
**Publisher Catalog & Backlink Opportunities, Verified for 2026**

### Improved
- The Backlink Opportunities module now lists real, verified programs - every niche grew from a couple of search shortcuts to 10-19 named opportunities checked live in 2026: Source of Sources and the relaunched free HARO, unlinked-mention reclamation, Lonely Planet Correspondents, BoardingArea, Matador Creators, foodgawker, mindbodygreen, the Plutus Awards, CryptoPanic, BlogPaws, Google/Bing/Apple business listings and more - each with priority, effort, and a concrete first step.
- The News Publishers catalog was re-verified for 2026 - Apple News (ANF, four countries), Flipboard (program closed; magazine + bookmarklet path documented), SmartNews and NewsBreak requirements updated; Bundle and SQUID added as open application channels; Pocket and Yandex Dzen removed.

---

## [2.16.29] - 2026-06-11  ·  _Minor_
**Brand Consistency, robots.txt Compliance & Full Turkish Admin**

### Improved
- The Turkish admin is now fully Turkish - dozens of hardcoded English labels were localized across the post editor (Recipe/LocalBusiness schema fields), backups schedule, comment replies, duplicate finder, media upload, banner manager, theme customizer, user profiles and the traffic plugin menu (now "Hızlı İndeksleme", "Anında Bildirim", "RSS Beslemesi", "Backlink Fırsatları", "Tarayıcı Bildirimi"). The English admin remains fully English.

### Fixed
- robots.txt now passes Bing validation - the non-standard `Host:` directive (a legacy Yandex extension that Bing flags as an error) was removed from the generated robots.txt on every site.
- The brand reads "jekcms" everywhere - a repo-wide sweep replaced every wrong-case variant across emails, feeds, installer screens, API docs, theme metadata, user-agent strings and comments. License-key format and code identifiers are untouched, so nothing breaks.

---

## [2.16.28] - 2026-06-11  ·  _Patch_
**Proper-Noun Anchors in Internal Linking**

### Improved
- Auto internal linking now recognises single-word proper nouns - place, brand and topic names such as a city or a dish (capitalised, 5+ letters) can now become link anchors, not just multi-word phrases. Lowercase generic words stay excluded, so the links remain relevant. This noticeably improves internal linking on niche sites (travel, food, local guides) where titles are often a single proper noun.

### Fixed
- Fixed the content-import wizard showing the "External authority links" label in English on a Turkish admin (it now follows the admin UI language).

---

## [2.16.27] - 2026-06-11  ·  _Minor_
**Smarter Internal Linking & E-E-A-T Outbound Links**

### Added
- External authority links in the content generator - the content-queue import wizard can now request a set number (0–5) of in-content outbound links to high-authority, non-competitor sources. When enabled, the AI prompt weaves them naturally into the body on descriptive anchors (never a "Sources" list), strengthening E-E-A-T.

### Improved
- Auto internal linking now waits for a real library - on a brand-new site there is nothing useful to link to, so auto-linking stays dormant until a configurable minimum number of published posts exists. The Auto Linker screen explains the threshold and shows current progress. As before, only published posts are link targets - queued/scheduled content is never linked.

---

## [2.16.26] - 2026-06-11  ·  _Patch_
**Pinterest Production Setup Instructions**

### Improved
- Clearer Pinterest go-live instructions - after Pinterest grants Standard access, the setup guide now tells you to remove the existing connection and connect again in Production mode, instead of using plain Reconnect (which can silently stay in Sandbox).

---

## [2.16.25] - 2026-06-10  ·  _Patch_
**Admin Customer Detail Fix**

### Fixed
- The customer detail screen in the admin panel opens reliably again - orders, licenses, invoices, support tickets and internal notes loaded with queries that did not match the production database, so the page returned a server error. Every section now reads the live schema correctly, and the customer create/edit forms save address details to the right fields.

---

## [2.16.24] - 2026-06-10  ·  _Patch_
**Clearer Product Positioning Copy**

### Improved
- jekcms is now described the same way everywhere - a next-gen smart CMS that installs on any PHP + MySQL hosting. The vague "self-hosted" label (which could read as if hosting were included) and the inaccurate "plugin-free" label were removed from the homepage, the WordPress-alternative page, site metadata and structured data.

---

## [2.16.23] - 2026-06-10  ·  _Patch_
**Category Archive Filter Fix**

### Fixed
- Category pages now show only their own posts - on themes that query archives by category ID, the post list ignored the category filter and showed every published post. The core query layer now accepts both category ID and slug, so every category archive lists exactly the posts that belong to it.

---

## [2.16.22] - 2026-06-10  ·  _Minor_
**Invoicing, Customer Portal Language & Support System**

### Added
- Real PDF invoices - admins can now generate an invoice for any order and email it to the customer, and customers can download a proper PDF from their portal. Invoices render with full Turkish characters and work on any shared host (no server extensions required).
- Turkish-law VAT handling - domestic sales carry 20% VAT (KDV); sales to customers outside Turkey are treated as a VAT-exempt service export and the exemption note is printed on the invoice automatically.
- Company billing settings - a new admin screen for your seller details (company title, tax office, tax number, address, IBAN) that appear on every generated invoice.
- Billing profile for customers - buyers can now enter their tax number, address and country so their invoices are complete and the correct VAT rule is applied.

### Improved
- Customer portal fully bilingual - every page of the customer portal (orders, licenses, invoices, support, profile, sign-in/up) now follows the selected language, so Turkish users no longer see stray English labels.

### Fixed
- Support tickets hardened - fixed an issue where a second ticket from a customer could fail, added missing attachment storage, corrected priority handling, and customers now get an email when staff reply (and staff get one on new tickets).
- Portal pages that referenced old data fields now load correctly - order detail, new-ticket and invoice pages were updated to the live data model.
- Two admin tools gained CSRF protection and several blog/theme pages had social-share image and metadata issues corrected for better SEO.

---

## [2.16.21] - 2026-06-09  ·  _Minor_
**Automatic Internal Links on Publish**

### Added
- New posts get internal links automatically when published - the moment a post goes live (manual publish, scheduled date, or content queue), 3-5 contextual links to your existing published posts are added inside it, so you no longer have to run the linker site by site. Only published posts are used as link targets; queued or scheduled items are never linked.

---

## [2.16.20] - 2026-06-06  ·  _Minor_
**Security Hardening Pass: Payment, CSRF, Uploads, SSRF, API**

### Fixed
- Marketing homepage hardening guard aligned - the direct-access guard in the constants file only accepted one context flag, while the marketing site and update-server bootstrap use different ones; the guard now matches the loader so the public site renders normally
- Payment webhook is now fail-closed - the iyzico webhook now rejects any unsigned or invalid-signature event (matching the Stripe gateway) before an order can be marked paid
- CSRF enforcement extended to GET admin actions - central CSRF enforcement now also covers authenticated GET action handlers (delete/toggle/activate)
- API input is column-whitelisted - the categories/tags update endpoints now accept only known fields
- SVG uploads disabled - SVG is no longer an allowed upload type; standard image formats are unaffected
- SSRF guards added to server-side fetchers - bulk-import and remote content-image fetching now validate the URL against private/loopback/metadata ranges and no longer follow redirects
- Customer portal forms fixed - the CSRF token field referenced a non-existent method (so it rendered empty); corrected to the proper token, and a status parameter in pagination links is now URL-encoded
- Removed a leftover temporary password-reset utility from the web root

---

## [2.16.19] - 2026-06-06  ·  _Patch_
**In-Article Images Now Match on Items That Already Have a Pinterest Slot**

### Fixed
- Image matching no longer skips the in-article photos when an item only had a Pinterest slot - after a re-import added a Pinterest slot to an item that had no content image plan, the matcher mistook that lone Pinterest slot for a full plan and never built one from the article's headings, so the cover and pin matched but the in-article images (img02, img03…) stayed in temp. The matcher now ignores the Pinterest slot when deciding whether a content plan exists, builds the heading-based plan when needed, and preserves the existing Pinterest slot

---

## [2.16.18] - 2026-06-06  ·  _Minor_
**Re-Importing JSON Now Updates Existing Queue Items (Pinterest + Prompts)**

### Improved
- Re-importing a JSON now enriches items already in the queue instead of skipping them - previously a duplicate (same source id) was skipped entirely, so content imported before a feature existed could never gain it. Now a re-import fills in any empty image prompts from the new file and adds the Pinterest brief (hook, title, description, tags, image prompt) and pin slot - while preserving already-matched image URLs, the schedule, and any manual edits. The import result reports how many items were updated

---

## [2.16.17] - 2026-06-06  ·  _Patch_
**Content Queue Image Column Now Counts the Matched Cover**

### Fixed
- The image-status column no longer shows “—” when the cover is actually matched - items imported without a full image plan store their cover in the `featured_image` column rather than the plan, so the queue list read “no images” even though the cover thumbnail was clearly set (and the image dialog said “1/1 matched”). The column now counts a column-matched cover too, so the list and the dialog agree

---

## [2.16.16] - 2026-06-06  ·  _Minor_
**End-to-End Pinterest Pins: Custom Copy, Per-Category Boards, and Baked Designs**

### Added
- Per-article Pinterest copy now publishes - a pin's title and description come from the imported brief (`_pinterest_title` / `_pinterest_description`) instead of the generic post title and template, so each pin reads the way it was written
- Pins route to the matching board automatically - a pin is posted to the board whose name matches the article's category (with the connected account's default board as fallback), so a multi-topic site keeps its Pinterest boards organized with no manual selection
- Designed-in-full pins are supported - when the image already bakes in its own headline and domain bar, the CMS skips its own stamp (`stamp:false`), so there is never a double bar

### Improved
- The AI content wizard now writes premium pin briefs - when Pinterest is enabled, it produces an editorial brief (short hook, ≤100-char title, ≤500-char keyword-rich caption, tags, the `<slug>-pinterest` filename, and a full split-layout image prompt with the site domain baked in) ready for image generation

---

## [2.16.15] - 2026-06-05  ·  _Minor_
**Hands-Off Pinterest Pins and Bulk Image Matching in the Content Queue**

### Added
- Pinterest pins now match automatically - drop a `<slug>-pinterest.jpg` into the uploads `temp` folder alongside your article images and the queue picks it up on the next “Match Images” run, stamps your site’s domain bar onto it, and attaches it to the post. No more uploading pins one at a time
- Pinterest captions travel with the content - the import schema now carries a pin hook (the headline on the image), a meta description (the caption shown under the pin) and tags, and writes them to the published post so a Pinterest publisher can fill those fields without guesswork
- An image-status column in the queue list - every row shows how many article images are matched (e.g. 2/3) and whether a Pinterest pin is present and matched, at a glance

### Improved
- The content queue list was redesigned - the action buttons (view, images, publish, delete) are now a compact, single-row icon group instead of a stack that overflowed the column, and the new image-status chips are monochrome and uncluttered
- Image matching now shows a real progress bar - a clean progress window reports matched count, percentage and a live log as it processes the temp folder in batches, instead of a number ticking in a button
- Content Studio is now the calm starting point for publishing - the dashboard gathers the publishing calendar, queue health, next action and entry points for AI draft, planned batches and content packs into one compact two-language screen
- Imports are more forgiving - image entries that use `role`/`prompt` instead of `slot`/`image_prompt` are now understood, so content generated by different tools imports correctly without hand-editing the JSON

---

## [2.16.14] - 2026-06-04  ·  _Patch_
**Admin Sessions No Longer Drop After a Few Hours Idle**

### Fixed
- You stay signed in until you actually sign out - even with the session cookie and garbage-collection lifetimes already raised to 30 days, an inactivity check was still destroying the session after ~2 hours of no activity (its threshold constant was undefined, so it fell back to a 2-hour default). The idle limit now matches the 30-day session lifetime, so leaving the dashboard open and coming back hours later keeps you logged in

---

## [2.16.13] - 2026-06-04  ·  _Patch_
**Admin Language Consistency - Plugin Text Now Follows TR/EN**

### Fixed
- The newer plugins no longer leak the wrong language in the admin - Google Console, Traffic & Distribution, and parts of Social Publishing hardcoded their interface text in a single language (mostly Turkish), so it showed Turkish in the English admin (and vice-versa). All of these are now bilingual and follow the admin language setting
- Google Console’s plugin-list description is now bilingual - it was missing from the localized description map and fell back to the Turkish manifest text
- The Two-Factor Authentication card in Settings → Security is now bilingual - its labels, steps, badges and buttons were Turkish-only
- Social Publishing platform help/how-to, cost and warning texts are now bilingual for all platforms - these registry strings rendered in a single language regardless of admin locale

---

## [2.16.12] - 2026-06-04  ·  _Patch_
**Performance (N+1) and Security/SEO/Plugin Hardening**

### Improved
- List pages issue far fewer database queries - loading a post list with relations ran 6 queries per post (author, categories, tags, meta, SEO, comments); a 12-post page hit ~72 queries. It now batches all of them into 6 total via IN() lookups
- Image dimension lookups no longer scan the media table on every render - the per-image width/height query used a leading-wildcard LIKE (full-table scan per image); it now uses exact-path matching plus a per-request cache
- Saving a post no longer wipes the entire object cache - cache invalidation is now targeted to the affected namespaces instead of a global flush
- Faster LCP on article pages - the hero/featured image on travel and health single-post templates now carries fetchpriority="high"

### Fixed
- Client IP detection is now trustworthy for blocking - forwarded headers are accepted only when they carry a public IP, so the address used for IP blocking is reliable
- Redirect Manager blocks dangerous redirect schemes - javascript:/data:/vbscript: targets are refused at emit time
- Admin error messages no longer leak internals - Security Center and Redirect Manager now show a generic message and log the detail
- Cross-domain Sitemap line removed from the shipped robots.txt fallback - robots is served dynamically with the site’s own domain; the static fallback no longer carries a hardcoded foreign domain
- Google Console snippets can no longer double-inject - the head injector is guarded against firing on both head hooks
- Removed the misleading dead Pinterest-template dropdown in Social Publishing settings (it was never read)

---

## [2.16.11] - 2026-06-04  ·  _Patch_
**Deep Audit Fixes - CSRF Enforcement, Cache, SEO & Systems**

### Fixed
- CSRF protection is now enforced centrally across the admin - validation blocks state-changing authenticated requests centrally (clean 419, JSON for AJAX) without affecting public forms or page rendering
- "Clear Cache" buttons work again - they called a method that did not exist and fataled (purging nothing). Added the missing prefix-delete method and hardened the handler
- Sitemap index no longer miscounts pages as posts - the posts-sitemap presence/lastmod now filter on post type, fixing false "empty posts sitemap" and wrong freshness signals
- Update manifest hash guard now fully active - the signed update manifest exposes the core package hash under the field the client checks
- Social Publishing "Hold for approval" no longer silently stops publishing - held items now appear in the queue with one-click Approve / Approve-All / Cancel actions
- Traffic & Distribution now verifies TLS - IndexNow/WebSub/Web-Push calls now enforce certificate verification

---

## [2.16.9] - 2026-06-04  ·  _Patch_
**Security Center Now Matches the Admin Design System**

### Fixed
- The Security Center looked disconnected from the rest of the admin - it shipped its own stylesheet with hardcoded light-mode colors (white cards, grey borders) instead of the admin’s shared design tokens, so it ignored dark mode and its tabs/cards/tables didn’t match the other panels. Every color now uses the admin theme variables, so it adapts to dark/light and looks like one consistent product. Status indicators keep a subtle tinted badge instead of solid blocks, and the brand wordmark was corrected to lowercase

---

## [2.16.8] - 2026-06-04  ·  _Patch_
**Strip Byte-Order Marks From Core Files - Fixes Admin Layout & AJAX**

### Fixed
- Admin pages no longer render with broken styling - several core PHP files (bootstrap, constants, helpers, theme functions) carried an invisible UTF-8 byte-order mark (BOM) before their opening tag. That BOM was emitted before the document’s doctype, which forced browsers into "quirks mode" and broke list/table layouts across the admin. The BOM has been stripped from every PHP file across every installation
- AJAX actions no longer fail with a JSON parse error - the same BOM was prepended to JSON responses (e.g. "Match Images"), so the browser threw `Unexpected token … is not valid JSON`. With the BOM removed, responses are clean JSON again

---

## [2.16.7] - 2026-06-04  ·  _Patch_
**Match Images - Build Article Image Plans From Your Generated Files**

### Fixed
- Bulk image matching now actually imports your files - the media importer used PHP’s upload-only move function, which always fails for files already on the server (e.g. images you place in the uploads/temp folder). A server-side "sideload" path now imports those files correctly, and a valid uploader id is always supplied so the database insert no longer fails outside a browser session
- "Match Images" understands multi-image articles - drop files named `{slug}-img01..04` in the temp folder and the matcher attaches them as the article’s image plan: image 01 becomes the featured image and the rest are placed in the body after the article’s headings. When the article already has a plan, empty slots are filled in order
- Admin thumbnails resolve relative image paths - queue list and calendar previews now prefix the uploads URL for plan images stored as relative paths, so the thumbnail shows instead of a broken image

---

## [2.16.6] - 2026-06-04  ·  _Patch_
**Match Images - In-Memory Matching, Seconds Instead of Minutes**

### Fixed
- "Match Images" now finishes in seconds on large queues - the previous version ran two full-table `LIKE '%slug%'` scans per item and re-normalized every media filename for every item, which on a queue of hundreds against thousands of media files took minutes and hit a server gateway timeout (the generic "server error"). The media library is now normalized once and all items are matched in memory - no per-item database queries, no repeated work

---

## [2.16.5] - 2026-06-04  ·  _Patch_
**Match Images No Longer Times Out on Large Queues**

### Fixed
- "Match Images" no longer fails with a generic server error on large queues - with hundreds of queued items and thousands of media files, the slug-to-media scan could exceed PHP’s execution limit and return a raw 500. It now skips items that already have an image attached through the image-matching flow (so nothing is re-scanned needlessly), and the time limit is raised for the bulk pass
- Queue actions now always return a readable error - any failure in a content-queue action is converted to a proper JSON message instead of a raw 500 page, so the browser shows the real reason rather than a generic "server error"

---

## [2.16.4] - 2026-06-04  ·  _Patch_
**Reliable Manual Publishing - No More "Spinning then Failed"**

### Fixed
- Publishing no longer crashes when a session cannot start - if output had already begun (e.g. a slow image URL emitting a warning), the session layer threw a fatal "headers already sent" error that aborted the publish even though the post itself was fine. The session now degrades gracefully (logs and continues, fail-closed) instead of crashing background work
- A dead or slow featured-image URL can’t freeze the publish anymore - image download now has an 8-second connect and 25-second total cap (was 60s with no connect timeout), the single biggest cause of the publish button spinning for up to a minute. A failed download simply falls back to publishing without that image
- Already-published posts are no longer mislabeled "failed" - if a post was created but a later side-step (cache, session, search-engine ping) errored, the queue now finds the post by slug as well as title and correctly marks it completed
- The optional in-content image localization can no longer abort a publish - the whole step is now isolated; any error there is skipped and the post still goes live

---

## [2.16.3] - 2026-06-04  ·  _Patch_
**Content Queue - Recover Stuck Posts & Fix Missing Thumbnails**

### Fixed
- Scheduled posts can no longer vanish silently - if publishing was interrupted by a fatal error mid-run, the item used to stay frozen in a "processing" state that appeared in no queue tab and was never retried. Publishing now catches every failure type and the auto-publisher reclaims any item stuck longer than 15 minutes, so the backlog clears on the next visit
- Failed and stuck items are now visible and recoverable - a new "Failed" tab surfaces every problem item (failed or processing) with a one-click retry, instead of leaving them invisible while still showing on the calendar
- Featured thumbnails show in the admin again - completed posts whose image was attached through the image-matching flow stored the picture in the rich payload, not the legacy column, so the queue list and calendar showed an empty box even though the live post had the image. The admin now reads the matched image as a fallback
- Calendar hover preview image fixed - the tooltip was building the image path the wrong way around (a local path treated as an external URL and vice-versa), so the preview was always broken. It now uses the same single image resolver as the rest of the queue

---

## [2.16.2] - 2026-06-02  ·  _Patch_
**Security Hardening - Per-Install Unique Keys**

### Improved
- Every installation now generates its own unique security keys - authentication, session and JWT secrets are created with cryptographic randomness on first run and stored outside the distributed package. No two installs share secrets, so a token issued on one site is meaningless on another
- Install-time integrity manifest - the wizard now signs the tamper-detection manifest with the install’s own key at the end of setup, so a fresh installation never shows a false "integrity" warning

---

## [2.16.1] - 2026-06-02  ·  _Patch_
**Migration Polish - Author Links Show Everywhere, Bulletproof .htaccess**

### Improved
- The installer now guarantees jekcms’ own .htaccess is used - on most WordPress sites the .htaccess is stuffed with SEO/sitemap-plugin rewrite rules that can break clean URLs. The installer detects whether jekcms’ signature is present; if not, it backs the old file up to `.htaccess.wp-backup` and writes the canonical jekcms .htaccess (read straight from the package, so no drift). Routing is correct even if the host locked the file or the archive lacked it

### Fixed
- Migrated author social links now actually appear - several themes (Personal, Trends, Lifestyle, Pets, Finance) were reading the old column names and silently showed nothing. They now read the real `social_x / social_facebook / social_instagram / social_linkedin / website` fields, so the profiles imported in 2.16.0 are visible on author and article pages

---

## [2.16.0] - 2026-06-02  ·  _Minor_
**WordPress Migration - Richer, Safer, Cleaner Imports**

### Added
- Author profiles now come over in full - biography, website, social links (X, Facebook, Instagram, YouTube, Pinterest, LinkedIn) and a Gravatar-based avatar, instead of just the name. Existing authors are enriched only where fields are empty (never overwritten)

### Improved
- Re-running a migration no longer creates duplicates - posts already imported (matched by their original slug) are skipped, so an interrupted migration can be safely resumed
- Empty categories are cleaned up - WordPress’ default "Uncategorized" and any category with no posts are removed after import, so your category list stays meaningful
- A clear warning before deleting old files - if you migrated without downloading images (so your content still points at the old site), the cleanup step now warns that deleting the old files would break those images

---

## [2.15.1] - 2026-06-01  ·  _Patch_
**Installer Renamed to jekcms-install.php (avoids WordPress clash)**

### Improved
- The setup file is now `jekcms-install.php` instead of the generic `install.php`. A leftover WordPress `install.php` on the server can no longer be confused with - or shadow - the jekcms installer. All "not installed yet" redirects and robots rules were updated to match

---

## [2.15.0] - 2026-06-01  ·  _Minor_
**Setup Wizard - Clean WordPress Switchover (Safe Cleanup + Logo)**

### Added
- The wizard now finishes a WordPress migration cleanly - after importing your content, a Cleanup step lists exactly which old WordPress files will be removed and asks you to confirm (with a clear "this cannot be undone" warning). It then deletes them with a live progress bar, and optionally drops the old WordPress database too
- Safe by design - only genuine WordPress files are removed (a strict allow-list: `wp-admin`, `wp-includes`, `wp-content`, `wp-*.php`, `xmlrpc.php`…). jekcms’ own files are never touched - even where names overlap (e.g. license/readme). The wizard also refuses to drop jekcms’ own database
- Logo support - your site logo is pulled automatically from WordPress when migrating, or you can upload one (PNG/SVG/JPG/WebP). For a fresh install, just upload your logo. It’s saved to your site settings

---

## [2.14.3] - 2026-06-01  ·  _Patch_
**Setup Wizard - English & Turkish, English by Default**

### Added
- The setup wizard now speaks English and Turkish, defaulting to English. A language toggle (EN/TR) sits next to the theme switch in the top bar, and your choice is remembered. Every label, hint, button, alert and progress message is fully translated

---

## [2.14.2] - 2026-06-01  ·  _Patch_
**Setup Wizard - A Polished, Modern First Impression**

### Improved
- The setup wizard was redesigned from the ground up - a glassy, animated interface with a numbered progress tracker, the jekcms wordmark logo, soft animated background auras, smooth card transitions and a live progress bar. It now supports both dark and light themes with a one-tap toggle (your choice is remembered)
- The database step is much clearer - it now explicitly states that this is a new, empty database for jekcms, with a prominent note for WordPress users that it is not their existing WordPress database (that comes in the next step). No more mixing them up

---

## [2.14.1] - 2026-06-01  ·  _Patch_
**Setup Wizard - WordPress Migration Verified End-to-End**

### Fixed
- The WordPress import step now connects to the correct database. Three real-world bugs found during a live migration test (a 114-post WordPress site) were fixed: the framework is loaded in global scope so the site's configuration is read correctly, database seeding no longer collides with open result cursors, and AJAX responses are now always clean JSON (no stray warnings)

---

## [2.14.0] - 2026-06-01  ·  _Minor_
**New Setup Wizard - Install Fresh or Migrate From WordPress in Minutes**

### Added
- A modern, guided installer (install.php) - drop it next to the jekcms archive in your site root, open it in a browser, and it walks you through everything: a system requirements check, database connection (with step-by-step phpMyAdmin guidance and auto-create if the database is missing), site details, theme choice and admin account. It then unpacks the files, builds the database, applies your settings automatically, and cleans itself up afterwards
- WordPress migration built into the wizard - choose "Migrate from WordPress", enter your WordPress database details, and the installer previews how many posts, pages, categories and comments it found, pre-fills your site name and tagline from WordPress, then imports content, downloads & converts images to AVIF, and brings over approved comments. At the end it checks for leftover WordPress files and warns you to remove them to avoid conflicts
- Finishes with clear next steps - two cards to open the Admin Panel or view your site, with your details already filled in

---

## [2.13.9] - 2026-05-31  ·  _Patch_
**Account & License Security Hardening**

### Fixed
- License site-limit race condition closed - registering domains for a license is now serialized (row-locked), so two simultaneous requests can no longer slip past your plan's site limit
- Logout now fully ends the session - the session is destroyed and its cookie cleared (previously only the user id was removed), removing a session-fixation surface

---

## [2.13.8] - 2026-05-31  ·  _Patch_
**Reliability Audit - Newsletter Cron, Scheduled-Posts Link & Contact Inbox Fixed**

### Improved
- Trimmed remaining developer-oriented notes across the admin (technical jargon, internal details) down to plain, end-user labels

### Fixed
- Newsletter sending cron was broken across all sites (a comment line accidentally ended early and broke the file). Scheduled campaigns now send again
- Scheduled-posts link in the top bar led nowhere - it now opens the scheduled posts list correctly
- Contact-form inbox could load the wrong site's configuration (a hard-coded path) - now resolved per-site

---

## [2.13.7] - 2026-05-31  ·  _Patch_
**Google Console - One Clear "Scan" Button**

### Improved
- Index Coverage now has a single Scan button (auto-completes the whole site; becomes Re-scan when done) instead of three overlapping controls. Each card carries one short line explaining what it does

---

## [2.13.6] - 2026-05-31  ·  _Patch_
**Google Console - Cleaner, Less Cluttered Copy**

### Improved
- Trimmed long explanatory notes in the Google Console panel down to short, action-focused labels - less clutter, faster to scan

---

## [2.13.5] - 2026-05-31  ·  _Minor_
**Google Console - Cleaner Search Console Flow + Responsible Bulk Indexing**

### Added
- Bulk "Submit to Index" - notify Google about your not-indexed pages in one click. Built responsibly: a daily cap (well under quota), the same URL is never re-sent within 14 days, and only genuinely not-indexed pages qualify (404 / noindex / redirects are skipped). A clear notice explains that Google officially supports the Indexing API only for job-posting / livestream pages

### Improved
- Search Console tab decluttered - the redundant single-URL inspector was removed (Index Coverage already shows every URL's status). One clear flow: coverage summary → problem list → indexing actions
- Auto-scan reliability fixed - coverage now scans in short, fast batches with automatic retry, so it no longer trips the "connection error" on stricter hosts

---

## [2.13.4] - 2026-05-31  ·  _Patch_
**Google Console - One-Click Auto Scan for Index Coverage**

### Improved
- Index Coverage now scans automatically - one "Auto scan" click runs the whole site in the background, batch by batch, with a live X/Y checked… progress counter, instead of clicking "Next batch" a dozen times. Google's URL Inspection API is rate-limited and ~one URL takes a few seconds, so the panel paces itself and resumes until every URL is checked
- Resilient & cached - each batch is time-guarded so it never hangs the page, results are cached 24h, and a single-batch manual button plus Reset remain for fine control

---

## [2.13.3] - 2026-05-31  ·  _Patch_
**Google Console - Pick Your Analytics Property From a List (No More ID Typing)**

### Improved
- GA4 is now a dropdown, not a number to copy - Settings → Auto-discovery lists the Analytics accounts and properties your Google account can access, so you just pick yours instead of hunting for the numeric Property ID. Matches the existing one-click selection for Search Console site and AdSense account. Manual entry stays as a fallback
- Index Coverage is clearer before scanning - instead of a confusing row of zeros, the card now shows a clear "ready to scan" prompt, and explains that its totals won't exactly match Search Console's "Page indexing" numbers (Google also counts category/tag/system and old URLs; the panel checks your published content)

---

## [2.13.2] - 2026-05-31  ·  _Minor_
**Google Console - See Which Pages Google Isn't Indexing**

### Added
- Index Coverage in the Search Console tab - a new card scans your site's URLs and groups them by Google's indexing status: Indexed, Not indexed (crawled/discovered but not added, unknown to Google) and Error (404, server error, blocked by robots). You finally see your indexing problems in one list instead of checking URLs one by one
- Quota-friendly, incremental scan - built on Google's URL Inspection API (the only API that exposes per-URL index status). Each click inspects ~10 URLs, results are cached 24h, and a wall-clock guard keeps it responsive - large sites finish in a few clicks. Problem URLs link straight to Submit to Index

---

## [2.13.1] - 2026-05-31  ·  _Patch_
**Google Console UI - Now Fully Native to Your Admin Theme**

### Improved
- The Google Console panel was rebuilt on the admin design system - it now follows your dark/light theme, uses the same cards, pill buttons, segmented date controls and typography as the rest of the admin instead of a separate light-only look. A more professional, cohesive dashboard
- Cleaner data presentation - connection status shown as a clear pill badge, neutral monochrome trend charts (no decorative color noise), refined KPI cards, tables and diagnostics that read at a glance

---

## [2.13.0] - 2026-05-31  ·  _Minor_
**Google Console Now Ships With Every Theme**

### Added
- The Google Console plugin is now bundled with every jekcms theme - Search Console performance, GA4 traffic, AdSense earnings and frontend GA4/GTM/AdSense snippet injection in one panel, behind a single Google sign-in. Previously available on one theme, now on all of them
- One-click connect, encrypted tokens - OAuth refresh/access tokens are stored encrypted; the connection survives even if your admin session drops mid-flow (server-side one-time state, 10-min window)

---

## [2.12.0] - 2026-05-31  ·  _Minor_
**One Universal Key, Multiple Sites - Manage Domains From Your Dashboard**

### Added
- Site management in your account - one license = one key + N site slots. Register each site's domain (e.g. `siteadi.com`) under My Licenses, up to your plan's limit. Adding a site beyond the limit is blocked
- Strict activation - a site only activates if its domain is pre-registered for that license; an unregistered domain is rejected with a clear message. You control exactly which sites use your license
- Upgrade path - move to a higher plan for more sites; your key stays the same

---

## [2.11.0] - 2026-05-30  ·  _Minor_
**Simpler Pricing - Same Everything, Only Site Count Differs**

### Improved
- Every plan now includes the exact same features and support - all 14+ themes, all SEO & automation tools, priority support, lifetime updates. The only difference between plans is how many sites you can run
- Clear tiers: Personal $29 / 1 site · Standard $79 / 3 · Professional $149 / 10 · Unlimited $349 / ∞. The confusing dual "Agency $299 / Enterprise $599" tiers were replaced by one Unlimited plan

### Fixed
- Pricing data was inconsistent across the site, checkout and license server (Agency was 50 domains in one place, unlimited in another, $299 vs $599). Now a single consistent model end-to-end

---

## [2.10.0] - 2026-05-29  ·  _Minor_
**New Plugin: Google Console (Analytics + Search Console + AdSense)**

### Added
- Google Console plugin - Search Console (clicks, impressions, queries, URL inspection and one-click index submission), Analytics GA4 (traffic and channels) and AdSense (earnings) on one screen, through a single Google sign-in
- Tag insertion - GA4, Tag Manager and AdSense tags are placed on your site from the panel, with no theme file to edit
- Built to keep running - access tokens are stored encrypted, responses are cached so you do not burn through Google's quotas, each API reports its own status, and an expired connection says "reconnect" instead of failing quietly

---

## [2.9.0] - 2026-05-29  ·  _Minor_
**Infrastructure Hardening - Security, Performance & SEO**

### Improved
- Faster page loads - plugin scan cached per request, composite DB indexes, and N+1 query batching on list pages. SEO: correct archive titles, paginated-page noindex, dynamic html lang

### Fixed
- Analytics plugin (ZeroTrack) and Smart Backup now create their database tables on first use, fixing a 404/500 on fresh installs

### Security
- Payment webhooks now fail closed (Stripe + iyzico): an order is marked paid only on a valid signed webhook, and the paid amount is verified against the order total
- Admin payment/customer/order pages now require admin role; maintenance scripts locked to CLI; session cookie set to `SameSite=Lax` (fixes being logged out when returning from external links)

---

## [2.8.3] - 2026-05-28  ·  _Patch_
**Hero Trimmed to a Hook + Features Grid Expanded**

### Improved
- Hero copy trimmed to a hook - the 8-vendor laundry list ("Analytics (Plausible). SEO schema (Rank Math)...") was too long. Replaced with a sharp hook: "Not plugins. Core." + a single subtitle quantifying the savings (20+ features, ~$624/yr). Same message, half the words, double the impact
- Features grid expanded from 14 to 20 cards - added 6 cards for built-in capabilities that were previously hidden: Social Publisher (Buffer/Hootsuite - 18+ networks auto-publish), Instant Indexer (IndexMeNow - IndexNow + WebSub + Web Push), Newsletter (Mailchimp - campaigns + subscribers + digest), AI Image Generator (Canva - Gemini-driven post covers), AI Bulk Publisher (ContentBot - n8n + bulk queue), and they collectively replace another ~$390/yr in subscriptions

---

## [2.8.2] - 2026-05-28  ·  _Patch_
**Hero Copy Forced from Code - DB Override Bypass**

### Fixed
- Hero subtitle was empty on production - load_marketing_translations() pulls hero_subtitle from the marketing_translations table when present, which still held a stale pre-v2.8.1 entry on production (the 8-vendor copy never displayed). Fix: after merging defaults+DB layers, header.php now force-overrides hero_title and hero_subtitle from the code defaults. Marketing-investment copy is a release-time concern, not a CMS admin concern

---

## [2.8.1] - 2026-05-28  ·  _Patch_
**A Homepage That Names What jekcms Replaces**

### Improved
- The homepage says what you actually get - instead of an abstract feature list, it names the tools jekcms replaces (analytics, SEO, backup, security, two-factor login, redirects, image optimisation, caching) so you can compare against what you pay for today.

---

## [2.8.0] - 2026-05-28  ·  _Minor_
**Performance Suite - Redirect Manager + Image Studio + Critical CSS, Built-In**

### Added
- Redirect Manager (NEW) - a panel screen where you add, edit and delete 301, 302, 307, 308 and 410 redirects. The lookup runs before the page is built, so a redirect costs no extra page load. Each rule shows a hit counter and the date it was last used, so you can see which old addresses people still open.
- 404 logger + Orphan 404s tab - every 404 hit is logged with referrer + UA. The admin sees URLs with 3+ hits in the last 30 days and can create a 301 with one click + a target URL field. Solving SEO recovery becomes a feed scroll
- 404 records stay clean - the log table repairs itself on first use, and panel, API and analytics requests are skipped so your own traffic never shows up as a broken link.
- Image Studio - the media optimisation screen now covers what a paid image plugin does: convert your whole library in batches, generate responsive sizes from 320 to 1920 pixels, produce tall Pinterest images and stamp your domain as a watermark.
- Critical CSS Studio - the performance tools now have their own screen: inline the styles the first screen needs, defer the rest of the JavaScript, add preload hints and read the Core Web Vitals suggestions in one place.
- Three new feature cards - Redirect Manager, Image Studio and Critical CSS Studio join the feature list on the website.

---

## [2.7.1] - 2026-05-28  ·  _Patch_
**TOTP 2FA - Surfaced + Coverage Tracker in Security Center**

### Added
- Security Center → 2FA Status tab - lists all admin/editor/author users, their 2FA enabled state (ENABLED / NOT ENABLED pill), role, last-login timestamp. "Enable Now" button for the current user (jumps to Settings). For other users: instruction that they must enable from their own profile (TOTP is a personal credential)
- 5th KPI card: 2FA Coverage - percentage of admin/editor/author users with TOTP enabled. Color codes: green ≥80%, neutral 40-80%, red <40%. Sub-label shows raw count (e.g. "3 / 5 users")
- About TOTP card - documents the setup flow (Settings → Two-Factor Authentication → Initialize → scan QR → confirm), login flow, recovery path (DB-level unlock if authenticator is lost). Explicitly positions jekcms's TOTP as a replacement for WP 2FA + Wordfence Login Security (~$50/yr combined)
- features.php 11th card: TOTP 2FA - RFC 6238, Google Authenticator/Authy/1Password compatible

---

## [2.7.0] - 2026-05-28  ·  _Minor_
**Security Center - WAF Dashboard + File Integrity Monitor, Built-In**

### Added
- Security Center admin page - a single tabbed dashboard for WAF/login attempts, security events, and file integrity. It surfaces protections that were already running silently - attack detection, the login-attempt log and the file integrity check - so you can watch attempts as they happen. Replaces Wordfence Premium ($119/yr)
- WAF tab - recent login attempts (last 30), top attackers by failed-login count (last 7d), blocked IPs table with manual block/unblock, one-click "Block this attacker" from the top-attackers list. KPIs at the top: failed logins (24h), unique IPs (7d), blocked count, FIM status
- Security Events tab - parses `logs/security.log` - where blocked injection, cross-site scripting and path-traversal attempts are recorded - and shows a timeline with the address, the message and the context. The 30 most recent events are listed.
- File Integrity tab - shows the install fingerprint, a verified-or-changed status pill, the last tamper report and a "Scan now" button that re-checks every core file. A short card tells you what to do if something has changed.
- Self-healing blocked_ips table - created automatically on first visit to the page. Idempotent: ON DUPLICATE KEY UPDATE preserves existing blocks. CSRF-protected admin operations throughout
- Sidebar link - new "Security Center" entry directly below Backups in the admin nav. Shield icon. Standard active-state highlighting

---

## [2.6.0] - 2026-05-28  ·  _Minor_
**Smart Backup - Scheduled Daily Backups, Built-In**

### Added
- Smart Backup scheduled cron - turn on daily auto-backups in the admin (Backups → Smart Backup Schedule card). Pick the hour (default 03:00, low-traffic window). Cron runs `BackupManager::scheduledRun()` which is idempotent (one backup per day, even if cron fires multiple times). Replaces UpdraftPlus Premium ($70/yr)
- Retention policy - configurable 7-365 days. Auto-backups older than the cutoff are deleted automatically after the daily run. Manual backups are never auto-deleted. Storage stays bounded
- Pure-PHP backups - no `mysqldump` dependency (Hostinger and shared hosts often disable it). Streaming row-by-row dump handles large post tables without exhausting memory. Output is a single ZIP with `db.sql` + `uploads/` + `manifest.json`
- External sync hint - the schedule card documents the recommended `rclone` pattern for syncing the `backups/` folder to S3, Google Drive, or Dropbox. Native cloud SDK support is on the v2.6.x roadmap

---

## [2.5.0] - 2026-05-28  ·  _Minor_
**Schema Studio - 13 Schema.org Types, Built-In**

### Added
- Schema Studio plugin family - 13 Schema.org types, all driven from the post editor with form-based UI. The full set: Article, BlogPosting, NewsArticle, TechArticle, ScholarlyArticle, Report, FAQPage, HowTo, Product, Event, Review, Course, Recipe (new), and LocalBusiness (new). Replaces Rank Math Pro's schema-builder module ($59/yr) - no subscription, no add-ons
- Recipe schema - food bloggers can now ship Google Rich Recipe cards: prep/cook/total time (ISO 8601), yield, category, cuisine, calories, ingredient list, step-by-step instructions, aggregate rating. Drives 30-40% CTR uplift on recipe-intent queries
- LocalBusiness schema - drives Google Maps + local-pack ranking. 18 business subtypes (Restaurant, Store, MedicalBusiness, Dentist, BeautySalon, TravelAgency, …). Full PostalAddress + GeoCoordinates + opening hours + price range + aggregate rating
- CSV-style data entry - ingredients, instructions and opening-hours all accept one item per line in a textarea. No fragile JavaScript arrays, no clicking +/- buttons; copy-paste works directly from your notes
- Schema preview + Google Rich Results Test link - the editor shows the live JSON-LD payload AND a one-click handoff to Google's validator. Zero guesswork

---

## [2.4.0] - 2026-05-28  ·  _Minor_
**ZeroTrack Analytics - Privacy-First, Cookie-Free, Built-In**

### Added
- ZeroTrack Analytics plugin - a built-in, privacy-first replacement for Google Analytics, Plausible and Matomo. Zero cookies. Visitor data never leaves your server. KVKK/GDPR-compliant by design: IP addresses are SHA-256 hashed with a daily-rotated salt, making cross-day correlation mathematically impossible. Auto-activated on install
- Privacy dashboard in admin → ZeroTrack: page views, unique visitors, sessions, bounce rate, daily trend chart, top pages, referrers, countries, devices, UTM sources. Date range selector (today / 7d / 30d / 90d)
- Smart filtering out of the box - respects browsers' Do-Not-Track header; excludes logged-in admins; filters Googlebot, GPTBot, ClaudeBot, headless Chrome and 20+ other automation user-agents; configurable IP and path exclusions
- Reverse-proxy aware - picks up the real visitor IP behind Cloudflare and LiteSpeed (no double-counting your CDN). Country detection via Cloudflare CF-IPCountry header - no third-party GeoIP database needed
- Self-cleaning - raw pageview rows are deleted after a configurable retention window (default 90 days). Daily aggregates are kept forever for long-term trend analysis with tiny storage footprint

---

## [2.3.18] - 2026-05-19  ·  _Patch_
**Sharper Homepage Hero - A Concrete Hook**

### Improved
- The hero now says what jekcms actually is - the vague "Smart Next-Gen CMS" line was replaced with a concrete, provable hook: everything you would normally add to WordPress (SEO, internal linking, AVIF media, bulk import, AI publishing) is already in the core, self-hosted, with no plugin stack to buy or maintain. One clear message instead of a buzzword

---

## [2.3.17] - 2026-05-19  ·  _Patch_
**Newsletter Email: Branded Dark Header**

### Improved
- Email design now has a real branded identity - the previous version rendered too plain in clients that strip CSS backgrounds. The header is now a solid dark band with the brand wordmark and an accent eyebrow, plus a thin accent rule under it, a card frame, and a tinted footer band. Backgrounds use both inline CSS and `bgcolor` attributes so the design survives in Gmail/Outlook. Auto-applied to system templates via a schema bump

---

## [2.3.16] - 2026-05-19  ·  _Patch_
**Redesigned Newsletter Email Templates**

### Improved
- Professional, brand-consistent email templates - the newsletter emails (confirmation, welcome, campaign, unsubscribe, new-post) were replaced with a polished, English, email-safe design: a clean white card on a soft background, branded header with an accent eyebrow, strong typographic hierarchy, a proper rounded brand CTA button, and a complete footer (unsubscribe, website, copyright). Table-based + inline CSS for reliable rendering across email clients; all placeholders preserved
- Auto-applied across all installs via a plugin schema-version bump - system templates refresh automatically on the next load, while any template you customized is left untouched

---

## [2.3.15] - 2026-05-19  ·  _Patch_
**Blog Editor: Featured Post & Empty-Content Fix**

### Fixed
- Blog post editor opened empty for the featured post - the editor treated `?id=0` (the featured post, which carries id 0) as "new post" because of a `id > 0` check, so it never loaded it. It now loads any post when an id is present (0 included); a truly new post is one with no id parameter. Additionally, if a row's body is empty (legacy posts whose content lived only in the static blog data file), the editor pre-fills the form from that source by slug/id for review - saving persists it into the database (display-only, non-destructive, never overwrites existing edits)

---

## [2.3.14] - 2026-05-19  ·  _Patch_
**Plugin System Restored on the Main Install (Newsletter Now Lists)**

### Fixed
- Newsletter (and all plugins) now appear in the plugin manager - the main install's bootstrap (cloned long ago from an older codebase) was entirely missing the plugin-loader block, so the plugin registrar never ran and no plugin could register itself. The block was restored, identical to the canonical source; the registrar now runs (with the self-healing plugin-table schema), so Newsletter registers automatically and is listed/activatable

---

## [2.3.13] - 2026-05-19  ·  _Patch_
**Marketing Blog Editor Now Reachable in Admin**

### Fixed
- Blog posts are editable again - the bilingual marketing blog (the EN/TR posts shown on jekcms.com/blog) has its own admin editor that reads the same table the public blog uses, but it had no link in the admin menu, so it looked like the posts weren't manageable (the CMS Posts page only lists the separate site-content table). A "Blog Posts (jekcms.com)" entry was added to the admin sidebar - the existing posts are now listed and editable

---

## [2.3.12] - 2026-05-19  ·  _Patch_
**Wizard Network Error, Profiles & Plugin Registration Fixed**

### Fixed
- "Network error" on Generate fixed - the wizard's generate step was missing on most installs, so the button failed with a network error. It now ships with every install and works on every site.
- Plugins now register on cloned installs - on installs cloned from an older database the `plugins` table could be missing newer columns, which made plugin registration fail silently - so the Newsletter plugin never appeared in the plugin manager. The scanner now self-heals the table schema, so Newsletter (and any new plugin) registers and is visible/activatable

---

## [2.3.11] - 2026-05-19  ·  _Patch_
**Root Admin Fixes - Content Fixer, Newsletter Link, Wizard Keys**

### Fixed
- Content Fixer 404 fixed - the SEO Optimizer's Content/Heading Fixer page existed in the canonical source but was missing from the main install's admin, returning 404. It is now present
- Newsletter admin link corrected - the Newsletter plugin manifest pointed its admin page to a non-existent path; corrected so the dashboard opens from the plugin manager (the sidebar entry still requires the plugin to be activated)
- Wizard keys fixed on the main site too - the previous translation-key parity fix covered demo sites but missed the main install; `cq_assistant_*` keys are now mirrored there as well, so the JSON Generation Wizard no longer shows raw keys

---

## [2.3.10] - 2026-05-19  ·  _Patch_
**Content Queue Wizard - Raw Keys Fixed on All Sites**

### Fixed
- JSON Generation Wizard now reads properly on every site - the content-queue assistant translation keys (`cq_assistant_*`) existed only on a couple of sites, so other sites showed raw keys like "cq_assistant_title" instead of labels. All sites now carry the full key set, mirrored byte-for-byte from the canonical source

---

## [2.3.9] - 2026-05-19  ·  _Patch_
**Newsletter Signup Live on the Marketing Site**

### Fixed
- Newsletter subscription now works on jekcms.com - the footer "Subscribe" form was built but silently failed when the subscriber table did not exist. The handler now self-creates the table (idempotent, identical schema to the Newsletter plugin, so the plugin admin reads the same subscribers). Homepage stat figures also unified site-wide

---

## [2.3.8] - 2026-05-19  ·  _Patch_
**Sub-Page SEO Audit - Documentation Title Fixed**

### Improved
- Documentation title is now descriptive & branded - the docs was a bare "Documentation"; it is now "jekcms Documentation | Setup, Admin Guide, REST API & Automation" (and category/page docs titles now carry the brand). Stronger, unique titles for search
- Full sub-page meta/SEO audit: every marketing sub-page verified to have a unique, bilingual (EN/TR) meta title and description, valid canonical + hreflang (en/tr/x-default) + Open Graph; no missing, empty or duplicate meta found

---

## [2.3.7] - 2026-05-19  ·  _Patch_
**Accurate WordPress-Alternative Page (Verified Features Only)**

### Improved
- Stronger, honest "why jekcms vs WordPress" page - now built strictly from verified features: it maps the paid WordPress plugins jekcms replaces in its core (SEO/Yoast, internal linking/LinkWhisper, broken-link detection, AVIF media/ShortPixel, security/Wordfence, payments/WooCommerce), plus jekcms-only JSON bulk import and n8n+Gemini AI automation. Modern, readable, theme-consistent table; long-tail keyword focused; FAQ with FAQPage structured data

### Fixed
- Removed an inaccurate capability claim - a "multi-site / fleet management" line was wrongly added to the comparison page, structured data and llms.txt. jekcms has no such product feature; it has been removed everywhere and replaced with verified, real capabilities only

---

## [2.3.6] - 2026-05-19  ·  _Patch_
**No Orphan Pages - Full Internal Linking**

### Fixed
- No orphan pages - every public marketing page is now reachable via the footer + sitemap + clean URL with EN/TR variants. The "Report Piracy" page was orphaned (no link anywhere) and is now footer-linked and crawlable; the WordPress-alternative page was already footer-linked (verified)

---

## [2.3.5] - 2026-05-19  ·  _Patch_
**AI-Search Visibility & WordPress-Alternative Positioning**

### Added
- WordPress Alternative comparison page - a new, honest `/wordpress-alternative` (TR: `/tr/wordpress-alternatifi`) page with a factual jekcms-vs-WordPress table and FAQ (FAQPage structured data), sitemap + hreflang + footer-linked
- llms.txt - a machine-readable summary at `/llms.txt` so AI assistants can accurately describe jekcms as a self-hosted CMS / WordPress alternative

### Improved
- Discoverable in AI search - AI answer/search engines (ChatGPT, Perplexity, Gemini, Claude, Copilot) are now explicitly allowed (server-level block removed for them; named robots groups added). Low-value SEO-scraper bots stay blocked
- Clearer entity for search & AI - structured data now classifies jekcms as a Content Management System with a precise CMS / WordPress-alternative description and feature list; site meta sharpened to say "self-hosted CMS / WordPress alternative" (factual, no keyword stuffing)

---

## [2.3.4] - 2026-05-19  ·  _Patch_
**Marketing-Site SEO Hardening**

### Improved
- No duplicate page URLs - direct `.php` hits (e.g. `/features.php`) now 301-redirect to the clean URL (`/features`), so each page has a single indexable address and a single canonical
- Single redirect hop - `http://www` now goes straight to `https://` non-www in one 301 instead of two chained redirects (faster, stronger SEO signal)
- Audited & confirmed correct: error pages return real 404 (no soft-404, noindex), dynamic robots.txt with environment-aware sitemap, bilingual sitemap with hreflang, self-referencing canonical + en/tr/x-default hreflang, `?lang=tr` → `/tr/…` 301

---

## [2.3.3] - 2026-05-19  ·  _Patch_
**Article Rendering & Internal-Link Integrity Fixes**

### Fixed
- Broken internal links repaired at the source - The auto internal linker could run over raw Markdown and inject a link inside a Markdown link, which the renderer then turned into corrupted, half-visible anchor markup. Markdown links/images are now protected, so internal linking can never mangle content again. The link cleaner was also hardened to fully remove any pre-existing corrupted/leaked link debris - re-running the internal-link scan on an affected site now self-heals old content
- Checklists render properly - Markdown task lists (`- [ ]` / `- [x]`) now show real checkbox glyphs instead of literal "[ ]" text
- Tables are styled - Markdown tables in articles now render with borders, padding and header styling instead of columns running together
- No more double bullets - list items showed both a default bullet and a custom marker; the duplicate is gone
- Related posts fixed - the related section rendered twice, once as full-width stacked images; the broken duplicate was removed, leaving the clean card grid
- Featured image aspect ratio - single-post cover images now use a proper 16:9 frame instead of a cropped near-square
- Table of contents shows accented characters correctly - the on-page contents list double-escaped HTML entities, showing things like "G&uuml;ncel" instead of "Güncel"; titles are now decoded before display (anchors stay in sync)
- Front-end fixes now go live immediately - deploys purge the page cache, so a fix is no longer masked by up-to-5-minutes of stale cached HTML

---

## [2.3.2] - 2026-05-19  ·  _Patch_
**JSON Wizard Rename & Calendar Visibility Fix**

### Improved
- "Content Assistant" renamed to "JSON Generation Wizard" - name now reflects what it actually does: builds a ready-to-import JSON + prompt
- "Continue below" marker is now built-in - typing `{devam}` in a post renders a centred "content continues below" button that smooth-scrolls to the next section. It now lives in the core renderer (theme-independent), so theme resets can no longer wipe it
- Checklist fix also covers articles already stored as HTML, not just Markdown

### Fixed
- Content calendar fixed - schedule is visible again - On some installs the whole calendar silently came back empty: the underlying query referenced a column that older content-queue tables never had, so it failed and showed nothing. The query is now schema-independent and self-healing, and the month view also shows every scheduled item regardless of its state (draft / approved / in-progress / done), colour-coded by status
- Calendar hover preview used the wrong image field in one branch - corrected

---

## [2.3.1] - 2026-05-19  ·  _Patch_
**Cleaner Content Queue Import Screen**

### Improved
- Content Queue → Import - Clearer visual separation between the AI Content Assistant and the import options (JSON / Google Sheets / CSV), so the two no longer run together on the page
- Removed the redundant static JSON and Google Sheets format reference blocks - the Assistant already generates a ready-to-use example, so the extra boilerplate only added clutter. Applied across every installation

---

## [2.3.0] - 2026-05-18  ·  _Minor_
**Reliability, Security & Always-On Delivery**

### Added
- Two-Factor Authentication (TOTP) - Modern QR setup card in every site's Security settings. Scan with Google Authenticator / Authy / 1Password; self-hosted QR (no third party), with a manual key fallback. Login enforcement is fail-open by design - a 2FA glitch can never lock you out
- Zero-downtime auto-deploy - Updates now reach your site automatically within minutes of a release, over HTTPS, with a health check afterwards. No manual uploads, no SSH, no lockouts

### Improved
- Faster pages - documentation/screenshot assets ~73% lighter, zero-layout-shift images
- Cleaner SEO - bilingual default meta description & footer fields, consistent schema name source

### Fixed
- Site name in Google results - A long-standing settings storage issue made search engines fall back to the bare domain. Now every site shows its real configured name in titles, social cards and structured data - fleet-verified
- Stay signed in - Admin sessions no longer drop unexpectedly; they persist until you explicitly sign out (root cause: server session garbage-collection wasn't aligned with the configured lifetime)
- Footer & branding - Footer renders reliably and is driven from a single source in General Settings (slogan / footer text), bilingual (TR/EN) where applicable; placeholder/demo remnants removed

---

## [2.2.0] - 2026-05-18  ·  _Minor_
**Two-Factor Auth, Smart Newsletter & Customer Update Channel**

### Added
- Admin two-factor authentication (TOTP) - Optional time-based 2FA with QR enrollment, enabled/disabled per account from Security settings; compatible with any authenticator app
- Smart newsletter digests - The subscription plugin can now send an automated weekly or monthly roundup of new posts (frequency off/weekly/monthly + day-of-month), reliably driven server-side via cron with per-period de-duplication
- Customer self-update channel - End-to-end signed update delivery: the update manifest is verified with an embedded public key so verification works on every install, SHA-256 is mandatory, and a one-command release packager builds a clean core package with a key-pair safety gate that refuses a mis-signed release

### Fixed
- Critical SEO: archive pages no longer soft-404 - On the Tech & Minimalist themes every category/author archive returned a hard 404 (the template read a routing key that was never set); these pages now resolve correctly and author archives are fully supported
- API write authorization - An authenticated low-privilege token can no longer create/modify/delete content or touch another author's posts; role + ownership are enforced from the product's own capability model
- Sitemap/robots resilience - Security user-agent heuristics could return 403 to Googlebot/Search Console for `sitemap*.xml`/`robots.txt`; these endpoints now bypass every blocking rule so indexing is never accidentally lost
- Footer social links - The marketing footer now renders only the accounts configured in General Settings → Social Media (placeholder/demo links removed)

### Technical
- Schema.org WebSite/Organization/SoftwareApplication name is now a single i18n source instead of three hardcoded strings
- Centrally managed installations carry a marker that blocks self-update so their version never drifts; packages shipped to customers omit the marker, so your own self-update is unaffected

---

## [2.1.3] - 2026-05-18  ·  _Patch_
**Security Hardening & Update Integrity**

### Fixed
- Critical: SSRF blocked - Server-side image fetch (media-from-URL) now allows only http/https public hosts; private/loopback/link-local and cloud-metadata addresses are rejected, redirects disabled, size-capped
- High: Markdown XSS blocked - Link/image URLs in content are scheme-allowlisted; `javascript:`, `data:`, `vbscript:` and protocol-relative URLs can no longer reach `href`/`src`
- High: Cross-site request hardening - State-changing requests now also enforce same-origin (Origin/Referer) on top of the CSRF token, covering all admin action pages at once
- SVG upload XSS blocked - Uploaded SVGs containing scripts, event handlers, foreignObject, external refs or XML entities (XXE) are rejected; static SVGs still allowed
- Update integrity mandatory - Updates without a verified SHA-256 are refused; manual ZIP apply is off by default unless the official hash is provided; developer-license localhost detection now requires a real loopback connection

---

## [2.1.2] - 2026-05-18  ·  _Patch_
**Core Web Vitals: Responsive Images, LCP & Caching**

### Improved
- Site-wide Image Optimization - Every front-end image now ships with intrinsic `width`/`height` (zero layout shift / CLS), `decoding="async"` and lazy-loading, applied through a single global output filter that covers all themes. The hero/LCP image keeps `fetchpriority="high"` and is never lazy-loaded
- Automatic Responsive Variants - Existing images are progressively back-filled with optimized AVIF/WebP size variants (thumbnail/medium/…), so cards and thumbnails download a small image instead of the full-resolution original - done gently in the background with no extra server load
- Faster First Paint - Instant-search CSS no longer blocks rendering (async with no-JS fallback); themes can ship a `critical.css` for inlined above-the-fold styles
- Browser Caching Restored - Front-end pages are cacheable again (back/forward cache works); only admin and API stay no-store

---

## [2.1.1] - 2026-05-17  ·  _Patch_
**Clean Content Rendering: Markdown, Code Blocks & Encoding**

### Improved
- Newsletter Band Restyled - The pre-footer subscribe band dropped its generic blue gradient and now uses the site's own monochrome design tokens with pill controls - consistent in both light and dark themes

### Fixed
- Critical: Raw Markdown Headings - When a post mixed HTML with Markdown (the normal output of AI/automation), `##` / `###` headings, fenced code blocks and lists were printed literally instead of being rendered. The Markdown engine was rewritten so block elements are converted even alongside HTML
- Critical: Shell Commands Became Headings - Code (fenced ``` / ~~~, inline, and existing `<pre>`) is now protected before any heading parsing, so `#` shell comments and `#!/bin/bash` lines are never mistaken for titles
- Legacy Linux Articles Repaired - WordPress-imported command blocks that had broken apart (`<pre>…</p><p>…</pre>`) were rejoined into clean multi-line code blocks
- Critical: Turkish Text Corruption (Mojibake) - Some automated content arrived double-encoded (Turkish letters shown as CJK glyphs, e.g. "Çikolata" → "脟ikolata"). The API now repairs every inbound write path automatically (self-validating, no false positives), and a fleet tool cleans existing content across all sites

---

## [2.1.0] - 2026-05-16  ·  _Major_
**Reliable Theme Switching, 17 Auto-Publish Networks & Full-Width Admin**

### Added
- Regional & Fediverse Auto-Publish - Eight new networks join the social automation engine: Pixelfed, Misskey/Sharkey, WriteFreely, Micro.blog and Lemmy (token/instance), VK (OAuth2), plus Hatena Bookmark and Plurk (OAuth1). Every connected account receives new posts automatically with per-platform pacing and back-off
- Honest Capability Notes - Networks without a safe, official publishing API (Xing, Naver, Nostr) are now clearly labelled with the reason instead of silently failing - no fake connectors

### Improved
- Full-Width Connections Page - The social connections grid no longer caps at a narrow column; cards now use the full screen width on large displays instead of leaving the right third blank

### Fixed
- Critical: Theme Switching Failed - Because `settings.key` is uniquely indexed, the old "UPDATE then INSERT-if-zero-rows" path threw a duplicate-key error whenever the value was unchanged (re-activating a theme, or the automatic previous-theme snapshot on every switch). The activation aborted with a database error and the theme never changed. Theme writes are now a single-row upsert (delete + insert) that also self-heals any pre-existing duplicate/stray rows. Active-theme reads are deterministic (canonical group, newest row) so the front-end always reflects the chosen theme

---

## [2.0.1] - 2026-04-16  ·  _Major_
**Smart Next-Gen CMS - Admin UI Overhaul, Bulletproof Slugs & Autosave**

### Added
- New Admin Design Language - Unified badge system (5 pill variants: success/danger/warning/info/neutral), stat-card-v2 with colored backgrounds + decorative SVG, quick-action outline buttons, state-block for empty/error states
- Language Toggle - TR/EN switcher in admin header with session-based override (`$_SESSION[admin_lang_override]`), persists across navigation
- Draft Autosave - Post editor saves every 30s + localStorage offline fallback. Status pill bottom-right: "Saving…" / "Saved · 15:42" / "Offline". Restore prompt on reopen if unsaved changes found
- Anonymous Preview - `preview.php?token=XXX` with 48-hex-char secret tokens stored in `post_meta`. Click "Preview Link" button, URL auto-copied to clipboard. Orange banner indicates preview mode
- Revision Diff - Click any revision → modal with word-level diff (jsdiff via CDN). Green additions / red strike-through deletions. "Restore this revision" with automatic snapshot
- Word Count Distribution - Dashboard shows stacked bar of post word counts (0-500, 500-1K, 1K-1.5K, 1.5K+) with hover tooltip
- Date Range Filter - Post listing has native date pickers for `date_from`/`date_to`
- Media Grid/List Toggle - Library view switches between grid and vertical list, preference saved to localStorage
- Slug repair tool - rebuild post addresses in bulk. Preview the result before anything changes, and clashing addresses are resolved instead of overwritten.

### Fixed
- Critical: Turkish Slug Bug - `mb_strtolower()` was converting `İ` (U+0130) into composite sequences, breaking the transliteration map and leaving orphan bytes as hyphens. New `slugify()` runs `strtr` BEFORE lowercasing with comprehensive map (Turkish + Latin extended). Fixed 866 bad slugs across all sites
- Sidebar Border Bug - `.sidebar-brand` was 56px but `--header-height: 60px`, creating a 4px misalignment visible as a horizontal line. Now uses `var(--header-height)`
- profile.php 90s Button - `.avatar-actions .btn-sm` had `border-radius: 50%` rendering buttons as blobs. Plus "Active" was hardcoded English in Turkish admin. Both fixed
- Settings Thumbnail Inputs - Pixel inputs had no styling (native browser default - 90s). Now proper padding, focus ring, contained background
- Logo Regression - `logo-yatay.svg` was an obsolete test logo. Replaced with `logo-dikey.svg` + inline SVG in sidebar (matches admin login)
- License Page Branding - Fake blue `[J]` SVG monogram replaced with real `logo-dikey.svg`. Hardcoded `#28a745` colors migrated to CSS variables
- Updates Page UX - License inactive / update failed / up-to-date states use unified pill-badge format. Raw English errors removed from Turkish UI

---

## [1.5.3] - 2026-03-14  ·  _Minor_
**Auto-Seed Settings, Core Web Vitals, Update System & SEO Hardening**

### Added
- Settings Auto-Seed - `ensure_default_settings()` automatically seeds `site_name` and `site_alternate_name` into the database on first page load. Cache-file based, zero performance impact after initial run. No more manual SQL for new sites
- Migration System - `migrations/5_seo_settings_seed.php` created across all sites. Update system can now distribute database changes automatically
- LCP Eager Loading - First post card image on page 1 gets `loading="eager" fetchpriority="high"` across all theme architectures. Expected ~200-500ms LCP improvement
- CLS Prevention - `width` and `height` attributes added to all post card images. Eliminates layout shift completely
- CSS Cache Busting - `?v=THEME_VERSION` parameter added to stylesheet links in starter theme headers
- Update Server Connected - `api/updates/check.php` now uses real `UpdateManager` with database queries instead of static stub response. Graceful fallback on connection errors
- jekcms Backlinks - All footer files across active sites, admin panels, and bundled themes now link to `jekcms.com` with "jekcms" anchor text and `rel="noopener noreferrer"`
- Marketing SEO - Real favicon URL (SVG), `application-name` meta tag, `theme-color`, WebSite schema `alternateName` added. Decorative text moved to CSS to prevent Google sitelink pollution

### Fixed
- Sitemap pagination URLs removed - `?page=2`, `?page=3` etc. no longer appear in homepage, category, tag, and author sitemaps. These thin pages wasted crawl budget
- Thin tag pages now `noindex` - Tag pages with fewer than 3 posts get `noindex, follow` via `output_robots_meta()` to prevent thin content indexing
- Markdown `# Heading` now renders as `<h2>` instead of `<h1>` - prevents double H1 on post pages where title is already H1
- SQL migration file `sql/v1.5.1-seo-site-names.sql` deleted - replaced by automatic `ensure_default_settings()` mechanism
- Marketing site favicon was data URI - Google requires real URL for SERP favicon display. Replaced with proper `/favicon.svg`
- Marketing site showed "Dashboard Posts Media Settings" as Google sitelinks - decorative text moved from HTML to CSS `content: attr(data-label)`

---

## [1.5.2] - 2026-02-27  ·  _Patch_
**Deep SEO Audit - Schema, OG Image, Core Web Vitals & Accessibility**

### Fixed
- BlogPosting `author` schema missing `url` property - Google requires author URL since 2023. Added `author.url` pointing to `/author/{slug}` across all sites
- BreadcrumbList last item missing `item` (URL) property - Google Rich Results test was reporting errors. Fixed both category and non-category code paths across all sites
- `og:image:width` and `og:image:height` meta tags missing in bundled theme functions.php files - Facebook/LinkedIn image previews could render incorrectly. Added 1200×630 dimensions
- Featured/hero image missing `fetchpriority="high"` in active theme single.php files - LCP (Largest Contentful Paint) performance impact. Also added `width`/`height` where missing
- Author avatar `<img>` tags had empty `alt=""` in active theme files - accessibility and image SEO issue. Replaced with author name
- Hardcoded `<html lang="tr">` in affected themes - replaced with dynamic `get_setting()` for correct language declaration

---

## [1.5.1] - 2026-02-27  ·  _Patch_
**SEO Audit - Pagination, Sitemap Language, Tag Cleanup & OG Locale**

### Fixed
- Pagination URL double query string bug - `?page=3?page=4` caused by `get_canonical_url()` returning `?page=N`. Now strips page param from baseUrl before rebuilding
- Schema `$currentUrl` missing `?page=N` on paginated pages - canonical and schema URLs now consistent
- `?page=1` duplicate content - 301 redirect to clean URL added in all site .htaccess files
- News sitemap hardcoded `<news:language>en</news:language>` - now uses `get_setting('general', 'site_language')` dynamically across all sites
- Tag URLs returning 301 to homepage - changed to proper 410 Gone response with minimal HTML page across all sites
- BlogPosting schema missing `inLanguage` property - added dynamic language detection across all sites
- `og:locale` hardcoded to `en_US` on Turkish sites - now dynamically set to `tr_TR` or `en_US` based on site language setting
- AVIF → WebP schema image fallback missing `file_exists()` check - WebP URL was emitted even when file didn't exist

---

## [1.5.0] - 2026-02-25  ·  _Minor_
**Duplicate Prevention, Smart Thumbnails & Admin Tools**

### Added
- `Post::checkDuplicate()` method - detects duplicate posts by title or slug before creation
- Duplicate check integrated into all API webhooks: `webhookPublish`, `webhookSchedule`, `webhookDraft`, `webhookBulkPublish`, `webhookContentGenerate`
- HTTP 409 response with full existing post details (id, title, slug, status, url) when duplicate detected
- `force_duplicate: true` request parameter to bypass duplicate check when intentional duplicates are needed
- Bulk publish silently skips duplicates with `skipped` counter instead of blocking
- Admin "Duplicates" button on Posts page - opens modal with full duplicate analysis
- Slug pattern detection engine: finds posts ending with `-N` (N=1-10) where the base slug also exists as another post
- Single-click and bulk "Trash All Duplicates" actions with real-time UI updates
- Image proxy fallback in `get_featured_image()` - when pre-generated thumbnail files are missing, dynamically resizes via `image-proxy.php`
- Size dimension map: thumbnail (400×400), card (480×300), medium (800×500), large (1600×1000)
- AVIF → WebP → original format cascade when looking up sized variants
- Content Queue sidebar badge now counts `queued` status alongside `draft` and `ready`

---

## [1.4.5] - 2026-02-17  ·  _Patch_
**Production Hardening - SEO Fixes, License Enforcement & Session Security**

### Added
- `output_robots_meta()` function - per-page robot directives (noindex for 404, search pages; post-level override)
- License enforcement in `init.php` and `login.php` - redirects to `license.php` when no active license key is configured
- Cross-site session hijacking prevention: cookie path scoped to site-specific URL path via `parse_url(SITE_URL, PHP_URL_PATH)`
- Session `_site_hash` verification in `Auth::loadUser()` - prevents authenticated sessions from bleeding across co-hosted sites
- Site-specific `remember_token` cookie path - remember-me tokens no longer shared between sites on same domain
- Footer branding standardized across all installations

### Fixed
- API upload path double `uploads/uploads/` prefix - `uploadFromUrl()` and `uploadFromBase64()` now strip redundant prefix before saving to database
- Duplicate `<link rel="canonical">` tags removed from affected site headers where both inline and `output_seo_head()` emitted canonicals
- FAQ schema output: enforced minimum 3 items with 50+ character answers, maximum 10 items, deduplicated across helpers
- Sidebar category post counts removed per design rules - "(5)" count display no longer appears in category listings
- Author name links converted from non-clickable `<span>` to proper `<a href>` anchor tags in single.php files
- Schema.org URLs stripped of tracking parameters (`utm_source`, `fbclid`, etc.) via `parse_url()`
- Post card images missing `width`/`height` attributes - CLS prevention applied across affected sites

---

## [1.4.0] - 2026-02-10  ·  _Minor_
**SEO Overhaul, Content Optimizer, Breadcrumbs & Table of Contents**

### Added
- Complete SEO overhaul across all active sites - meta tags, Open Graph, Twitter Cards, Schema.org structured data reviewed and standardized
- Breadcrumb navigation with Schema.org `BreadcrumbList` markup added to every site
- Table of Contents (TOC) - automatically generated from `<h2>`/`<h3>` headings, renders as sidebar widget or inline block depending on theme
- Content Optimizer with dictionary-based synonym refresh - replaces removed AI API (Gemini/Groq) approach that broke Turkish morphology
- Turkish synonym dictionary (~200 modern word pairs) and English synonym dictionary (~180 pairs) with archaic terms removed
- Auto language detection via `get_setting('general', 'ai_content_language')` for optimizer dictionary selection
- Google SERP site name fix: `??` operator replaced with `?:` to catch empty strings in `og:site_name` and WebSite schema
- `<meta name="application-name">` tag added to all theme headers for Google site name signal
- Turkish slug generation fix: `generateSlug()` now properly transliterates ç, ğ, ı, ö, ş, ü across all sites
- `fix-slugs.php` utility script for repairing existing corrupted Turkish slugs in production databases

### Fixed
- robots.txt files had unresolved `{{SITE_DOMAIN}}` placeholders in affected sites
- CSP header in production was blocking Google Analytics, AdSense, and Facebook Pixel domains

---

## [1.3.1] - 2026-01-24  ·  _Patch_
**Critical SEO Fix, Multi-Site Template & Documentation**

### Added
- Dual-environment configuration: `.env` (local development) and `.env-production` (live server) with automatic detection based on hostname
- Standard error pages: 400, 401, 403, 404, 500, 502, 503 with consistent branding
- Maintenance mode page (`maintenance.php`) with countdown timer
- Standardized `.htaccess` with GZIP compression, browser caching (1 year for static assets), security headers, and URL rewriting
- Complete deployment documentation: architecture guide, SEO checklist, responsive images reference, upgrade instructions

### Fixed
- Critical: Removed `X-Robots-Tag: noindex` HTTP header that was accidentally blocking all Google indexing across production sites
- Admin content queue retry: `attempts` counter now resets to 0 when a failed task is re-queued
- Removed obsolete Pinterest sharing code from post editor panel
- Removed e-commerce menus (Sales, Customers) from blog-only site admin panels - these belong to the storefront, not to a blog installation
- Synchronized missing AJAX endpoints (comment, newsletter, comment-like) across all sites

---

## [1.3.0] - 2026-01-21  ·  _Minor_
**E-Commerce, Customer Portal, License System & Multi-Language Engine**

### Added
- Complete e-commerce system with iyzico payment gateway integration - credit card processing, 3D Secure, installment support
- Order management lifecycle: create → payment → confirmation → processing → completed, with cancellation and refund flows
- PDF invoice generation with automatic numbering, tax calculation, and downloadable customer receipts
- Customer portal at `/customer/` - dashboard with order history, active licenses, downloadable invoices, and profile management
- Support ticket system with threaded messages, priority levels, and admin response tracking
- Multi-language engine with database-driven translations - Turkish and English supported out of the box, extensible to any language
- `Translator` class with lazy-loading approach: strings parsed on demand, not upfront - significant memory reduction on multi-locale installations
- jekcms license system with 6 tiers: DEV (free), PER (personal), STD (standard), PRO (professional), AGC (agency), ENT (enterprise)
- License activation, validation, and deactivation API at `/api/license/`
- Update server with check, download, and report endpoints at `/api/updates/`
- Image proxy with SSRF protection - blocks private IP ranges (10.x, 172.16-31.x, 192.168.x, 127.x) and automatic garbage collection (7-day TTL)
- Cache management system: page cache, query cache, object cache, sitemap cache, feed cache, image cache with admin AJAX clear controls
- Rate limiting with IP-based tracking and configurable thresholds
- IP blocking list for persistent abusers
- SEO pagination: `rel="next"`/`rel="prev"` tags, canonical URL query string exclusion, robots.txt `Allow: /*?page=`
- Responsive image `srcset` generation with automatic `width`/`height` attributes for CLS prevention
- Gravatar 2x rendering for HiDPI/Retina displays

---

## [1.2.1] - 2026-01-15  ·  _Patch_
**Admin Panel English Translation & UI Polish**

### Added
- Complete English translation of all admin panel interface elements - menus, labels, buttons, tooltips, error messages, and success notifications
- Unified terminology across admin: consistent use of "Posts", "Pages", "Media", "Settings" throughout all modules
- Post voting system activated - thumbs up/down with per-IP deduplication
- Post view counter with bot-filtered tracking
- Newsletter module wired into admin sidebar under PLUGINS section
- AI content queue foundation - infrastructure for automated content generation pipeline

### Fixed
- Admin sidebar spacing reduced for cleaner navigation appearance
- CSS improvements across admin panel - consistent padding, border alignment, and responsive behavior on smaller screens

---

## [1.2.0] - 2026-01-14  ·  _Minor_
**Plugin Architecture, Newsletter System & Advertising Module**

### Added
- Plugin enable/disable system with database-driven management - plugins can be activated, deactivated, and configured without code changes
- Newsletter module with subscriber management, campaign creation, and delivery tracking - moved from core to PLUGINS menu for optional activation
- Advertising system for banner and inline ad placements with impression and click tracking
- Contact form with spam protection, email notifications, and admin message management
- Email delivery logging with status tracking (sent, failed, bounced)
- Spam protection logging for audit and pattern analysis
- Admin sidebar reorganized: PLUGINS section separated from core navigation
- API endpoint enhancements for external integrations

---

## [1.1.0] - 2026-01-08  ·  _Minor_
**Environment System, SEO Tools & Performance Foundation**

### Added
- Environment configuration system - automatic local/production detection based on hostname with separate database credentials and URL settings
- SEO Optimizer admin tool with on-page analysis, keyword density checker, and readability scoring
- Extended sitemap system: `sitemap.xml` index with separate `sitemap-posts.xml`, `sitemap-pages.xml`, and `sitemap-categories.xml`
- Schema.org auto-detection: `Article`, `BlogPosting`, `WebPage`, and `WebSite` structured data injected per page type
- Post view tracking with `post_views` table - bot-filtered, deduplicated by IP, used for "Popular Posts" widgets
- Post voting system infrastructure with `post_votes` table - per-IP rate limiting, thumbs up/down
- Performance baseline: output buffering, query logging in development mode, execution time tracking
- Advanced `robots` meta controls: per-page `noindex`/`nofollow` settings in post editor

---

## [1.0.0] - 2026-01-02  ·  _Major_
**Initial Release - Blog CMS Foundation**

### Added
- Core blog CMS with post and page management - WYSIWYG editor, draft/published/scheduled status workflow, revision history
- User authentication with role-based access control: admin, editor, author, subscriber - each role has granular permission boundaries
- Hierarchical category system with unlimited nesting depth and SEO-friendly URL slugs
- Tag management with auto-suggest, bulk operations, and tag cloud generation
- Media library with drag-and-drop upload, AVIF/WebP automatic conversion, and gallery management
- Theme system supporting 14+ premium themes - each theme is a self-contained directory with templates, partials, assets, and configuration
- Responsive design with mobile-first approach - all themes pass Google Mobile-Friendly test out of the box
- Comment system with nested replies, Gravatar integration, and admin moderation queue
- Basic SEO: `<title>` tags, `<meta description>`, canonical URLs, and XML sitemap generation
- RSS feed at `/feed.xml` with full-content and excerpt modes
- Search functionality with relevance scoring across titles, content, and excerpts
- Admin dashboard with post statistics, recent activity feed, and quick-action buttons
- API token system for external integrations - key generation, revocation, and usage logging
- Clean URL routing via `.htaccess` rewrite rules - `/post-slug`, `/category/name`, `/tag/name`, `/author/name`

---
