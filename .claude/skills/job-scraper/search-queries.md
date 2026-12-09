# Search Queries for Job Scraper

<!-- Randy Guzman — Salesforce / Health Cloud / Product Owner — medical industry focus -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. None ship with AI Job Search: copy the ones for your market from [community-portals](https://github.com/ai-job-search-dev/community-portals) (e.g. `linkedin-search`, `freehire-search` under `portals/global/`), or build one with `/add-portal`. You do **not** need a matching `site:` line below for those CLIs to run.

**Freehire.me** was flagged as a strong contender. Check [community-portals/portals/global/](https://github.com/ai-job-search-dev/community-portals/tree/main/portals/global/) for a `freehire-search` skill; if one exists, copy it to `.agents/skills/` and run `/add-portal`. If not, the WebSearch fallback below covers it.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

**Language scope:** Queries are written in both English (US market) and Spanish (Spain market). Randy works fluently in both. See `04-job-evaluation.md`'s Language Gate for how language requirements in postings are evaluated.

## Search Sites

Primary:
- **linkedin.com/jobs** — global; filter by Remote / Charlotte NC / Spain
- **freehire.me** — flagged as strong contender; install CLI via community-portals if available
- **indeed.com** — US market
- **indeed.es** — Spain market
- **infojobs.net** — Spain's largest job board (Spanish-language postings)

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for healthcare/health tech companies

## Query Categories

### Priority 1: Salesforce Health Cloud Administration & Architecture

The core role type — Health Cloud administration and Salesforce architecture in a medical/healthcare organization. Same underlying function may appear as "Administrator", "Architect", "Manager", or "Specialist" depending on company size.

#### Plain terms (portal CLIs)

```
Salesforce Health Cloud Administrator
Senior Salesforce Administrator healthcare
Salesforce Application Architect
Salesforce Data Architect healthcare
Health Cloud Administrator
Salesforce Architect health
Senior Salesforce Admin medical
```

#### Spanish — plain terms (portal CLIs)

```
Administrador Salesforce Health Cloud
Arquitecto Salesforce salud
Senior Salesforce Administrator salud
Salesforce Health Cloud especialista
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Salesforce Health Cloud" Administrator remote
site:linkedin.com/jobs "Health Cloud" Salesforce Architect remote
site:linkedin.com/jobs "Salesforce Administrator" healthcare remote
site:linkedin.com/jobs "Salesforce Application Architect" health remote
site:indeed.com "Salesforce Health Cloud" Administrator remote
site:freehire.me Salesforce Health Cloud Administrator
site:linkedin.com/jobs "Administrador Salesforce" salud Spain
site:infojobs.net Salesforce Health Cloud Administrator España
site:infojobs.net Arquitecto Salesforce salud
site:evolent.com/careers Salesforce
site:evolent.com/careers "Health Cloud"
site:agilonhealth.com/careers Salesforce
site:accolade.com/careers Salesforce
site:premera.com/careers Salesforce
site:jobs.cvshealth.com Salesforce
site:jobs.cvshealth.com "Health Cloud"
site:epic.com/careers Salesforce
site:coherehealth.com/careers Salesforce
site:lumeris.com/careers Salesforce
site:reveleer.com/careers Salesforce
site:commure.com/careers Salesforce
site:fabric.inc/careers Salesforce
site:healthcatalyst.com/careers Salesforce
site:innovaccer.com/careers Salesforce
site:bamboohealth.com/careers Salesforce
site:cadencehealth.com/careers Salesforce
site:lightbeamhealth.com/careers Salesforce
site:lumahealth.com/careers Salesforce
site:centaurihs.com/careers Salesforce
site:clarifyhealth.com/careers Salesforce
```

### Priority 2: Senior Salesforce Product Owner — Healthcare

Product ownership within a Salesforce/healthcare organization. Titles vary: "Product Owner", "Product Manager", "Platform Product Owner", "Salesforce Product Manager".

#### Plain terms (portal CLIs)

```
Salesforce Product Owner healthcare
Senior Product Owner Health Cloud
Product Manager Salesforce health
Salesforce Platform Product Owner
Product Owner clinical informatics
```

#### Spanish — plain terms (portal CLIs)

```
Product Owner Salesforce salud
Senior Product Owner plataforma Salesforce
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "Salesforce" "Product Owner" healthcare remote
site:linkedin.com/jobs "Health Cloud" "Product Owner" remote
site:linkedin.com/jobs "Product Owner" Salesforce medical remote
site:indeed.com "Salesforce Product Owner" healthcare remote
site:infojobs.net "Product Owner" Salesforce salud Spain
```

### Priority 3: Clinical Informatics / Healthcare Technology (Salesforce adjacent)

Roles where Salesforce expertise is an advantage but the job title is domain-focused. Includes clinical operations, care management technology, and health IT platform roles.

#### Plain terms (portal CLIs)

```
Clinical Informatics Salesforce
Health Cloud specialist
Care management platform administrator
Healthcare CRM administrator
Clinical operations technology
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs "clinical informatics" Salesforce remote
site:linkedin.com/jobs "Health Cloud" specialist healthcare remote
site:linkedin.com/jobs "CRM" administrator healthcare remote
site:indeed.com "clinical informatics" Salesforce remote
```

### Priority 4: Broader Salesforce Healthcare (wider net)

Catch-all for Salesforce roles in medical/health organizations that don't match a specific title above. **Screen carefully for consulting firms — exclude any role at a multi-client Salesforce consultancy.**

#### Plain terms (portal CLIs)

```
Salesforce healthcare
Salesforce medical
Salesforce health tech
Agentforce healthcare
```

#### WebSearch-only (`site:` fallback)

```
site:linkedin.com/jobs Salesforce healthcare "not consulting" remote
site:linkedin.com/jobs Salesforce medical administrator remote
site:indeed.com Salesforce healthcare administrator remote
site:freehire.me Salesforce healthcare
```

## Location Filter

| Tier | Locations |
|------|-----------|
| **Ideal** | Fully remote (US), Fully remote (Spain), Hybrid — Charlotte NC metro |
| **Acceptable** | Remote-first with occasional Charlotte NC travel |
| **Borderline** | Hybrid requiring weekly Charlotte NC commute from within NC |
| **Too far / flag** | In-office only outside Charlotte; relocation required |

**Spain note:** Spain roles are priced in EUR. Flag any Spain posting and ask the user to confirm acceptable salary range before scoring — the $175k USD baseline may not translate directly.

## Language Filter

Working languages: English (fluent), Spanish (fluent). See `04-job-evaluation.md`'s Language Gate.
- Postings requiring a language not declared (e.g. French, German) → excluded
- Postings in Spanish for Spain roles → fine; evaluate normally
- Postings requiring "native Spanish" when declared level is "fluent" → flag for user judgment

## Date Filter

Only include jobs posted within the last 14 days, matching `/scrape` Step 1b.3: use a supported recency filter or filter the returned publication dates client-side. A future application deadline does not bypass this discovery window; `/rank` handles deadline expiry and urgency separately after discovery. If a posting date cannot be determined, include it but flag as "date unknown".

## Consulting firm filter

Before scoring any role, check whether the employer is a Salesforce consulting firm (e.g., Accenture, Deloitte, Capgemini, Cognizant, or boutique Salesforce SIs). If the employer serves multiple clients across industries, **exclude the posting and note the reason** — this is a hard deal-breaker. Internal Salesforce teams at healthcare organizations are always fine.

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape Health Cloud" -> Priority 1 + Priority 3 queries
- "/scrape Product Owner" -> Priority 2 queries
- "/scrape Spain" -> Spanish-language queries from all priorities + Spain-specific site: filters
- "/scrape broad" -> all 4 priorities
