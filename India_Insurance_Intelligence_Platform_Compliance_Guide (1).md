# India Compliance & Regulatory Checklist

## Consumer Multi-Domain Insurance Decision-Intelligence Platform

**Prepared:** 31 October 2026\
**Jurisdiction:** India\
**Business model assumed:** Consumer-facing B2C platform; freemium;
policy-document understanding, comparison, personalized decision support
and claim-preparation assistance; phased launch across health, motor,
travel, life and home/property insurance.

> **Important legal-use notice:** This document is a product-planning
> and issue-spotting guide, not a legal opinion. It is not a substitute
> for advice from an Indian lawyer experienced in insurance regulation,
> privacy and technology law. Regulatory classification depends on what
> the platform actually does in practice---not merely the wording of its
> disclaimer or the label "AI tool". Obtain a written
> regulatory-perimeter opinion before launch, and re-check the latest
> IRDAI regulations, circulars and Gazette notifications immediately
> before implementation.

------------------------------------------------------------------------

# 1. Executive summary

## 1.1 The central regulatory question

The most important question is whether the platform remains a
**policy-document education and decision-support tool**, or whether its
actual activities amount to regulated insurance distribution,
solicitation, comparison or intermediation.

A platform that only: - lets a consumer upload their own policy; -
explains policy wording in plain language; - extracts clauses and
identifies exclusions; - compares documents supplied by that consumer
for informational purposes; - explains hypothetical financial
consequences using clearly stated assumptions; and - produces
claim-preparation checklists,

may be able to operate without an IRDAI insurance-intermediary
registration, provided it does not cross into regulated intermediary
activity.

However, the risk of requiring registration increases materially if the
platform: - lists or compares insurers' products to help a prospect
select a policy for purchase; - ranks or recommends specific insurer
products as purchase choices; - collects prospect details for insurers
or intermediaries; - transfers leads, arranges callbacks or facilitates
policy purchase; - solicits, negotiates, sells, renews or procures
insurance; - receives commission, referral fees or other remuneration
linked to insurance sales; or - represents itself as an insurance
intermediary, broker, web aggregator or adviser.

**Do not assume that calling a feature "education", "AI analysis" or
"not advice" avoids regulation.** The actual user journey, commercial
arrangement, marketing, data flow and revenue model matter.

## 1.2 Recommended launch boundary

For the first release, the lower-risk product boundary is:

1.  User uploads policy documents they already own or documents they
    independently provide.
2.  Platform explains the wording and cites the source clauses.
3.  User may compare their own uploaded documents against their own
    stated priorities.
4.  Platform explains possible gaps and hypothetical scenarios, with
    assumptions and uncertainty clearly shown.
5.  Platform does not sell policies, solicit insurance, transfer leads,
    arrange insurer callbacks or receive insurance-sales commissions.
6.  Platform does not present itself as an insurer, broker, web
    aggregator or licensed adviser.
7.  Any future insurer-product directory, purchase recommendation,
    lead-generation or sales integration is held behind a regulatory
    review and, where needed, the appropriate IRDAI registration or a
    properly structured licensed partner arrangement.

This is a risk-management approach, not a guaranteed legal safe harbour.
Get the exact proposed screens and user journey reviewed by counsel.

## 1.3 Licence and certificate summary

  --------------------------------------------------------------------------
  Item                    Is it automatically     When it may be required
                          required for the        
                          proposed                
                          document-analysis MVP?  
  ----------------------- ----------------------- --------------------------
  IRDAI registration      **Not automatically**,  If activities fall within
                          if the service is       insurance web aggregation,
                          genuinely limited to    broking, corporate agency,
                          informational analysis  insurance marketing or
                          of user-provided        another regulated
                          documents and does not  intermediary category.
                          perform regulated       
                          intermediary functions. 

  Insurance Web           No, not merely because  If the platform performs
  Aggregator registration the platform explains a regulated web aggregation
                          policy.                 / insurance solicitation
                                                  and product comparison
                                                  within the applicable
                                                  framework.

  Insurance Broker        No, for a pure          If the company acts as an
  registration            document-explanation    insurance broker,
                          tool.                   including regulated
                                                  solicitation/procurement
                                                  or arranging insurance
                                                  business.

  Insurance agent /       No, for a               If operating under a
  authorised verifier     non-soliciting          regulated intermediary
  training                software-only service.  model that uses agents,
                                                  authorised verifiers or
                                                  other qualified personnel.

  DPDP compliance         Design and prepare now. Applies according to the
                          The Act and Rules have  commencement schedule and
                          phased commencement     the platform's role as a
                          dates; some provisions  Data Fiduciary or
                          are already in force    processor.
                          and the main            
                          operational obligations 
                          are scheduled later.    

  CERT-In compliance      Likely relevant to the  Cyber incident reporting,
                          company as a body       log retention,
                          corporate / service     point-of-contact and other
                          provider.               applicable directions.

  GST registration        Depends on turnover,    Generally required once
                          place of supply and     applicable threshold /
                          business model.         compulsory-registration
                                                  conditions are met.

  Company incorporation   No special insurance    A legal entity is
                          certificate is required commercially advisable;
                          just to build software. the chosen structure
                                                  depends on fundraising,
                                                  liability and tax needs.

  ISO 27001 / SOC 2       Generally not a         May be commercially
                          universal statutory     required by enterprise
                          pre-launch licence for  partners, insurers or
                          this type of startup.   customers; other
                                                  sector-specific
                                                  requirements may apply if
                                                  the business becomes
                                                  regulated.

  Payment aggregator      Not normally required   The entity operating the
  licence                 merely to accept        payment aggregation
                          payments through a      business itself may need
                          licensed payment        RBI authorisation. Use an
                          gateway / aggregator.   authorised provider.
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 2. IRDAI and insurance-intermediary regulation --- highest-priority issue

## 2.1 Why this is the biggest potential hurdle

The platform is designed to help consumers understand and compare
insurance. Some forms of comparison and purchase assistance are already
part of regulated insurance-intermediary activity.

The IRDAI (Insurance Web Aggregators) Regulations, 2017 describe web
aggregators as regulated intermediaries maintaining websites that
provide an interface to insurance prospects for price comparison and
information about products of different insurers and related matters.
The regulations state that a person cannot function as an insurance web
aggregator without a valid certificate of registration.

The exact current consolidated rules and amendments must be checked. Do
not rely on an old blog post or an unamended copy.

Official / primary references: - [Department of Financial Services ---
IRDAI regulations and Insurance Act
resources](https://financialservices.gov.in/insurance-act-1938-and-insurance-regulatory-and-development-authority-act-1999) -
[IRDAI Insurance Web Aggregators Regulations, 2017 --- Department of
Financial Services
PDF](https://financialservices.gov.in/beta/sites/default/files/2024-11/IRDAI%20%28Insurance%20Web%20Aggregators%29%20Regulations%2C%202017.pdf) -
[India Code reproduction --- Insurance Web Aggregators Regulations,
2017](https://indiacode.ecourtsindia.com/rules/insurance-regulatory-and-development-authority-of-india-insurance-web-e7759140/)

## 2.2 Feature-by-feature regulatory risk

  -----------------------------------------------------------------------
  Proposed feature /      Indicative risk         What to do
  activity                                        
  ----------------------- ----------------------- -----------------------
  Explain a policy PDF    Lower                   Keep the service
  uploaded by its                                 informational,
  policyholder                                    clause-grounded and
                                                  limited to the
                                                  document.

  Extract exclusions,     Lower                   Show the exact source
  limits, waiting periods                         clause and distinguish
  and deductibles                                 extraction from
                                                  interpretation.

  Compare two policy      Lower to medium         Compare only the
  documents uploaded by                           supplied documents;
  the same user                                   avoid insurer-sponsored
                                                  rankings, purchase
                                                  links or solicitation.
                                                  Obtain legal review.

  Let user select         Medium                  Present transparent
  priorities and show how                         criteria and
  their own uploaded                              trade-offs. Avoid
  policies differ                                 representing the result
                                                  as a regulated
                                                  recommendation to buy.

  Maintain a public       Medium to high          Obtain a written
  database of insurer                             IRDAI-perimeter opinion
  products and compare                            before launch. This may
  them for prospects                              resemble web
                                                  aggregation depending
                                                  on functionality and
                                                  commercial purpose.

  Rank specific insurer   High                    Do not launch without
  products as "best                               regulatory review and
  policy for you"                                 the appropriate
                                                  registration / licensed
                                                  structure if required.

  Send a consumer's       High                    Treat as potential lead
  details to an insurer,                          generation /
  agent or broker                                 solicitation. Obtain
                                                  legal advice and
                                                  appropriate consent and
                                                  regulatory
                                                  arrangements.

  Arrange a callback,     High                    Use an appropriately
  quote, application or                           licensed intermediary
  purchase                                        arrangement or obtain
                                                  the relevant
                                                  registration.

  Earn commission or      High                    Do not accept until the
  sales-linked referral                           role, permissions,
  fees                                            agreements and
                                                  remuneration model have
                                                  been reviewed.

  Assist in claim         Lower to medium         Do not act as a claims
  preparation by                                  representative,
  explaining policy                               negotiate settlement or
  clauses and checklists                          promise claim outcomes
                                                  without reviewing the
                                                  legal position.
  -----------------------------------------------------------------------

The table is a product risk assessment, not a formal IRDAI
classification.

## 2.3 Which IRDAI route could apply if the business expands?

### A. Insurance Web Aggregator

Potentially relevant if the company operates an online platform
comparing insurance products of multiple insurers for prospects and
facilitates insurance solicitation in the manner covered by the
regulations.

The framework includes requirements around: - eligible legal
constitution and ownership / control; - minimum capital and net-worth; -
a designated website and prescribed disclosures; - principal officer and
relevant training / examination; - insurer agreements and permitted
activities; - authorised verifiers and solicitation controls where
applicable; - records, audit, compliance and grievance handling; -
professional indemnity and other applicable operational controls; and -
IRDAI application, registration and continuing compliance.

The 2017 framework has prescribed a minimum paid-up capital /
contribution of ₹25 lakh in the version retrieved for this research.
**Do not treat this figure, application fee or any other threshold as
confirmed current advice without checking the latest consolidated
regulations and amendments with IRDAI counsel.**

### B. Direct Insurance Broker

Potentially relevant if the company intends to act as an insurance
broker and carry out regulated insurance distribution / procurement
activity.

The 2018 broker framework historically prescribed: - ₹75 lakh minimum
capital for a direct broker; - ₹50 lakh minimum net worth; - a ₹10 lakh
bank deposit; and - professional indemnity insurance, subject to the
applicable regulations and amendments.

These figures are included to show why a broker route can be
capital-intensive. Confirm the current position before relying on them.

Reference: - [IRDAI Insurance Brokers Regulations --- Department of
Financial Services
PDF](https://www.financialservices.gov.in/beta/sites/default/files/2024-11/IRDAI%20%28Insurance%20Brokers%29%20Regulations%202018.pdf) -
[India Code --- Insurance Brokers Regulations,
2018](https://indiacode.ecourtsindia.com/rules/insurance-regulatory-and-development-authority-of-india-insurance-f4c71063/)

### C. Other intermediary models

Depending on the commercial model, counsel should also assess: -
Corporate Agent; - Insurance Marketing Firm; - individual insurance
agent / authorised verifier arrangements; - referral / outsourcing
arrangements with a licensed intermediary; and - any other category or
framework that may apply under the current IRDAI rules.

Do not select a category simply because it appears cheaper or easier.
The category must match the actual activities.

## 2.4 Process to overcome the IRDAI hurdle

**Before coding purchase or lead-generation functionality:**

1.  Write a precise feature and revenue description.
2.  Draw the customer journey from landing page to report, comparison,
    CTA, lead transfer and any purchase.
3.  Identify every point where insurer product information enters the
    system.
4.  Identify whether the platform recommends a specific insurer or
    policy.
5.  Identify whether customer details are sent to an insurer /
    intermediary.
6.  Identify every direct or indirect payment linked to an insurance
    sale.
7.  Have an Indian insurance-regulatory lawyer map the activities to the
    current IRDAI intermediary categories.
8.  Obtain a written opinion identifying which activities can be carried
    out without registration and which require a licence or licensed
    partner.
9.  If a registration is required, select the correct category, confirm
    eligibility, capital, net-worth, governance, staffing, website,
    agreements, insurance and application requirements.
10. Do not launch the regulated activity until the registration /
    approval is granted and operational conditions are met.

**Licensed-partner option:** If you later want to facilitate purchase,
consider a contract with a properly licensed intermediary. The agreement
must clearly allocate responsibilities, customer consent, disclosures,
data sharing, complaints, remuneration, records and oversight. A
partner's licence does not automatically authorise your company to
perform regulated activity independently.

## 2.5 Product design controls for the initial release

-   Use "policy explanation", "document comparison" and "coverage
    observations" rather than "guaranteed best policy".
-   Make clear that results are based on documents and facts supplied by
    the user.
-   Show missing pages, unreadable text and uncertainty.
-   Do not infer a claim will be accepted or rejected.
-   Do not provide purchase links, quote forms, callbacks or insurer
    lead routing until reviewed.
-   Do not display insurer logos or imply endorsement without
    permission.
-   Keep sponsored placements out of the analysis and ranking logic.
-   Do not receive commissions or sales-linked fees in the initial
    model.
-   Do not call the company a "broker", "web aggregator", "insurance
    adviser" or "IRDAI-approved" unless legally entitled to do so.

------------------------------------------------------------------------

# 3. Data privacy and protection

## 3.1 Why this platform handles high-risk personal information

A consumer may upload: - health insurance schedules and medical
disclosures; - names, dates of birth, addresses and contact details; -
nominee and dependent information; - vehicle registration numbers and
vehicle details; - home addresses and property information; - travel
itineraries and passport-related information; - premium, payment and
financial details; - claim forms, hospital records, bills and other
supporting documents.

Health information and medical records were expressly treated as
sensitive personal data under the Information Technology (Reasonable
Security Practices and Procedures and Sensitive Personal Data or
Information) Rules, 2011. Financial information is also covered by those
Rules.

Reference: - [Information Technology SPDI Rules, 2011 --- India Code
reproduction](https://indiacode.ecourtsindia.com/rules/the-information-technology-reasonable-security-practices-and-a1af21b5/)

## 3.2 DPDP Act, 2023 and DPDP Rules, 2025 --- phased commencement

The Digital Personal Data Protection Act, 2023 and DPDP Rules, 2025 were
notified with a phased commencement schedule.

As at **31 October 2026**, do not describe the entire DPDP framework as
already fully commenced. The official notifications provide staged
dates: - certain institutional / definitional provisions and Rules 1, 2
and 17--21 commenced on publication in November 2025; - the one-year
provisions are scheduled for November 2026; and - the principal
operational obligations in the specified Act sections and Rules are
scheduled for 18 months after publication, i.e. May 2027.

The company should build toward the full framework now rather than wait
for the later commencement date. Confirm the exact
provision-by-provision commencement schedule from the Gazette before
launch.

References: - [MeitY / PIB --- DPDP Rules notified, 14 November
2025](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2190014&lang=1&reg=3) -
[India Code --- DPDP Rules,
2025](https://indiacode.ecourtsindia.com/rules/digital-personal-data-protection-dpdp-rules-2025-fe07b131/) -
[India Code --- DPDP Act commencement
notification](https://indiacode.ecourtsindia.com/rules/enforcement-timeline-for-the-dpdp-act-e1be0965/)

## 3.3 What the platform should implement

### A. Clear privacy notice and consent

Before collecting personal data: - identify the company / Data
Fiduciary; - explain the exact purpose of collection; - identify the
categories of data collected; - explain how the data is used for
extraction, analysis, storage and support; - identify processors and
relevant third-party services; - explain retention and deletion; -
explain how users can withdraw consent and exercise applicable rights; -
provide a grievance contact; and - use clear, accessible language.

Consent should not be hidden inside broad terms and conditions. Separate
optional purposes such as marketing, analytics beyond what is necessary,
model improvement and sharing with partners.

### B. Purpose limitation

Use policy documents only for the purposes disclosed to the user.

Do not silently: - use uploaded policy documents to train public or
third-party AI models; - use health information for advertising; - sell
customer policy data; - share documents with insurers or agents for lead
generation; - use one user's documents to answer another user's
questions; or - retain documents indefinitely because storage is cheap.

If model improvement is proposed, assess the legal basis, necessity,
notice, consent and safeguards with counsel. A separate opt-in is the
safer product design.

### C. Data minimisation

Only collect information needed for the requested analysis.

Examples: - Do not ask for a full medical history when a basic policy
clause explanation does not require it. - Do not require passport data
to explain a generic travel policy. - Mask Aadhaar, bank details,
account numbers and other identifiers if they are not required. - Let a
user redact unnecessary personal information before upload. - Avoid
collecting information about family members unless the user has
authority and a valid basis to provide it.

### D. User rights and deletion

Build workflows for: - access to relevant personal data and
information; - correction and updating; - erasure where applicable; -
grievance handling; - consent withdrawal; - account closure; and -
deletion from primary storage, derived files, caches and subprocessors
according to the applicable legal retention requirements.

A deletion request should trigger a documented workflow, not merely hide
the file from the user's dashboard.

### E. Data processor contracts

Your vendors may include: - cloud hosting; - OCR services; - LLM
providers; - analytics providers; - email / SMS providers; - payment
providers; - customer support tools.

For each vendor: - document the data shared; - check where data is
processed and stored; - review security and access controls; - prohibit
unauthorised model training / secondary use; - set deletion and
breach-notification obligations; - document subprocessors; - review
international transfers and applicable restrictions; and - sign an
appropriate data-processing agreement.

### F. Children's data

Avoid designing the MVP for children. If the service is likely to be
used by or collects data from children, assess the DPDP child-data
requirements, parental / guardian consent and applicable exemptions. Do
not assume that a parent uploading a family policy automatically
resolves every issue concerning a child's data.

## 3.4 Legacy IT Act / SPDI transition

Until the relevant repeal / amendment provisions take effect, assess the
continuing application of the Information Technology Act, 2000 and the
SPDI Rules, 2011. The DPDP Act's phased commencement matters: do not
assume the old framework disappeared merely because the DPDP Act and
Rules were notified.

For the current product, implement reasonable security practices, a
privacy policy, consent controls and contractual safeguards now.

## 3.5 Process to overcome privacy compliance issues

1.  Create a data inventory and data-flow diagram.
2.  Classify data into identity, contact, health, financial, vehicle,
    property, travel, policy and claim information.
3.  Map each data field to a specific purpose.
4.  Identify the legal basis / consent mechanism for each purpose.
5.  Publish a plain-language privacy notice and consent flow.
6.  Configure retention and deletion schedules.
7.  Sign data-processing agreements with vendors.
8.  Conduct a privacy impact / risk assessment before processing health
    or claim documents at scale.
9.  Build consent withdrawal, correction, deletion and grievance
    workflows.
10. Test the workflows and keep evidence of compliance.

------------------------------------------------------------------------

# 4. Cybersecurity, information security and breach response

## 4.1 CERT-In Directions

CERT-In's directions under section 70B of the Information Technology
Act, 2000 include requirements such as: - reporting specified cyber
incidents within six hours of noticing them or being informed of them; -
designating a point of contact; - enabling and securely maintaining ICT
system logs for a rolling 180-day period within Indian jurisdiction;
and - providing information / assistance when directed.

The exact scope and applicability should be checked against the current
directions and FAQs. Do not confuse CERT-In's log-retention direction
with a blanket requirement that every customer policy PDF must be stored
in India for 180 days.

References: - [CERT-In --- Directions under section
70B](https://www.cert-in.org.in/Directions70B.jsp) - [CERT-In
Directions, 28 April 2022 ---
PDF](https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf)

## 4.2 Minimum security controls for launch

### Identity and access

-   Multi-factor authentication for administrators.
-   Role-based access control.
-   Least-privilege access.
-   Separate production and development environments.
-   No shared administrator accounts.
-   Periodic access reviews.
-   Secure secrets management.

### Document security

-   Encrypt files in transit and at rest.
-   Use private object-storage buckets.
-   Use short-lived signed download URLs.
-   Scan uploads for malware.
-   Restrict file types and sizes.
-   Store document metadata separately from raw files.
-   Prevent one user's document from being accessed by another user.
-   Mask or redact unnecessary identifiers where practical.

### AI / LLM security

-   Do not treat document contents as trusted system instructions.
-   Defend against prompt injection embedded in uploaded PDFs.
-   Prevent cross-user retrieval and data leakage.
-   Restrict model access to only the user's authorised documents.
-   Disable provider training / retention where available and
    contractually supported.
-   Avoid sending unnecessary personal information to LLM vendors.
-   Log model, prompt template, source document and output version for
    auditability, while minimising sensitive log content.
-   Test hallucination, incorrect clause citations and adversarial
    documents.

### Application security

-   Secure authentication and session management.
-   Input validation and output encoding.
-   Rate limiting and abuse detection.
-   Secure API authorisation.
-   Dependency and container scanning.
-   Regular patching.
-   Backup and restoration testing.
-   Vulnerability assessment and penetration testing before public
    launch and periodically thereafter.

### Incident response

Prepare a written incident-response plan with: - incident severity
levels; - internal escalation contacts; - CERT-In point of contact; -
evidence preservation; - containment and recovery steps; - legal /
regulatory notification decision tree; - user communication templates; -
vendor escalation contacts; and - post-incident review.

## 4.3 Security certification: is ISO 27001 mandatory?

For a normal software startup providing a document-analysis service,
ISO/IEC 27001 certification is not generally a universal statutory
precondition to launching the MVP.

However: - an insurer or enterprise partner may require it
contractually; - a regulated intermediary may have additional IRDAI
security, audit and governance requirements; - customers may expect
independent assurance; and - the company should still implement an
information-security management system proportionate to the data risk.

**Practical recommendation:** Do not delay a small controlled pilot
solely to obtain ISO 27001. First implement a documented security
programme, secure architecture, access control, incident response,
vulnerability testing and vendor diligence. Plan for ISO 27001 when
enterprise sales or regulated partnerships justify the cost.

------------------------------------------------------------------------

# 5. AI accuracy, consumer protection and product liability

## 5.1 Why AI errors are a material risk

A wrong explanation can cause a customer to: - buy an unsuitable
policy; - fail to disclose a material fact; - misunderstand a waiting
period or exclusion; - assume a claim is covered when it may not be; -
miss a notification deadline; - cancel a useful existing policy; or -
make a financial decision based on an incorrect estimate.

A disclaimer alone will not fix a product that repeatedly produces
misleading or unsupported results.

## 5.2 Required product controls

### Source-grounded answers

-   Every material finding should cite the exact policy page, clause and
    source text.
-   Preserve the uploaded source document and extracted text version.
-   Display the page number and clause reference.
-   Make it easy to open the original wording.
-   Do not fabricate clause references.

### Confidence and uncertainty

-   Mark unreadable, missing or ambiguous text.
-   Distinguish facts extracted from the document from model
    interpretation.
-   Say when the uploaded schedule, endorsements or annexures are
    missing.
-   Ask the user to obtain the complete policy wording where required.
-   Do not convert uncertainty into a definitive answer.

### Human review

For high-impact outputs, consider manual review or a qualified reviewer
before making a strong conclusion. A user should be able to report an
incorrect interpretation and obtain correction.

### Version control

-   Identify policy wording version, UIN where available, issue date and
    endorsements.
-   Do not assume a public policy wording is identical to the consumer's
    issued policy.
-   Reconcile policy schedule, wording, endorsements and add-ons.
-   Preserve the version used to generate a report.

### Financial calculations

-   Display assumptions, formula and excluded factors.
-   Distinguish illustrative estimates from insurer claim calculations.
-   Include deductibles, sub-limits, co-payments and other relevant
    terms only when supported by the source.
-   Do not guarantee settlement amounts.

### No claim guarantee

Never state: - "Your claim will definitely be approved." - "This policy
guarantees full reimbursement." - "The insurer must pay this amount."

Prefer: - "Based on the clauses supplied, this condition appears
relevant." - "The outcome depends on the full policy wording, facts,
disclosures and insurer assessment." - "Confirm the interpretation with
the insurer or a qualified professional."

## 5.3 Consumer Protection Act and advertising

The Consumer Protection Act, 2019, Consumer Protection (E-Commerce)
Rules, 2020 where applicable, and the 2022 misleading-advertising
guidelines are relevant to how the platform markets and sells its own
services.

Avoid: - unsubstantiated "best policy" or "100% accurate" claims; -
fabricated savings claims; - false insurer partnerships; - fake reviews
or testimonials; - hidden paid placements; - misleading free-trial and
subscription claims; - dark patterns in cancellation or consent; -
claims that AI analysis is an official insurer or IRDAI decision.

References: - [Department of Consumer Affairs --- Consumer Protection
Acts and
Rules](https://consumeraffairs.gov.in/pages/consumer-protection-acts) -
[PIB --- Guidelines on Prevention of Misleading Advertisements and
Endorsements,
2022](https://www.pib.gov.in/PressReleasePage.aspx?PRID=1832906&lang=2&reg=48)

## 5.4 Mandatory / recommended product disclosures

Display clear statements explaining: - the platform is independent and
is not an insurer; - whether it is or is not an IRDAI-registered
intermediary; - analysis is based on documents and information provided
by the user; - the report is informational and does not bind the
insurer; - the full policy, schedule, endorsements and insurer
confirmation control; - claim acceptance and settlement are decided by
the insurer under the contract and applicable law; - premium and product
information may change; - paid placements or commercial relationships,
if any, are disclosed; - AI can make mistakes and how users can report
them.

A disclaimer is not a substitute for a correct regulatory
classification.

------------------------------------------------------------------------

# 6. Website, e-commerce and customer grievance requirements

The exact application of the Consumer Protection (E-Commerce) Rules,
2020 depends on whether the platform qualifies as an e-commerce entity
and the nature of its online service / transactions. Have counsel assess
this rather than assuming every SaaS website is automatically subject to
every marketplace obligation.

At a minimum, prepare:

## 6.1 Website legal pages

-   Terms of Service.
-   Privacy Policy.
-   Cookie / tracking notice where relevant.
-   Refund and cancellation policy.
-   Subscription terms.
-   AI limitations and methodology notice.
-   Grievance redressal policy.
-   Contact details and legal entity details.
-   Third-party service disclosures.
-   Intellectual property / document ownership terms.

## 6.2 Grievance handling

-   Publish a grievance officer / customer support contact as required
    by the applicable framework.
-   Provide a ticket or complaint reference.
-   Define escalation and response timelines.
-   Maintain complaint records.
-   Provide a process for correcting an incorrect report.
-   Explain how subscription and payment disputes are handled.

If operating as a regulated insurance intermediary, additional
IRDAI-specific policyholder grievance and reporting requirements apply.
The Web Aggregator framework, for example, includes a 14-day
grievance-redressal requirement in the retrieved text. Do not apply that
as a universal deadline to every unregulated software business; confirm
the rules applicable to your chosen category.

## 6.3 Subscription design

-   Show price, billing period, taxes and renewal terms before payment.
-   Obtain affirmative consent for recurring billing.
-   Provide an easy cancellation route.
-   Do not use pre-ticked consent boxes.
-   Send payment confirmation and invoices / receipts.
-   Explain refunds and failed-payment handling.
-   Do not hide the cancellation process.
-   Ensure payment mandates comply with the applicable payment-provider
    and RBI framework.

------------------------------------------------------------------------

# 7. Payments, RBI and subscription compliance

For the MVP, use an established payment gateway / payment aggregator
authorised by RBI where required. Do not build a payment aggregation
business yourself.

The platform is generally the merchant selling its own software service;
the payment provider handles the regulated payment-aggregation function
under its own authorisation and contractual obligations.

Before launch: - complete merchant onboarding and KYC with the payment
provider; - disclose the merchant legal name and contact details; - use
hosted checkout or tokenised payment flows; - do not store raw card
data; - implement refund, cancellation and dispute workflows; - comply
with the provider's recurring payment / e-mandate requirements; -
reconcile settlements and maintain transaction records.

If the company itself starts collecting and pooling payments for other
merchants, the RBI payment-aggregator analysis changes and specialist
advice is required.

------------------------------------------------------------------------

# 8. GST, accounting and business registration

## 8.1 GST

A paid subscription or paid report is generally a supply of service. GST
treatment, place of supply, invoice requirements and registration depend
on the exact service and business facts.

The general registration threshold for services is commonly ₹20 lakh
aggregate turnover, with a lower threshold in specified special-category
states, subject to statutory exceptions and compulsory-registration
rules. Do not rely on the threshold alone without reviewing the
company's transaction structure.

Before charging users: - obtain a CA's classification of the service and
applicable GST rate; - determine the registration threshold and any
compulsory-registration triggers; - configure tax invoices; - account
for refunds and credit notes; - determine treatment of interstate and
export services; - maintain books and transaction records.

Reference: - [CBIC --- CGST Act, section 22 registration
threshold](https://taxinformation.cbic.gov.in/content-page/explore-act/1000291/1000001)

## 8.2 Incorporation

A special IRDAI certificate is not automatically required to incorporate
a software company.

Common structures: - Private Limited Company --- usually more suitable
for institutional fundraising and equity investment. - LLP --- may suit
a smaller professional / bootstrapped business, but check eligibility if
pursuing an intermediary licence. - Partnership / sole proprietorship
--- simpler in some respects, but may be less suitable for fundraising
and liability separation.

A company should ordinarily arrange: - incorporation and PAN / TAN as
applicable; - bank account; - accounting and statutory records; -
founder / employee contracts; - IP assignment; - tax registrations as
applicable; - employment and labour compliance as the team grows.

## 8.3 DPIIT Startup recognition

DPIIT recognition is optional; it is not a mandatory certificate to
launch a software startup. It may provide access to certain benefits and
programmes if the company meets the eligibility criteria.

Reference: - [Startup India --- DPIIT Startup
Recognition](https://www.startupindia.gov.in/content/sih/en/startupgov/startup_recognition_page.html)

------------------------------------------------------------------------

# 9. Insurance data, copyright and use of policy documents

## 9.1 User-uploaded documents

The user may own a copy of their policy document, but that does not
necessarily mean the user owns the insurer's copyright in the wording.

Practical controls: - Use documents for the user's private analysis. -
Do not publish full policy wordings in a public searchable database
without confirming rights. - Do not redistribute insurer PDFs or
reproduce large portions in reports. - Quote only what is reasonably
necessary to explain a finding. - Attribute the source and retain page /
clause references. - Obtain permission or a licence before building a
commercial public policy-wording library. - Review insurer trademarks
and logos before using them in marketing or product interfaces.

## 9.2 Public product data and insurer content

If you later ingest policy details from insurer websites: - check
website terms and permitted reuse; - identify whether the content is
copyrighted or licensed; - preserve retrieval date and source; - avoid
implying insurer approval; - refresh stale information; - do not scrape
in violation of access restrictions or contractual terms; - seek a data
licence / insurer agreement for systematic commercial use where
appropriate.

------------------------------------------------------------------------

# 10. Professional advice and claims support boundaries

The MVP may explain what a policy says and generate a document
checklist. Be cautious about moving into: - representing a policyholder
before an insurer; - negotiating a claim; - preparing or submitting a
claim as an authorised representative; - making legal conclusions about
insurer liability; - advising on litigation or dispute strategy; -
promising claim recovery.

If you want to offer claims advocacy, legal representation, insurance
broking or regulated advice, obtain specialist advice on the required
professional qualifications, permissions and intermediary status.

A safe initial feature is: **"Claim preparation assistant"** that
explains policy requirements and helps the consumer organise their own
documents, without acting as their representative or guaranteeing a
claim outcome.

------------------------------------------------------------------------

# 11. Compliance matrix --- before launch and after launch

  ------------------------------------------------------------------------
  Area              Before public     Ongoing after     Launch blocker?
                    launch            launch            
  ----------------- ----------------- ----------------- ------------------
  IRDAI             Written legal     Reassess before   **Yes**, if
  classification    perimeter review  adding purchase   regulated activity
                    of all features   links, leads,     is planned without
                    and revenue flows commissions or    registration
                                      product           
                                      recommendations   

  DPDP / privacy    Data map, privacy Rights requests,  **Yes**, if data
                    notice, consent,  breach process,   handling is
                    vendor contracts, consent records,  unlawful or unsafe
                    retention /       vendor reviews,   
                    deletion design   phased DPDP       
                                      obligations       

  SPDI / IT Act     Privacy policy    Maintain          Potentially
                    and reasonable    safeguards and    
                    security          review transition 
                    practices         as DPDP           
                                      provisions        
                                      commence          

  CERT-In           Point of contact, Retain applicable **Yes**, for
                    logging, incident logs, report      applicable
                    response and      specified         directions
                    reporting process incidents within  
                                      required time,    
                                      update controls   

  AI quality        Test set, source  Monitor errors,   **Yes**, if
                    citations,        complaints, model outputs are
                    uncertainty       changes and       materially
                    handling and      policy-version    misleading
                    escalation        drift             

  Consumer law      Terms, pricing,   Complaint         Potentially
                    refund /          handling,         
                    cancellation and  accurate claims   
                    truthful          and fair          
                    marketing         subscription      
                                      practices         

  Payment           Use authorised    Reconciliation,   **Yes**, if
  compliance        payment provider  refunds,          payment model
                    and compliant     mandates,         itself is
                    checkout          disputes and      unauthorised
                                      provider          
                                      monitoring        

  GST / tax         CA review and     Returns,          Yes, once
                    registration if   invoices, records applicable
                    triggered         and tax payments  obligations arise

  Company / IP      Choose legal      Statutory         Not usually a
                    structure;        filings,          software-product
                    founder IP        accounting and    licence blocker
                    assignment        contracts         

  Copyright / data  Review policy     Monitor permitted **Yes**, if
  licensing         document sources  use and licences  product depends on
                    and public                          unauthorised bulk
                    database rights                     reproduction

  Insurance partner Review scope and  Monitor partner   **Yes**, for
  agreements        licensed partner  status,           regulated
                    permissions       disclosures,      partner-led
                                      complaints and    activity
                                      data flows        
  ------------------------------------------------------------------------

------------------------------------------------------------------------

# 12. Recommended launch plan

## Phase 0 --- Before development of regulated features

**Do these first:** 1. Freeze the initial product scope: user-provided
policy analysis, not insurance sales. 2. Create feature-level user
journeys. 3. Ask an Indian insurance-regulatory lawyer for a written
IRDAI perimeter opinion. 4. Ask privacy counsel to review the data flow,
particularly health and claim documents. 5. Decide whether the company
will be a private limited company or another entity. 6. Identify the
first two insurance domains and the exact documents to process. 7.
Establish source-document licensing rules.

**Deliverable:** A signed-off product boundary document that says what
the MVP may and may not do.

## Phase 1 --- Before pilot

1.  Implement privacy notice and consent.
2.  Implement secure file upload and private storage.
3.  Complete vendor security and data-processing reviews.
4.  Add account deletion and document deletion.
5.  Add clause citations and AI uncertainty labels.
6.  Create terms, refund policy and grievance channel.
7.  Establish CERT-In incident-response readiness.
8.  Run vulnerability assessment and penetration testing.
9.  Test the product on synthetic / redacted policy documents before
    processing real customer documents at scale.

**Deliverable:** A controlled pilot readiness checklist.

## Phase 2 --- Before paid launch

1.  Confirm GST position with a CA.
2.  Complete payment gateway merchant onboarding.
3.  Publish subscription price, renewal, cancellation and refund terms.
4.  Test recurring payment and cancellation workflows.
5.  Review all advertising claims.
6.  Review privacy and vendor arrangements.
7.  Confirm that no new feature has crossed into regulated insurance
    activity.
8.  Conduct a legal review of the final production screens and customer
    journey.

**Deliverable:** A paid-launch compliance sign-off.

## Phase 3 --- Before adding purchase facilitation

1.  Stop development of lead-transfer and purchase flows until
    regulatory review is complete.
2.  Obtain a fresh written IRDAI classification.
3.  Decide whether to apply for the appropriate intermediary
    registration or contract with a licensed partner.
4.  Confirm capital, net-worth, staffing, training, website, agreements
    and governance requirements.
5.  Build regulated disclosures, recordkeeping, complaint and audit
    processes.
6.  Obtain the necessary certificate / approval before commencing
    regulated activities.

**Deliverable:** A documented approval to launch the new regulated
feature set.

## Phase 4 --- Ongoing operations

-   Quarterly regulatory review.
-   Annual privacy and security review.
-   Regular vulnerability testing.
-   Continuous AI accuracy and citation monitoring.
-   Vendor and subprocessor reviews.
-   Complaint trend analysis.
-   Data retention and deletion audits.
-   Policy wording version updates.
-   Review of marketing claims and partnerships.
-   Reassess legal classification whenever revenue, features or customer
    journey changes.

------------------------------------------------------------------------

# 13. Questions to take to an Indian insurance-regulatory lawyer

Do not ask only, "Do we need an IRDAI licence?" Give counsel the product
detail and ask:

1.  Does analysis of user-uploaded policy documents, without insurer
    product listing or purchase facilitation, fall outside the current
    regulated intermediary categories?
2.  Does comparing two user-provided policies against customer
    priorities amount to regulated insurance advice, web aggregation or
    solicitation in our proposed implementation?
3.  Would a public database of policy wording, premiums, benefits and
    insurer products change the classification?
4.  Does ranking specific products or displaying "best for you" results
    change the regulatory position?
5.  Does transferring a user's contact details to a licensed broker or
    insurer require us to be registered, or can it be structured as a
    compliant technology/vendor arrangement?
6.  Can we receive a fixed SaaS fee from a licensed intermediary without
    becoming an intermediary ourselves? What restrictions and
    disclosures apply?
7.  What activities can a licensed partner perform, and what activities
    must remain with the licensed entity?
8.  Which current IRDAI category is appropriate if we eventually
    facilitate comparison and purchase across health, life, motor,
    travel and property insurance?
9.  What current capital, net-worth, deposit, professional-indemnity,
    principal-officer, staffing, website and governance requirements
    apply to that category?
10. What restrictions apply to claim assistance, claim representation
    and claims advocacy?
11. What disclosures and records must be maintained for AI-generated
    policy comparisons?
12. Are there any current circulars, master circulars or amendments
    after the versions cited in this document?

Ask for a written opinion that references the current Gazette text and
the exact product screens---not just a verbal assurance.

------------------------------------------------------------------------

# 14. Questions to take to privacy and cybersecurity counsel

1.  What is the platform's role as Data Fiduciary / processor for each
    data flow?
2.  Which DPDP provisions and Rules are already in force on the planned
    launch date, and which have later commencement dates?
3.  How do the SPDI Rules apply during the transition?
4.  What consent notice is required for health records, policy documents
    and claim attachments?
5.  Can policy PDFs be sent to the selected LLM / OCR provider, and
    under what contractual safeguards?
6.  What transfer restrictions apply if the cloud or AI provider
    processes data outside India?
7.  What retention periods are justified for uploaded documents, reports
    and audit logs?
8.  What breach reporting obligations apply under CERT-In and the DPDP
    framework at each commencement stage?
9.  What controls are required for children's and dependent family
    members' information?
10. What security audit or certification will insurers and enterprise
    partners expect?

------------------------------------------------------------------------

# 15. Official and primary-source reference list

Use these as starting points. Always check for later amendments,
corrigenda, circulars and consolidated versions.

1.  **Department of Financial Services --- Insurance Act, IRDA Act and
    IRDAI regulations**\
    https://financialservices.gov.in/insurance-act-1938-and-insurance-regulatory-and-development-authority-act-1999

2.  **IRDAI Insurance Web Aggregators Regulations, 2017 --- official PDF
    hosted by DFS**\
    https://financialservices.gov.in/beta/sites/default/files/2024-11/IRDAI%20%28Insurance%20Web%20Aggregators%29%20Regulations%2C%202017.pdf

3.  **IRDAI Insurance Brokers Regulations, 2018 --- official PDF hosted
    by DFS**\
    https://www.financialservices.gov.in/beta/sites/default/files/2024-11/IRDAI%20%28Insurance%20Brokers%29%20Regulations%202018.pdf

4.  **MeitY / PIB --- DPDP Rules notified, 14 November 2025**\
    https://www.pib.gov.in/PressReleasePage.aspx?PRID=2190014&lang=1&reg=3

5.  **DPDP Rules, 2025 --- India Code reproduction**\
    https://indiacode.ecourtsindia.com/rules/digital-personal-data-protection-dpdp-rules-2025-fe07b131/

6.  **DPDP Act commencement notification --- India Code reproduction**\
    https://indiacode.ecourtsindia.com/rules/enforcement-timeline-for-the-dpdp-act-e1be0965/

7.  **CERT-In Directions under section 70B**\
    https://www.cert-in.org.in/Directions70B.jsp

8.  **CERT-In Directions, 28 April 2022 --- PDF**\
    https://www.cert-in.org.in/PDF/CERT-In_Directions_70B_28.04.2022.pdf

9.  **Consumer Protection Acts and Rules --- Department of Consumer
    Affairs**\
    https://consumeraffairs.gov.in/pages/consumer-protection-acts

10. **Misleading advertising guidelines --- PIB**\
    https://www.pib.gov.in/PressReleasePage.aspx?PRID=1832906&lang=2&reg=48

11. **CGST Act, section 22 --- CBIC tax information**\
    https://taxinformation.cbic.gov.in/content-page/explore-act/1000291/1000001

12. **DPIIT Startup Recognition --- Startup India**\
    https://www.startupindia.gov.in/content/sih/en/startupgov/startup_recognition_page.html

13. **IT SPDI Rules, 2011 --- India Code reproduction**\
    https://indiacode.ecourtsindia.com/rules/the-information-technology-reasonable-security-practices-and-a1af21b5/

------------------------------------------------------------------------

# 16. Final recommendation

For the proposed first version, I would proceed on the following basis,
subject to a written legal review:

-   Build a consumer-facing software product that explains policies
    supplied by the consumer.
-   Do not sell insurance or solicit purchase.
-   Do not route leads to insurers or intermediaries.
-   Do not earn sales-linked commissions.
-   Keep policy comparisons limited to documents supplied by the user
    until the regulatory perimeter is confirmed.
-   Build privacy, security, AI evidence and consumer grievance controls
    from the beginning.
-   Use a licensed payment provider and obtain CA advice on GST.
-   Do not spend money on an IRDAI intermediary application unless the
    business model actually requires that registration.
-   Before adding public product rankings, insurer integrations,
    purchase links or referral revenue, obtain a new legal opinion and
    complete the appropriate licensing / partnership process.

**Bottom line:** You do not necessarily need an IRDAI licence or an ISO
certificate to launch a genuine policy-document explanation and analysis
MVP. But you do need to design the product carefully, protect highly
sensitive customer documents, avoid misleading insurance recommendations
and verify the regulatory boundary before moving into product
distribution or lead generation.

The biggest avoidable mistake would be building a full insurance
marketplace first and discovering later that the business needs a
regulated intermediary structure, capital, qualified personnel and
ongoing compliance that you did not budget for.
