# Handoff: The Truck Stop Playbook (Systeme.io)

Written 2026-12-19. Paste this into a new Claude session that has the Systeme.io connector. Repo: AdvancedSelfImprovement/truck-stop-playbook (branch main).

## The two jobs

1. Put the PDFs in so buyers get their files.
2. Make the sales page better.

## Rules (do not break these)

- **Employer condition:** never mention Paul's current employer, the CDL school, or anything about it. No school name, logo, students, student lists, data, curriculum, or school time or equipment. Never say he works at or runs a CDL school. Applies to the product, sales page, ads, videos and emails.
- **Credentials allowed:** Class A CDL holder, former CDL instructor, PTI instructor, lead trainer, certified nutrition coach (Precision Nutrition Level 1). PN1 only. Never NASM, ISSA or PN2. No name or photo (Paul chose credentials only).
- No em dashes or en dashes, anywhere.
- Never invent testimonials, reviews, customer counts, ratings or data.
- No medical claims. No promise to pass the DOT physical. No weight-loss promise.
- No crossed-out "was" price. It has never sold at a higher price.
- No before/after body images. No chain logos in images.
- Separate brand from ASI. Never use the ASI pixel (775252278771700).
- Sentence case for headings and buttons. Short, plain sentences.

## The product and prices

- The Truck Stop Playbook, $17. 38-page PDF sized for a phone (324 x 576 pt).
- Order bump 1: The Dash Card, $9. One-page letter PDF plus a phone wallpaper PNG.
- Order bump 2: The 12-Volt Kitchen, $12. 15-page phone PDF.
- Refund: full refund within 30 days of purchase, add-ons included, no questions asked.
- Upsells (Road Strong 30 $47, Road Strong 14 $27, Personal Road Plan $97) come later, only after the front end sells. Don't build them yet.

Files in the repo root:
- The-Truck-Stop-Playbook.pdf
- The-Dash-Card.pdf
- The-Dash-Card-Wallpaper.png
- The-12-Volt-Kitchen.pdf

Source copy: drafts/playbook-v6.md, drafts/12-volt-kitchen-v1.md, drafts/sales-page-v2.md. Ad set: output/2026-12-17/ad-set.md (7 ads with images).

## What is built in Systeme (all on paullesnor.systeme.io for now)

Funnel "The Truck Stop Playbook", id 7917420 (dashboard: systeme.io/dashboard/funnels/7917420)

| Step | Step id | Page id | Notes |
|---|---|---|---|
| Sales page | 26582468 | 47906438 | Built, page design version 2 |
| Order form | 26582469 | 47906439 | Offer id 5602981 |
| Thank-you page | 26582470 | 47906440 | Button links to the course URL |

Theme used on all three pages: primary color #B4500A (pool id orange-05), fonts Josefin Sans + Lato (pool id josefin-sans-lato), corners 18. Sales page theme seed: color 71, font 47, corners 71, hero 96, proof 79, problem 61, solution 86, benefits 20, included 59, about 05, testimonials 41, offer 70, guarantee 37, faq 22, final 06, footer 26. Pass this whole theme as funnelTheme for any new page in this funnel.

Price plans (one payment, USD, statement descriptor "TRUCK STOP PLAYBOOK"):
- 3670654: Playbook $17
- 3670655: Dash Card $9
- 3670656: 12-Volt Kitchen $12

Digital products:
- 3525753: Playbook, unlocks module 3000115
- 3525754: Dash Card, unlocks module 3000116 (this is the bump on offer 5602981, bump offer id 5602984)
- 3525755: 12-Volt Kitchen, unlocks module 3000117 (NOT on the checkout yet)

Course "The Truck Stop Playbook library", id 726905, INACTIVE (dashboard: systeme.io/dashboard/courses/726905/curriculum). Public URL: https://paullesnor.systeme.io/school/course/truck-stop-playbook

| Module | Lecture | Lecture id | Page id | File to attach |
|---|---|---|---|---|
| 3000115 | Download the Truck Stop Playbook | 12045078 | 47906462 | The-Truck-Stop-Playbook.pdf |
| 3000116 | Download the Dash Card | 12045079 | 47906463 | The-Dash-Card.pdf and The-Dash-Card-Wallpaper.png |
| 3000117 | Download the 12-Volt Kitchen | 12045080 | 47906466 | The-12-Volt-Kitchen.pdf |

Each lecture already has a short how-to-use page. The text says the file "is attached to this page", so the file must actually be attached.

Payments: Stripe connected (card, Google Pay).

## Job 1: put the PDFs in

1. Upload the 4 files to Systeme (dashboard file manager). The Systeme connector has no upload tool, so Paul may have to do this by hand.
2. Attach each file to its lecture (table above). Attachments go on the lecture itself, not in the page content. If the connector can't attach them, Paul does it in the course editor.
3. Check each lecture page shows the download.
4. Activate course 726905.
5. Add The 12-Volt Kitchen ($12, digital product 3525755) as the second order bump on offer 5602981. The connector only allows one bump per offer, so this is a dashboard job. Paul's plan allows two bumps.
6. Delivery: each product grants access to its own module. Tags couldn't be created (the plan's tag limit is reached).

## Job 2: make the sales page better

What's on it now, top to bottom: hero (eyebrow "From a former CDL instructor", headline "You eat at Love's and McDonald's anyway. Here's what to order."), problem story, solution with the McDonald's sample page, short button band, 6 benefit cards, what's inside (38 pages, 8 chains, 5 stretches, 7 days, 6 parts), about (credentials as a letter, no name or photo), testimonials, offer card ($17), 30-day guarantee, FAQ, final call, footer with the medical, trademark and Meta disclaimers. Every button goes to the order form.

Fix first:
- **Remove the fake-looking testimonials.** Systeme forced a testimonials section on the sales page and two quote cards on the checkout. They show "[Customer quote]", "[Customer name]" and "[Their result]" placeholders. Delete them in the editor until there are real buyer quotes. The page-design save requires a testimonials section, so this is an editor job (or use the partial edit tools, describe_page_edit_guide).
- **Replace generated stock images with real ones.** The hero and checkout images are AI placeholders. Use a real mockup of the Playbook cover on a phone, and a screenshot of the real McDonald's page from the PDF (it has no logos).
- **Support email:** replace "[support@yourdomain.com]" on the sales page (guarantee), checkout (FAQ and footer) once Paul gives the address.
- **Footer links** (Privacy policy, Terms, Refund policy) point to "#". Link them once the pages exist.

Ideas to test (Paul decides):
- A short phone video of Paul's hands opening the PDF in a truck stop lot, no face, no school.
- Put the McDonald's sample higher, right under the hero. It's the most concrete thing on the page.
- Show 2 or 3 more sample pages as screenshots (one truck stop chain, one fast food chain).
- Add the government study line ("In a government pilot study of 16 truck stops, half had no fresh fruit at all.") ONLY after someone opens https://pubmed.ncbi.nlm.nih.gov/27687618/ and confirms it. The year is uncertain (2016 vs 2018), so don't state a year.
- The line "Here's what I've watched happen to new drivers" was swapped for "Here's how it happens for a lot of new drivers." Paul can switch it back only if it's true from his own years training drivers.
- Josefin Sans was picked by the theme seed. A bolder font (for example Montserrat or Oswald) may suit truck drivers better.

Keep: price $17 with no "was" price, the 30-day guarantee wording, the FAQ answers on medical advice and the DOT physical, the trademark and Meta disclaimers.

## Still open before launch (from test-plan.md)

- Written OK from HR saved.
- New domain bought and the funnel and course moved to it. paullesnor.systeme.io shows Paul's name, and the other domains belong to ASI. After the move, update the thank-you page button link.
- Support email, separate from ASI.
- Refund, privacy and terms pages.
- New Facebook page and new Meta pixel. Allow list includes the new domain. Pixel added to the funnel.
- Test purchases (Playbook alone, Playbook with both bumps), check delivery on a phone, check Events Manager (PageView, InitiateCheckout, Purchase), refund one test order, note the test orders.
- Dated screenshots of each chain's menu page (menus were checked 2026-12-16).

## Not part of this product, but flagged

The old Systeme course "The Last Program Ever Advanced Companion Course" is active and its description says "NASM and PN2 Certified Coach". That breaks the PN1-only rule. Don't edit it without Paul's OK.
