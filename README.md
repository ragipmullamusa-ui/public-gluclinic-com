# GluClinic — Project Showcase

[English](README.md) · [Türkçe](README.tr.md) · [العربية](README.ar.md)

A multilingual medical information website with content management, consultation inquiries and staff CRM follow-up, developed by Ideabat.

**LIVE — public site observed · Ownership pending confirmation**

![English homepage with treatment discovery and consultation actions.](screenshots/web-home-desktop-en-light.jpg)

## Challenge

The implemented product addresses two connected needs: helping visitors find relevant information in their language, and giving authorized staff a structured place to maintain that information and follow up on inquiries. No evidence was supplied about previous tools, lost leads or historical response times.

## Solution

A single web application brings together translated content, public search and inquiry forms with permission-controlled administrative modules. Related content stays connected to its department or treatment; a staff-created CRM record retains a link to the original inquiry.

## Workflow

1. Choose a language and explore departments, treatments or related articles.
2. Use search to narrow the information and open the inquiry form.
3. Select a preferred contact method and relevant treatment context.
4. The implemented backend validates and saves a submitted inquiry.
5. Authorized staff can create a linked CRM record, assign follow-up, update its status and add notes.

## Feature highlights

- **Multilingual discovery:** English, Arabic, Turkish and French share content relationships while supporting localized presentation. Arabic includes right-to-left reading.

- **Treatment and article navigation:** Directories, related content and grouped search give visitors several routes to relevant information.

- **Context-aware inquiries:** The form combines a preferred contact channel with optional department and treatment context; input-validation checks passed in this review.

- **Connected staff follow-up:** Source code links inquiries to CRM leads with assignment, statuses and notes. Authenticated production persistence was not retested.

- **Translated publishing:** Administrative resources maintain primary content and language-specific records, using transactional saves for related updates.

- **Responsive themes:** The observed public UI adapts to mobile layouts and offers a built-in dark theme.

## Engineering view

The inspected application uses custom PHP, PDO, a MySQL-compatible relational database, server-rendered HTML, layered CSS and vanilla JavaScript. Content entities have language-specific records, while inquiries can be linked to staff follow-up. Shared SEO helpers support localized URLs, metadata and sitemaps. No application source or private API specification is included here.

The public site and selected pure logic were verified in November 2026. CMS/CRM functionality is implemented in the inspected source; authenticated production writes were not exercised. The public assistant is disabled by default in the current configuration and is not advertised as an active feature. No business or clinical performance result is claimed.

## Languages and experience

English, Arabic, Turkish, French. Real public-site captures from 15 November 2026. The inquiry form is empty; no customer records are shown. Interface counts describe displayed content, not measured business results.

Arabic mobile homepage with right-to-left text and stacked actions.

![Arabic mobile homepage with right-to-left text and stacked actions.](screenshots/web-home-mobile-ar-light.jpg)

Turkish desktop homepage in the built-in dark theme.

![Turkish desktop homepage in the built-in dark theme.](screenshots/web-home-desktop-tr-dark.jpg)

Cropped empty contact-details form; no inquiry was submitted.

![Cropped empty contact-details form; no inquiry was submitted.](screenshots/web-inquiry-form-desktop-en-light.jpg)

French mobile homepage with localized navigation and inquiry actions.

![French mobile homepage with localized navigation and inquiry actions.](screenshots/web-home-mobile-fr-light.jpg)

## Project facts

- Project period: February–April 2026 (owner supplied; exact days unknown)

- Approved client display name: RAGIP MULLAMUSA

- Public web, administrative CMS/CRM and PHP backend; no native mobile or desktop deliverables

Ideabat’s development contribution is supported by the live site’s attribution and project announcement. The inspected implementation covers the public website, custom PHP backend, relational content structure and administrative CMS/CRM tools. Individual design-process milestones and team responsibilities were not supplied.

## Official links and next step

[GluClinic](https://gluclinic.com/)

All six links below were live verified on 15 November 2026. They contain existing published versions; this local candidate has not replaced them.

**Portfolio:** [English](https://ideabat.com/portfolio/gluclinic-medical-tourism-platform/) · [Türkçe](https://ideabat.com/tr/portfolio/gluclinic-medical-tourism-platform/) · [العربية](https://ideabat.com/ar/portfolio/gluclinic-medical-tourism-platform/)

**Case study:** [English](https://ideabat.com/case-study/gluclinic-patient-lead-coordination/) · [Türkçe](https://ideabat.com/tr/case-study/gluclinic-patient-lead-coordination/) · [العربية](https://ideabat.com/ar/case-study/gluclinic-patient-lead-coordination/)

## Ownership and technical review

This repository contains documentation and approved visual material, not an application source release. Presentation through Ideabat does not transfer a client's ownership. For employment, collaboration or technical-review inquiries, contact Ragıp Mullamusa through Ideabat. Access to private project source requires prior permission from the project owner and compliance with applicable confidentiality requirements. Requests are reviewed individually; source access is not guaranteed. No software license or redistribution permission is granted by this showcase.

Ragıp Mullamusa is the founder of [Ideabat](https://ideabat.com/). For relevant engineering, employment or collaboration inquiries, use [the contact page](https://ideabat.com/contact-us/) or [info@ideabat.com](mailto:info@ideabat.com).
