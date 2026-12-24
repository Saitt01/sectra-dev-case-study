# Case Study: Sectra Dev

A white-label SaaS for security scanning. Web agencies and freelancers could point it at a client's domain, run professional vulnerability scans, have the results turned into a client-ready report by AI, put their own brand on it, and resell it.

It was live for a while and is now retired. This is a write-up of what it was and how it worked. The code is private. Built AI-assisted, more on what that means at the end.

## The problem I was solving

Small web agencies and freelancers get asked "is my site secure?" all the time. Most of them can't answer it well: they don't have the time, the tools, or the skills to run a real scan, read the output of nmap or WPScan, and turn it into something a client understands.

So there was a gap. The big security platforms are built (and priced) for enterprises. The small guys had nothing in their budget. Sectra sat in that gap: it gave a freelancer the output of a professional scan, already written up and branded, for a price that made sense for a one-person shop. They run one scan and resell the report to their client. The hard technical part is hidden behind a button.

## What it looked like

The agency logs in and sees their domains, how many scans they have left on their plan, and any critical findings that need attention.

![Dashboard](screenshots/dashboard.png)

They pick a domain and choose what kind of scan to run. There were five, each one a different tool under the hood:

- **Spectra** > WordPress (WPScan): core/plugin/theme CVEs, user enumeration, exposed sensitive files, weak config
- **Phantom** > network (Nmap): open ports, service and version detection, OS fingerprinting, vuln scripts
- **Cipher** > SSL/TLS and HTTP security headers: certificate, obsolete protocols, missing protection headers
- **Recon** > subdomain discovery: to find forgotten assets and exposed admin panels
- **Vector** > web application: exposed directories, sensitive files, common misconfigurations

![Scan types](screenshots/scan-types.png)

## The part that actually mattered: the AI layer

Running the tools is the easy part. Nobody pays for raw nmap output, it's unreadable to a client.

The real product was the translation. After a scan, the raw output goes to Claude with a specific job:

- rewrite the technical findings in language a client understands
- give the site a security score from 0 to 100
- classify every finding by priority (critical / high / medium / low)
- for each one: what it is, the real-world risk, and how to fix it

That's what turns a wall of scanner text into something an agency can hand to a client. Here's a scan result, with the AI-written executive summary at the top:

![Report](screenshots/report.png)

This was also the part I spent the most time on. Not building it, integrating it: figuring out what to actually ask the model, how to feed it the raw output, and how to get a result that was consistent and genuinely readable instead of generic. That's the difference between a toy and something actually worth paying for.

## White-label and the business model

The whole point was reselling, so the branding and the plans were a real part of the product, not an afterthought.

- **Branding** (Agency plan): the agency sets its own company name, logo, brand colours, report font and a custom closing message. The PDF comes out looking like theirs, not mine.
- **Sharing**: every report has a public share link with a unique token, so the agency sends the client a URL instead of an attachment.
- **Plans**: Trial, Solo, Agency and Custom, handled with Stripe. Each plan gates how many domains and scans you get, history retention, scheduling, and whether branding and sharing are on.
- **Custom plans** carried full Italian invoicing details (VAT, fiscal code, SDI, PEC, company data), because it was aimed at Italian businesses, which need a proper invoice.

There were also **scheduled scans** (run a scan weekly on a domain, automatically) and alerts on critical findings, so an agency could keep a client's site monitored instead of scanning once and forgetting.

## Behind the scenes: the admin side

This is the part that doesn't show up in a demo, but it's where a lot of the real work was.

- **Admin panel**: overview, users, all scans, plan configuration, costs, and support. From there I could see everything running and tune the product without touching the database.
- **Configurable plans**: limits and prices for each plan live in the database and are editable from the admin panel, not hardcoded. So I could change what Trial or Agency offered without a redeploy.
- **API cost tracking**: every scan records how much it cost me in API tokens (the AI call). That meant I always knew the margin per scan, which matters a lot when the product runs on paid AI calls.
- **Internal ticketing**: a user could open tickets from inside the app (bug, feature request, support, a problem with a specific scan, or a request for a custom plan). I replied from the admin panel, and the status moved OPEN to CLOSED. A small built-in support system instead of bouncing everything to email.

## How it's built (short version)

The core is an async, queue-based pipeline, because a scan takes minutes and you can't hold an HTTP request open that long.

1. The user clicks Scan. The API creates the scan, pushes a job to the queue, and responds right away.
2. A separate worker container picks up the job: it runs the scanner(s), sends the raw output to the AI, then renders the PDF.
3. The scan moves through its states (queued, running, analysing, completed) and the UI shows the score, findings and PDF when it's ready.

Running the scanners in their own worker container (with Nmap and Chromium baked in) keeps the web app responsive and isolates the heavy, slow, and slightly dangerous work. The two sides talk through a Redis queue.

**Stack:** Next.js, React, Tailwind, Clerk (auth), PostgreSQL + Prisma, BullMQ on Redis (queue), Claude Sonnet (AI), WPScan + Nmap (scanners), Puppeteer (PDF), Stripe (payments), Docker, Railway.

## How I built it, honestly

This project is also the story of how my way of building changed.

I started it a while back, before AI was what it is now, with simple Python scripts and the ChatGPT API, just to see if I could parse scanner output and get a model to summarise it. When Claude got good, I rebuilt the whole thing properly as the SaaS you see here, AI-assisted the whole way.

So I'm being straight about it: I'm not the one hand-writing this code, and I won't pretend I can walk you through every technical choice under the hood. What's mine is everything around that. The idea, and the problem it solved. Deciding what to build and what to leave out. What the report had to read like so a client would actually get it. Making it white-label and resellable, with plans and billing that made sense. Knowing the cost per scan so the numbers worked. And pushing it, night after night, from a few Python scripts into something that ran end to end. I drove the AI, I made the product calls, and I shipped it. That's mine, start to finish.. the thinking, not the typing.

## Closing

After testing the market for a few months since launch (February 2026), I decided to shut it down.

To me this was never what a lot of people would write off as "just a vibecoded project". It's a story. One that started even before I landed my first role in cybersecurity.. my first tests, the first time I really got my hands on these tools instead of only through a command line. This project is nights and weekends in front of the computer chasing a goal, after work, after long and heavy days.

For me it's proof that with the tools we have now, what used to feel so far out of reach is suddenly a lot closer. And the biggest lesson it taught me is one: validate the market before you build the whole ecosystem.
