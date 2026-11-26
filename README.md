# Rradha +

**Your time, given back.**

Rradha + is a digital queue system for institutions such as civil registry offices, clinics, post offices and tax counters. Instead of standing in line, people take a ticket from their phone and get notified when it is almost their turn.

**Live demo:** https://ervin793.github.io/rradha-plus/

> This is a front-end prototype. The institutions, queue numbers and payments are simulated, and no real data is collected.

## The problem

Long waiting lines waste hours of people's time and make institutions look slow. Rradha + lets people wait wherever they want and only show up when it matters.

## Features

**For citizens**
- Pick an institution and a service, then take a ticket
- Live queue view: who is being served now, how many people are ahead, estimated wait
- Notification threshold: get notified when 1 to 10 people remain ahead of you
- Choose channels per ticket: push, email or SMS
- Postpone your turn by 2 positions (members only)
- Personal stats: time saved, tickets completed, SMS spend

**For institutions**
- Live dashboard with the current number, people waiting and a "Call next" button
- Premium analytics: average wait by hour, day-and-hour heatmap, no-show rate, satisfaction score, per-service breakdown and staffing recommendations

## Business model (simulated)

| Plan | Audience | Price | Includes |
| --- | --- | --- | --- |
| Free | Citizens | 0 L | 1 active ticket, free push and email, SMS at 5 L each (micro-payment) |
| Member | Citizens | 99 L / month | Up to 3 active tickets, unlimited SMS, postpone your turn |
| Base | Institutions | 0 L | Digital queue, live dashboard, automatic notifications |
| Premium | Institutions | 4,900 L / month | Full analytics, heatmap, staffing recommendations |
| Network | Multi-branch institutions | Custom | All branches in one panel, integrations, training |

Annual billing gives a 20% discount.

## Tech

- Plain HTML, CSS and JavaScript in a single file, no frameworks or build step
- Hash-based routing between four views
- Simulated live queue engine that runs in the browser
- Responsive layout with bottom navigation on phones
- Automatic light and dark theme
- Accessible controls: labels, focus states and reduced-motion support
- Settings (plan, stats) saved in the browser with `localStorage`

## Run it locally

Download `index.html` and open it in any modern browser.

## Roadmap

- Real backend with accounts and persistent tickets
- Real push, email and SMS delivery
- Payment provider integration
- Institution onboarding and multi-branch support
- Albanian and English language switch

## Author

Built by Ervin as a portfolio project.
