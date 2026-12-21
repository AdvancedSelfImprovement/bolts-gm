# Cowork handoff: Truck Stop Playbook funnel fixes in the Systeme.io editor

For Claude in Cowork, working in Paul's logged-in browser at systeme.io. Written 2026-12-21.

Do the 4 tasks below in order. Save after each one. Then check the live page on a phone-size screen.

## Rules for any copy you touch

- No em dashes or en dashes. Use a comma, a colon or a full stop.
- Never mention Paul's current employer, a CDL school he works at, or school students. No school name, logo or photos.
- Credentials allowed only: Class A CDL, former CDL instructor, PTI instructor, lead trainer, certified nutrition coach (Precision Nutrition Level 1). Never NASM, ISSA or PN2.
- No made-up reviews, numbers or results. No medical claims. No promise to pass the DOT physical. No weight-loss promise. No crossed-out price.
- Sentence case for headings and buttons.
- Don't change prices, the offer, the order bump or payment settings.
- Don't publish a new domain, don't touch the pixel, and don't buy anything.

## Where things are

- Funnel: systeme.io/dashboard/funnels/7917420 (funnel "The Truck Stop Playbook")
- Sales page (step "Sales page"): live at https://paullesnor.systeme.io/07b43003
- Checkout (step "Order form"): live at https://paullesnor.systeme.io/df3134c4
- Product images to use: in the repo AdvancedSelfImprovement/truck-stop-playbook. If they aren't already in the Systeme file manager, look there first (the McDonald's and Love's phone images are already on the sales page further down, so they're already uploaded).

## Task 1: swap the hero image for the McDonald's page

Why: a driver should see a real order in the first screen. The cover image tells him nothing.

1. Open the funnel, then the "Sales page" step, then "Edit page".
2. In the first section (hero), click the image of the Playbook cover on a phone.
3. Replace it with the McDonald's page image. It's the same file already used further down the page, in the section "A best order, a backup and what to skip at every chain". Pick it from the file manager.
4. Set the image alt text to: The McDonald's page from the Truck Stop Playbook on a phone: best order, backup order and skip list
5. Further down, in the "A best order, a backup..." section, the McDonald's image now shows twice. Leave it there for now, but change the line above it from "Here's the McDonald's page. Every chain gets one like it." to:
   Here's the full McDonald's page. Every chain gets one like it.
6. Save.

The text example under the hero bullets ("Example: McDonald's / Best order / Backup / Skip") stays.

## Task 2: add two questions to the FAQ

1. Still in the sales page editor, scroll to "Questions drivers ask".
2. Add a new FAQ item at the top (first position):
   - Question: Is this a subscription?
   - Answer: No. You pay $17 once. The PDF is yours to keep.
3. Add another new FAQ item, second position:
   - Question: Will it work on my phone?
   - Answer: Yes. It's a PDF built to read on a phone, one short page at a time.
4. Match the style of the existing items (same font, size, colors). Usually duplicating an existing item and editing it does this.
5. Save.

## Task 3: make the checkout one column, price first

Why: on a phone the price box and "Includes" box are in the right column, so they show up below the pay button. A cautious buyer wants to see the total before typing a card.

1. Open the "Order form" step, then "Edit page".
2. The middle section has two columns: left (your details, payment method, Dash Card bump, 2 questions, pay button) and right (price summary, "Includes" box).
3. Move the price summary box (the order price element) and the "Includes:" box to the top of the left column, above "Your details".
4. Delete the now-empty right column, and set the left column to full width.
5. Don't delete or change the payment method, the order bump or the pay button.
6. Save. Then open the live checkout and check:
   - the price shows $17,
   - ticking the Dash Card bump changes the total to $26,
   - the pay button still says "Get my Playbook".
   Don't complete a payment.

If Systeme won't let you move the price element, stop and leave the layout as it is. The header already says "$17, one payment. No subscription."

## Task 4: persona walkthrough with real screenshots

An earlier walkthrough had no screenshots because the pages were blocked from that session. Read it first: research/cro-walkthrough-2026-12-19.md in the repo (the "Applied 2026-12-21" section at the bottom lists what has changed since).

1. Open the live sales page in a phone-size window (about 390 px wide).
2. Read it as this person: a new long-haul truck driver, 0 to 3 years in, on a phone at a fuel island or in the sleeper, tired, skeptical of internet health stuff, who just clicked a Facebook ad.
3. Take a screenshot at each scroll position, from the top to the footer. Then do the same for the checkout (don't pay).
4. At each screen, note: what he sees, his gut reaction, whether he keeps scrolling or leaves, and why.
5. Note anything that looks broken on a phone: cut-off text, images too big or small, buttons hard to tap, empty spaces, placeholder text like "[support@yourdomain.com]".
6. List the top 5 fixes, ranked, with exact replacement copy that follows the rules above.

Save the screenshots and the write-up (for example, in a folder "cowork-walkthrough-2026-12-21") and tell Paul where they are. Don't make any of those fixes without Paul's OK.

## Known open items (not for this session)

- Support email is still a placeholder ("[support@yourdomain.com]") on the sales page guarantee, the checkout question and footer, and the refund page ("[support email]"). Paul will give the address.
- The 12-Volt Kitchen ($12) still needs adding as the second order bump.
- The course "The Truck Stop Playbook library" is turned off until the PDFs are attached.
- The funnel moves to a new domain later.

## When you're done, report back

- Which of tasks 1 to 4 are done, and what you checked on the live page after saving.
- Anything you couldn't do and why.
- Where the walkthrough screenshots and notes are.
