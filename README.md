# CLASS
Car ownership Calculator
# CLASS

A free website of calculators for people in India who want to understand what their money really costs. It is funded by display advertising only, with no accounts and no subscriptions.

The first tool is the **Car Ownership Cost Calculator**.

## Mission

Build a useful, trustworthy, free site and grow it through organic search. The first milestone is to launch, measure real traffic and work towards $2 a day in ad revenue.

## What the calculator does

- Shows the **true monthly cost** of owning a car: value lost, loan interest, fuel, service and insurance.
- Calculates the **EMI**, total interest paid and any loan still owed when you sell.
- Estimates **resale value** from a yearly value-loss rate.
- Supports **petrol, diesel, CNG and electric** cars.
- Shows **cost per kilometre**.
- For a **business purchase**, estimates the tax saved from depreciation, loan interest and running costs, plus the EMI saving in year 1 and a year-by-year table.

Everything runs in the visitor's browser. Nothing they enter is sent anywhere.

## Files

| File | Purpose |
|---|---|
| `CLASS_India_v2.html` | The whole site: calculator, explainer text, FAQ, About, Privacy and disclaimer |
| `robots.txt` | Search engine instructions. Replace `YOUR-DOMAIN` before launch |
| `sitemap.xml` | Page list for search engines. Replace `YOUR-DOMAIN` before launch |
| `README.md` | This file |

## Running it locally

Download `CLASS_India_v2.html` and open it in a browser. There is nothing to install.

## Key assumptions

- True cost = value lost + loan interest + fuel + service and insurance. Loan principal is not counted as a cost, because the car's value comes back at resale.
- Tax depreciation uses **15% written-down value** for cars not used for hire. Cars used for hire get 30%, and a first-year half rate applies when a car is used for under 180 days. The calculator applies the full rate each year.
- Loan interest and running costs are treated as business expenses, scaled by the business-use share. Loan principal is not deductible.
- The car is assumed to be the only asset in its depreciation block.
- No GST input credit is assumed, since it is generally not available on cars.
- Default values (price, interest rate, mileage and so on) are editable examples, not market data.

Results are estimates, not tax advice. Check current rules with a chartered accountant.

## Before launch

- [ ] Choose a domain and replace `YOUR-DOMAIN` in `robots.txt` and `sitemap.xml`
- [ ] Uncomment and set the canonical and `og:url` tags in the HTML
- [ ] Host the site on a free static host such as Cloudflare Pages or Netlify, and check its terms for ad-supported sites
- [ ] Add separate About, Privacy and Contact pages
- [ ] Add a way for visitors to reach the site owner, such as a contact form
- [ ] Set up Google Search Console and submit the sitemap
- [ ] Apply for ad approval, then add one ad unit below the calculator results

## Roadmap

Ideas under consideration, not commitments:

- Loan EMI calculator
- Car depreciation calculator
- Buy versus lease comparison
- Methodology page explaining every formula

## Working rules

- Start with free tools and hosting. No paid APIs at first.
- Advertising is the only revenue source. No subscriptions for visitors.
- Never present made-up data as real. Be honest about estimates.
- The founder approves all spending and publishing.
- Decisions and task status are recorded in this repo so every collaborator, human or AI, starts from the same facts.

## Disclaimer

CLASS provides general estimates for information only. It does not give financial, tax or legal advice.
