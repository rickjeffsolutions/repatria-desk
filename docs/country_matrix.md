# Country Documentation Matrix — RepatriaDesk v2.11

> last updated: sometime in May I think. maybe April. Kenji touched this in March so check with him if something looks wrong
> CANONICAL SOURCE: this file. not the Notion page. not the spreadsheet Fatima made. THIS FILE.

---

## How to Read This

Each country gets a profile block. Fields are:

- **Status**: `stable` / `volatile` / `broken` / `unknown` (unknown means nobody has tested it since we added it, which is a problem, I know)
- **Avg processing time**: calendar days, not business days. learned that the hard way. CR-2291.
- **Required docs**: what we currently send through the `docbundle` pipeline
- **Pain level**: 1-5. 5 means it has personally made me cry.
- **Notes**: where I dump everything that doesn't fit

We support 47 countries. This file covers all of them. If you're adding a country, add it HERE FIRST then update `config/country_profiles.json`. Do not do it the other way around. Artur did that twice and it caused the March incident.

---

## Tier 1 — Western Europe (mostly fine)

### 🇩🇪 Germany
- **Status**: stable
- **Avg processing time**: 18 days
- **Required docs**: death certificate (apostilled), passport copy, consular notification form DE-7b, next-of-kin declaration
- **Pain level**: 2
- **Notes**: Standesamt rules changed February 2024, we updated the template but only for new cases. Old cases opened before Feb 14 still use the legacy DE-6c form. There's a flag in the DB (`legacy_de_form`) that handles this. Do NOT remove that flag, it affects ~340 active cases. JIRA-8012.

### 🇫🇷 France
- **Status**: volatile
- **Avg processing time**: 22 days
- **Required docs**: acte de décès, livret de famille (if applicable), procuration notariée, form CERFA 15824\*01
- **Pain level**: 3
- **Notes**: The CERFA form number changes every goddamn year. We hardcoded it. That was a mistake. TODO: make this configurable before next January. Also the Paris consulate is on a 6-week paper backlog as of June 2026, adjust customer comms accordingly. Spoke to Véronique at the embassy last month, she said "c'est normal" which... okay.

### 🇬🇧 United Kingdom
- **Status**: stable
- **Avg processing time**: 12 days
- **Required docs**: death certificate (England/Wales/Scotland all different — see below), coroner release form if applicable, FCO apostille
- **Pain level**: 2
- **Notes**: Scotland uses a different registrar system than England/Wales. Northern Ireland is ALSO different. We have three separate form paths for this, see `uk_jurisdiction` field. Do not merge them. Someone suggested merging them in code review and I almost quit.

### 🇪🇸 Spain
- **Status**: volatile
- **Avg processing time**: 25–40 days (huge variance, depends on region)
- **Required docs**: certificado de defunción, NIE/TIE if resident, consular registration proof
- **Pain level**: 3
- **Notes**: Catalonia, Basque Country, and the Canary Islands all have slightly different municipal requirements. The Canarias thing specifically has been broken since October and I haven't had time to fix it. Ticket #441. Also summer months add 10+ days minimum, warn customers of this in June-August.

### 🇮🇹 Italy
- **Status**: stable (surprisingly)
- **Avg processing time**: 21 days
- **Required docs**: atto di morte, dichiarazione sostitutiva, apostille from Prefettura
- **Pain level**: 2
- **Notes**: Was worse. They digitized the Prefettura system in 2023 and it actually works now. I don't trust it. Still works though.

### 🇳🇱 Netherlands
- **Status**: stable
- **Avg processing time**: 10 days
- **Required docs**: overlijdensakte, identity documents, uittreksel uit de Basisregistratie Personen
- **Pain level**: 1
- **Notes**: Honestly one of the best systems we work with. Their digitization is real. Takes 10 days because of the cremation window requirement not because of paperwork. MVP country.

### 🇵🇹 Portugal
- **Status**: stable
- **Avg processing time**: 16 days
- **Required docs**: certidão de óbito, BI/CC copy, consular involvement varies by municipality
- **Pain level**: 2
- **Notes**: Azores and Madeira technically count as separate consular zones. They don't act differently in practice but the forms say they might. Nobody has raised an issue yet. Probably fine. 아마도.

### 🇧🇪 Belgium
- **Status**: stable
- **Avg processing time**: 14 days
- **Required docs**: acte de décès / overlijdensakte (depends on region), apostille
- **Pain level**: 2
- **Notes**: French/Dutch/German community thing is an administrative nightmare on paper but in practice nobody in the communes checks which language variant you submitted. Don't tell anyone I said that.

### 🇨🇭 Switzerland
- **Status**: stable
- **Avg processing time**: 11 days
- **Required docs**: Todesschein, Auszug Zivilstandsregister, Heimatschein if Swiss national
- **Pain level**: 1
- **Notes**: Expensive country to repatriate FROM because funeral homes there charge insane fees. Not our problem technically but customers always complain to us about it. Added FAQ entry.

### 🇦🇹 Austria
- **Status**: stable
- **Avg processing time**: 15 days
- **Required docs**: Sterbeurkunde, apostille, Bestattungsunternehmen confirmation
- **Pain level**: 1
- **Notes**: Fine. Works. Nothing to report. Good country. Moving on.

---

## Tier 2 — Rest of Europe (it varies)

### 🇬🇷 Greece
- **Status**: volatile
- **Avg processing time**: 30–60 days
- **Required docs**: ληξιαρχική πράξη θανάτου, apostille from Ministry of Interior, consular endorsement
- **Pain level**: 4
- **Notes**: The apostille office in Athens has had the same 3-week backlog since I started this company. It has never cleared. Islands are worse. Rhodes specifically — blocked since March 14 on a case involving a Dutch national. Emailed the consulate 4 times. Kenji called them. Nothing. #528.

### 🇵🇱 Poland
- **Status**: stable
- **Avg processing time**: 19 days
- **Required docs**: akt zgonu, apostille, tłumaczenie przysięgłe (sworn translation)
- **Pain level**: 2
- **Notes**: Translation requirement is real and non-negotiable. We outsource to Radosław's team in Warsaw, turnaround is 2 business days. Budget it into the timeline.

### 🇨🇿 Czech Republic
- **Status**: stable
- **Avg processing time**: 17 days
- **Required docs**: úmrtní list, apostille, consular confirmation
- **Pain level**: 2

### 🇭🇺 Hungary
- **Status**: volatile
- **Avg processing time**: 28 days
- **Required docs**: halotti anyakönyvi kivonat, apostille, foreign language declaration
- **Pain level**: 3
- **Notes**: System changed in late 2024, we updated the integration but I'm not 100% sure the apostille path is right for non-EU repatriation. Nobody has tested it. TODO: test with a real case or a sandbox if they even have one (they don't, I checked, they don't).

### 🇷🇴 Romania
- **Status**: volatile
- **Avg processing time**: 35 days
- **Required docs**: certificat de deces, apostille, declaratie notariala
- **Pain level**: 3
- **Notes**: Notarial declaration requirement is new as of Q1 2025. We added it. But the old form was still being served to some users until June because of a caching bug. JIRA-9103. Patched now.

### 🇧🇬 Bulgaria
- **Status**: unknown
- **Avg processing time**: ???
- **Required docs**: акт за смърт, apostille — I think that's it??
- **Pain level**: unknown
- **Notes**: We added Bulgaria in November and have had exactly one case go through it. It worked. Sample size of 1. I'm leaving this as unknown until we have more data. Ask Dmitri about this, he handled the one case.

### 🇷🇸 Serbia
- **Status**: stable
- **Avg processing time**: 24 days
- **Required docs**: izvod iz matične knjige umrlih, apostille (Serbia is Hague Convention), consular fee receipt
- **Pain level**: 2

### 🇺🇦 Ukraine
- **Status**: broken
- **Avg processing time**: indeterminate
- **Required docs**: свідоцтво про смерть — where available
- **Pain level**: 5
- **Notes**: Obviously. We're doing what we can on a case-by-case basis. No automated flow. All Ukraine cases go to the manual queue and Fatima handles them personally. Do not automate. Do not send through the standard pipeline. Flag immediately on intake with `country_override: MANUAL_UA`. This is load-bearing, do not change this without talking to me.

### 🇹🇷 Turkey
- **Status**: volatile
- **Avg processing time**: 21–45 days
- **Required docs**: ölüm belgesi, nüfus müdürlüğü onayı, apostille, sometimes a second apostille (yes, really)
- **Pain level**: 4
- **Notes**: The double apostille thing happens when the repatriation destination country doesn't recognize Turkish apostilles from certain provinces. Istanbul is fine. Ankara is fine. Anywhere that isn't Istanbul or Ankara is a lottery. We have a manual check in the intake form for destination country + Turkish province combination. It was hand-coded by me at 1am and I am not proud of it but it works. вроде бы.

---

## Tier 3 — Middle East & North Africa

### 🇦🇪 UAE
- **Status**: stable
- **Avg processing time**: 8 days
- **Required docs**: شهادة الوفاة, Emirates ID or passport copy, NOC from employer if applicable, Ministry of Health clearance
- **Pain level**: 2
- **Notes**: Fast if you know the system. MOHAP clearance can be done same-day sometimes. The NOC requirement for employed expatriates catches people off guard — we added a flag on intake (`ae_employed_expat`) that triggers the extra docs checklist. Relatively clean process.

### 🇸🇦 Saudi Arabia
- **Status**: volatile
- **Avg processing time**: 30–50 days
- **Required docs**: وثيقة الوفاة, Iqama copy, employer release (mandatory), Ministry of Foreign Affairs attestation, sometimes Sharia court documentation
- **Pain level**: 4
- **Notes**: Everything goes through the employer when the deceased was on a work visa. Everything. Even if the family wants to make independent arrangements. It cannot be worked around. Customers do not understand this and there are always fights. The Sharia court docs are required in intestate cases and vary by the deceased's home country — we have partial logic for this for Pakistani, Indian, and Egyptian nationals. Other nationalities go manual. This needs to be expanded. #667, blocked since June 15.

### 🇪🇬 Egypt
- **Status**: stable
- **Avg processing time**: 20 days
- **Required docs**: شهادة الوفاة, قيد وفاة من السجل المدني, apostille from Egyptian Foreign Ministry, consular legalization
- **Pain level**: 3
- **Notes**: Two separate document tracks: one for deaths in Cairo/Alexandria, one for deaths in other governorates. The governorate track is slower by about 10 days. We auto-detect this from the death address field. If address is missing or malformed the system defaults to the slower track, which is the safe choice.

### 🇲🇦 Morocco
- **Status**: stable
- **Avg processing time**: 18 days
- **Required docs**: عقد الوفاة, apostille from Ministère de la Justice, consular endorsement
- **Pain level**: 2
- **Notes**: French documents are accepted alongside Arabic. Bilingual output from our system, implemented properly. One of the cleaner integrations.

### 🇩🇿 Algeria
- **Status**: volatile
- **Avg processing time**: 35–60 days
- **Required docs**: شهادة الوفاة, apostille, extrait d'acte de décès
- **Pain level**: 4
- **Notes**: Consular response times from the Algerian embassies are the main bottleneck. Some embassies are fine. The London one specifically is very slow. The Paris one is fast but only processes on Tuesdays and Thursdays. I'm not joking. We warn customers about this in the comms flow now. Added after 6 complaints in Q4 2025.

### 🇹🇳 Tunisia
- **Status**: stable
- **Avg processing time**: 22 days
- **Required docs**: شهادة الوفاة, apostille, fiche familiale if applicable
- **Pain level**: 2

### 🇱🇧 Lebanon
- **Status**: broken
- **Avg processing time**: unknown
- **Required docs**: شهادة الوفاة — when obtainable
- **Pain level**: 5
- **Notes**: The civil registry situation is genuinely unstable. Depending on where in Lebanon the death occurred, the documentation path varies enormously and sometimes the relevant municipality doesn't exist or isn't functioning. We have 4 active cases that have been in limbo for over 90 days. Everything goes to manual queue. Consult with me before touching any Lebanon case. // لا تلمس هذا

### 🇮🇱 Israel / 🇵🇸 Palestinian Territories
- **Status**: volatile (handled separately in the system but documented together here)
- **Pain level**: 5
- **Notes**: This entire entry is a legal review situation. See the internal legal notes in Notion (not here, there). The jurisdictional questions are real and ongoing. Petra from legal is the contact. Do not touch these intake flows without her sign-off. She will find out and she will be upset.

### 🇯🇴 Jordan
- **Status**: stable
- **Avg processing time**: 16 days
- **Required docs**: شهادة الوفاة, الوزارة الداخلية endorsement, apostille
- **Pain level**: 2
- **Notes**: Clean. Works. Good embassy staff in most EU cities.

---

## Tier 4 — South & Southeast Asia

### 🇮🇳 India
- **Status**: volatile
- **Avg processing time**: 25–45 days
- **Required docs**: death certificate (state-issued), apostille from MEA, police NOC if unnatural death, NOC from local municipality
- **Pain level**: 4
- **Notes**: State-by-state variance is the killer here. Maharashtra ≠ Tamil Nadu ≠ Uttar Pradesh. We have 28 state profiles internally. The MEA apostille is technically standard but in practice some states require additional attestations from their own ministry before it reaches MEA. We built a decision tree for this. It's in `logic/india_apostille_path.js` and it's 340 lines long and I'm sorry. Also: cremation repatriation vs body repatriation are completely different pipelines. Body requires embalming certificate + sealed container certification. Cremation requires urns declaration + sometimes customs clearance from the destination. Both paths must be selected at intake.

### 🇵🇰 Pakistan
- **Status**: stable
- **Avg processing time**: 20 days
- **Required docs**: وفات سرٹیفیکیٹ, NADRA family registration copy, Embassy attestation, local UC death certificate
- **Pain level**: 3
- **Notes**: NADRA integration is a dream that has not yet become reality. We do this manually. The UC (Union Council) certificate requirement trips up overseas Pakistani families every single time because they don't know what it is. We added an explainer video. Artur made it. It's... fine.

### 🇧🇩 Bangladesh
- **Status**: stable
- **Avg processing time**: 22 days
- **Required docs**: মৃত্যু সনদ, union parishad certificate, embassy NOC, repatriation permit
- **Pain level**: 3
- **Notes**: The union parishad certificate requirement is similar to the Pakistani UC cert problem. Families abroad don't know what to get. We send a template now. Works okay.

### 🇱🇰 Sri Lanka
- **Status**: stable
- **Avg processing time**: 18 days
- **Required docs**: death certificate, Divisional Secretariat endorsement, airport/customs clearance
- **Pain level**: 2

### 🇵🇭 Philippines
- **Status**: stable
- **Avg processing time**: 15 days
- **Required docs**: PSA death certificate, DFA authentication, POLO clearance if OFW, transit permits
- **Pain level**: 3
- **Notes**: The OFW (overseas Filipino worker) track is separate and actually has government support structures behind it. OWWA involvement in some cases. This is one of the few countries where the government has built infrastructure for this specific situation. We integrated with their checklist. POLO offices vary in responsiveness by city.

### 🇮🇩 Indonesia
- **Status**: volatile
- **Avg processing time**: 28–50 days
- **Required docs**: akta kematian, apostille from Kemenkumham, konsular endorsement
- **Pain level**: 3
- **Notes**: Kemenkumham (Ministry of Law and Human Rights) apostille process is theoretically 5 days. In practice it's 2–4 weeks depending on the office. Bali-specific cases often involve tourist deaths and have additional police documentation requirements. We have a `bali_tourist_death` flag in the intake form. Yes this is specific enough to need its own flag. Trust me.

### 🇲🇾 Malaysia
- **Status**: stable
- **Avg processing time**: 12 days
- **Required docs**: surat perakuan kematian, JPN endorsement, apostille
- **Pain level**: 2
- **Notes**: One of the faster Asian tracks. JPN (Jabatan Pendaftaran Negara) is actually pretty digital now.

### 🇹🇭 Thailand
- **Status**: stable
- **Avg processing time**: 14 days
- **Required docs**: ใบมรณะบัตร, apostille, district office endorsement, police report (if unnatural)
- **Pain level**: 2
- **Notes**: Tourist death volume is high relative to resident death volume. This shapes the process — Thai authorities are unfortunately very practiced at this. Unnatural death cases require a police report which adds 3–7 days.

### 🇻🇳 Vietnam
- **Status**: volatile
- **Avg processing time**: 35 days
- **Required docs**: giấy chứng tử, xác nhận từ Bộ Ngoại giao, consular legalization
- **Pain level**: 3
- **Notes**: The Foreign Ministry legalization step has no online portal. It is a physical queue. We have a local partner in Hanoi (Thu Hương's firm) who handles submissions. If she's on vacation the timeline blows out by 2 weeks. She takes vacation in August. Plan accordingly. 주의: 8월 예약 조심.

---

## Tier 5 — Sub-Saharan Africa

### 🇳🇬 Nigeria
- **Status**: volatile
- **Avg processing time**: 30–60 days
- **Required docs**: death certificate (state-issued, varies by state), National Population Commission certificate, apostille from Federal Ministry of Foreign Affairs, police report if applicable
- **Pain level**: 4
- **Notes**: Lagos vs other states is like working with two different countries. NPC certificate is required but NPC offices in some states are understaffed and can add 2–3 weeks. Apostille path goes through Abuja regardless of where the death occurred. We have a local agent in Abuja for document runs. Contact info in the internal ops doc.

### 🇬🇭 Ghana
- **Status**: stable
- **Avg processing time**: 20 days
- **Required docs**: burial permit, Births and Deaths Registry certificate, apostille, consular endorsement
- **Pain level**: 2
- **Notes**: Burial permit is required BEFORE the death certificate. This surprises families. We explain this in the Ghana-specific onboarding email. The sequence matters.

### 🇰🇪 Kenya
- **Status**: stable
- **Avg processing time**: 18 days
- **Required docs**: death certificate (Civil Registration), apostille from State Department of Foreign Affairs, police abstract
- **Pain level**: 2

### 🇿🇦 South Africa
- **Status**: stable
- **Avg processing time**: 15 days
- **Required docs**: BI-1663 death certificate, DHA endorsement, apostille from DIRCO
- **Pain level**: 2
- **Notes**: DIRCO apostilles are usually fast. DHA (Department of Home Affairs) is the wildcard — their systems go down. We have a note in the status dashboard that shows DHA system status via their public API. That API has been returning 503 errors since May 2. Ticket raised. No response. // waarom werkt niks

### 🇪🇹 Ethiopia
- **Status**: unknown
- **Avg processing time**: ???
- **Required docs**: unclear
- **Pain level**: unknown
- **Notes**: Added to the supported country list in March because a customer asked. We have not successfully completed a case. The intake form works but downstream document processing is all manual. This should not have been listed as supported. Fixing this label is on my list. #509.

---

## Tier 6 — Americas

### 🇺🇸 United States
- **Status**: stable
- **Avg processing time**: varies wildly by state, average 14 days
- **Required docs**: state-issued death certificate, county/city vital records copy, apostille from Secretary of State (state-specific)
- **Pain level**: 3
- **Notes**: 50 states, 50 apostille processes. We handle it but it's not elegant. The `us_state` field in intake drives the entire flow. California apostille is ~5 days. Some rural states can be 3 weeks. The federal apostille path (for US federal documents, not state) is totally different and we have handled exactly two cases using it. Notes are in the wiki.

### 🇲🇽 Mexico
- **Status**: volatile
- **Avg processing time**: 25 days
- **Required docs**: acta de defunción (Registro Civil), apostille from SRE, consular involvement
- **Pain level**: 3
- **Notes**: SRE apostille requires an in-person submission in the relevant state capital. We use courier partners. Reliability varies. Mexico City is fine. Oaxaca and Chiapas are slow. Seasonal tourist deaths spike in December/January in coastal states (Quintana Roo, Jalisco) and our volumes reflect this.

### 🇧🇷 Brazil
- **Status**: volatile
- **Avg processing time**: 30–55 days
- **Required docs**: certidão de óbito, apostille from CNJ (Conselho Nacional de Justiça), consular legalization
- **Pain level**: 4
- **Notes**: Brazil's CNJ centralized apostille in 2016 and it's theoretically better but in practice any complexity (contested identity, rural death address, unusual nationality combinations) adds weeks. Rio vs São Paulo vs Nordeste are functionally different experiences. Remote areas in the Amazon region are a separate protocol entirely and we handle them on a pure manual basis. Todo: document the manual protocol. It currently lives in Kenji's head.

### 🇦🇷 Argentina
- **Status**: stable
- **Avg processing time**: 22 days
- **Required docs**: acta de defunción, apostille (Argentina is Hague), consular endorsement
- **Pain level**: 2
- **Notes**: Stable now. Was volatile in 2024 due to admin reorganization in Registro Civil. Seems to have settled. The economic situation sometimes affects the logistics partners we use for in-country document runs but hasn't broken the process yet.

### 🇨🇴 Colombia
- **Status**: stable
- **Avg processing time**: 18 days
- **Required docs**: registro de defunción, apostille from SRE Cancillería, consular stamp
- **Pain level**: 2

### 🇨🇱 Chile
- **Status**: stable
- **Avg processing time**: 15 days
- **Required docs**: certificado de defunción, apostille from Ministerio de Relaciones Exteriores
- **Pain level**: 1
- **Notes**: Genuinely one of the smoothest country docs in LATAM. Their digitization is real. Respect.

---

## Tier 7 — East Asia & Pacific

### 🇯🇵 Japan
- **Status**: stable
- **Avg processing time**: 17 days
- **Required docs**: 死亡届 receipt, 死亡診断書, apostille from MOFA, 火葬許可証 if cremated
- **Pain level**: 2
- **Notes**: Cremation is almost universal in Japan (98%+ of deaths). The 火葬許可証 (cremation permit) is the key document for repatriating ashes. The process for repatriating remains intact is longer and involves more police coordination. We have both paths. The Japanese bureaucracy is slow but predictable, which is actually nice to work with.

### 🇰🇷 South Korea
- **Status**: stable
- **Avg processing time**: 12 days
- **Required docs**: 사망진단서, 기본증명서 from 가족관계등록부, apostille from MOFA
- **Pain level**: 1
- **Notes**: Very clean system. MOFA apostille is fast. Their family registry system (가족관계등록부) is actually useful for establishing next-of-kin quickly. Wish more countries had this.

### 🇨🇳 China
- **Status**: volatile
- **Avg processing time**: 40–70 days
- **Required docs**: 死亡证明, 公证书, 外事办 approval, Ministry of Foreign Affairs legalization (NOT apostille — China is not Hague Convention)
- **Pain level**: 5
- **Notes**: China is NOT part of the Hague Apostille Convention. Everything goes through the legalization chain: notarization → provincial foreign affairs office → Ministry of Foreign Affairs. Each step is sequential and manual. For repatriation OUT of China, add customs and exit permit requirements. This is our most complex country profile. I am not exaggerating. The 外事办 office varies by province and some are significantly slower. Shanghai and Beijing are fast. Inland provinces — variable. We have a provincial lookup table: `config/china_waishi_offices.json`. It was last updated in January. Check if it's still accurate before any non-coastal case.

### 🇦🇺 Australia
- **Status**: stable
- **Avg processing time**: 10 days
- **Required docs**: death certificate (BDM, state-specific), apostille from DFAT, state coroner release if applicable
- **Pain level**: 2
- **Notes**: Each state has its own BDM (Births, Deaths and Marriages registry). Same as the US problem but only 8 territories to deal with. DFAT apostille is fast (1–2 days online). Smooth country.

### 🇳🇿 New Zealand
- **Status**: stable
- **Avg processing time**: 9 days
- **Required docs**: death certificate from DIA, apostille, consular endorsement if required by destination
- **Pain level**: 1
- **Notes**: Fastest apostille process we work with. DIA has same-day online apostilles for digitally registered deaths. 最速. Great.

---

## Frequently Breaking Countries (Hall of Shame)

Countries that have broken our flow or required emergency fixes in the last 18 months:

| Country | Last break | Reason | Fixed? |
|---------|-----------|--------|--------|
| Greece | Mar 2026 | Apostille office system migration | Partially |
| Saudi Arabia | Feb 2026 | New employer release requirement | Yes |
| China | Jan 2026 | 外事办 restructuring in 3 provinces | Mostly |
| Brazil | Nov 2025 | CNJ certificate format change | Yes |
| Romania | Sep 2025 | Notarial declaration added | Yes |
| Vietnam | Aug 2025 | Thu Hương on vacation (not a bug) | Seasonal |
| Turkey | Jul 2025 | Double apostille surprise | Yes (ish) |
| France | Jun 2025 | CERFA form number change | Yes |

---

## Countries We Probably Should Support But Don't

(requests from customers, not yet implemented)

- **Iran** — legal complexity from our end, not just docs. Not soon.
- **Russia** — same. Probably never under current situation.
- **Myanmar** — requested twice. Civil registry access unclear.
- **Yemen** — requested once. Not feasible right now.
- **Afghanistan** — similar to Yemen. Manual-only if we ever do it.
- **Cuba** — actually might be doable, someone look into this. #712

---

## Notes for Developers

The source of truth for machine-readable country config is `config/country_profiles.json`. This file is for humans.

If there's a conflict between this file and the JSON, the JSON wins for the code but come talk to me because probably I updated one and forgot the other.

The `country_code` field in the DB uses ISO 3166-1 alpha-2 except for a few legacy cases we inherited from v1:
- `UK` instead of `GB` (yes this is wrong, no we haven't fixed it, JIRA-5501, open since 2023)
- `PS` for Palestinian Territories (correct per ISO but we had `PL` in v1 which obviously collided with Poland, fun times)

If you're reading this at 3am because something broke: the `country_override` flags are in `config/manual_overrides.json` and they take precedence over everything. Start there.

— Marcus

*last meaningful update: June 2026. touched by Kenji in April but he just fixed a typo.*