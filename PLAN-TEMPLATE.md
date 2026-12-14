# How to build a client plan

Use `plans/mirella-fitness-619e8f/` as the reference. Copy `plans/_template/` for a new gym, then fill the `{{PLACEHOLDERS}}`. Do not link `plans/_template/` from a public page. The skeleton is for us, not for clients.

The live plan is one folder:

- `plans/<gym-name>-<6 hex letters>/index.html` is the plan.
- `plans/<gym-name>-<6 hex letters>/onboarding-call/index.html` is the call page Lewis screen-shares.

Both pages use `/plans/plan.css`. Both are `noindex`.

## Section order on the plan page

1. The message. One sentence in the form "if we do this, we get this result". Under it, one focus line.
2. The 6-month plan. Four steps on one row on a wide screen, stacked on a phone: now, the 6-month goal, the 12-month goal, the big goal. The 6-month number stays in lime. The big goal stays in the purple dashed style.
3. Members today. A short row of the current figures.
4. Scorecard. The chart from today up to the 6-month member goal, with empty rings for the actual each month. Under it, the three levers.
5. Three challenges. The biggest gaps from the form, in plain sentences.
6. Solutions. One short action for each challenge.
7. First two weeks. Closed until opened. Record the ads and set up the acquisition funnel. Sales comes after that. The client runs the sales calls first and writes the steps down, so they can hand them to someone on the team later.
8. Next steps. What they do over the next few months. Every step serves the focus.
9. Questions for the onboarding call. Closed until opened. Only the gaps the form left. One link to the call page sits here.
10. The message again.
11. Review. The weekly Growth call, then the check-in row: week 2, week 6, and the 90-day review.

## Where the numbers come from

These are the questions on the starting-numbers form.

- Gym name and town: question 1.
- Big goal, in their words: question 7. Use this for the last step on the timeline. Do not invent a salary target if they said pay is not the goal.
- 12-month members and monthly revenue: question 8.
- 6-month members, monthly revenue, pay, and hours: question 9. If they did not give an hours number, do not invent one. Say the hours come down only if they said that.
- Active paying members today: question 16. This is `{{MEMBERS_NOW}}`.
- Membership revenue last month: question 18. Average revenue per member is that figure divided by question 16. Say it is worked out, and write the sum in words (for example "about 155 euros"), never with a currency symbol.
- New joiners: question 49, the sales count for last month. If they did not split new members from people starting a programme, say so. Do not treat the sales count as members.
- Churn: question 24, cancellations over the last 3 months, divided by 3. Round to a whole number and say it is about that many a month.
- Leads: questions 47, 49 and 65. Use only figures they gave. If they guessed, say it is a guess.
- Their pay: question 39.
- Hours they work: question 42. Hours they can give the plan: question 11.
- Booking system: question 72.
- The gaps list is every starred or important answer they left blank, or that they marked as a guess when the plan needs an exact figure. VAT (question 23) against whether the revenue figures include VAT is one of these when it is unclear. Profit (questions 40 and 41) is one when they have no monthly profit and loss.

The monthly member targets on the chart are an even climb from question 16 to the 6-month member goal in question 9. Say that in the sources. Do not put lever targets on the three cards. The cards show where they are now.

`--p` on each bar is only the length of the bar, from a floor below today's members up to the 6-month goal, so the climb is visible. Recalculate it for each gym. It is not a business figure.

## Rules for every plan

- Key message: one sentence, "if we do this, we get this result".
- Always show a 6-month goal with the real numbers from question 9.
- The 90-day review uses the exact UK time once it is booked. If it is not booked, write "A one-to-one with Lewis, around 1 March 2027."
- Keep it simple and visual. No text-heavy sections. The first two weeks and the questions stay closed until opened.
- The three levers are the same for every gym: average revenue per member, new joiners, and churn (members who left). Under them: "Bring these three numbers to the monthly call." Do not add a date, a time, or a booking link for that call.
- The first two weeks are for recording the ads and setting up the acquisition funnel. Sales comes after that.
- Check-ins are at week 2, week 6, and day 90. The first two are labelled only as weeks after onboarding. No dates, times, or booking links on those two.
- One short line under the check-ins: "More calls early on, while the funnel is getting going."
- Plain British English. No en dashes or em dashes. Write amounts as euros, with no currency symbol. Never write "done for you", "free", or "GHL". Do not put ready-to-use client messages or scripts on the page.
- The scorecard, the three levers, and the check-in row are marked in the HTML as reusable blocks. Copy those blocks. Do not redraw them.

## The onboarding call page

Every new plan also gets `onboarding-call/index.html`, built like Morella's call page. Lewis screen-shares it. One section per step, very little text, about 45 to 60 minutes, with a rough number of minutes on each step.

1. Welcome and the goal. The key message, then members now and the 6-month members and revenue.
2. Where you are now. The three levers with the current figures only.
3. The 6-month plan. The four-step timeline and the scorecard chart.
4. The first two weeks. Ads and the funnel, then they run sales and write the steps down.
5. Fill the gaps. The same questions as on the plan, as tick boxes.
6. How we keep in touch. The weekly Growth call, week 2, week 6, the 90-day review, and the three numbers at the monthly call.
7. Next steps for this week. Keep it general. No dates and no booking links.

Use only figures and dates that are already on the plan or in the form.
