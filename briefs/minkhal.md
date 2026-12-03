# Brief: Minkhal · منخال (Saudi car marketplace, Arabic first)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.

## What Minkhal is
A free, Arabic-first Saudi car marketplace (https://minkhal.com, `/ar` Arabic, `/en` English).
One smart search box on every section: type a search the way you'd say it, e.g.
«كامري 2018 الرياض تحت 60 ألف», and it guesses the filters (shown as chips). It also shows ads
from other Saudi sites (Haraj, Syarah, OpenSooq) in one photo grid, and has sections for car
parts («فلتر زيت كامري 2018»), special number plates («لوحة ح ص ن 7777»), computers, prices,
price check, compare, dealers, rentals and finance. The Android app is a shell that loads the site.

## Rules for this app
- Sign-in is Google or Apple only. NEVER enter any Google or Apple account, e-mail or password.
  When a flow needs sign-in (selling a car, messages, favourites, alerts), check that the
  sign-in wall is clear and explains why, report anything confusing, then go back and continue.
- This is the LIVE production site. NEVER submit a form that goes to a dealer, seller, store,
  finance or rental partner (lead, «اطلب», «تواصل مع المعرض», finance or rental requests): they
  reach real businesses. Fill such a form to check its layout and validation, then leave
  without sending. The only form you may send is Minkhal's own site feedback (like/dislike
  and a comment): start the comment with `[AI-TEST]`. Never type a phone number or e-mail.
  Never report or flag a real ad, and never contact a real seller.
- Tapping an ad from another site (Haraj, Syarah, OpenSooq...) leaves Minkhal: check that it
  opens, then come back. Don't test the other site.

## Your goal (instead of the account part of your persona's goal)
As your persona, find a car to buy:
1. From the home page, use the smart search box with a natural search in your persona's
   language (Arabic if you read Arabic), e.g. a Toyota Camry 2018-2020 in Riyadh under 70,000 SAR.
   Check the chips match what you typed; change or remove one filter.
2. Open the results, sort by cheapest, open one ad, come back. Are prices, years and cities right?
   Are the results really cars for sale (not parts, rentals, plates)?
3. Search for one car part and one special number plate with the same box.
4. Try to start selling a car (`sell`): how far can you get before sign-in?
5. Switch the language (Arabic ↔ English) and the theme if offered: does everything
   mirror correctly (right to left in Arabic), and is any text left in the other language?

Also watch for: mixed Arabic/English text, numbers or prices in the wrong direction, cut labels,
Arabic text cut at the bottom, content under the phone's status bar or nav bar, empty results
without explanation, slow pages (say how slow), and broken links.
