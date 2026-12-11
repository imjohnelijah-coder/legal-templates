# Graph Report - legal-templates  (2026-12-11)

## Corpus Check
- 22 files · ~56,492 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 2 file(s) not represented in the graph (top: (none) 2)

## Summary
- 212 nodes · 209 edges · 28 communities (20 shown, 8 thin omitted)
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS
- Token cost: 0 input · 0 output

## Graph Freshness
- Built from commit: `6d680542`
- Run `git rev-parse HEAD` and compare to check if the graph is stale.
- Run `graphify update .` after code changes (no API cost).

## Community Hubs (Navigation)
- convert_docx.py
- privacy-policy-gdpr/template.md
- business-associate-agreement/template.md
- privacy-policy-us/template.md
- fetch_templates.py
- How we use your personal information
- How we use your personal information
- Your choices
- Personal information we collect
- Your choices
- Personal information we collect
- Privacy Policy (GDPR Enhanced)
- Cookie Notice
- Terms of Use
- Business Associate Agreement (BAA)
- Mutual Non-Disclosure Agreement (NDA)
- One-Way Non-Disclosure Agreement (NDA)
- Privacy Policy (U.S. Only)
- Legal Templates
- cookie-notice/template.md

## God Nodes (most connected - your core abstractions)
1. `How we use your personal information` - 10 edges
2. `How we use your personal information` - 10 edges
3. `Personal information we collect` - 9 edges
4. `Your choices` - 9 edges
5. `Personal information we collect` - 9 edges
6. `Your choices` - 9 edges
7. `convert()` - 8 edges
8. `main()` - 6 edges
9. `Cookie Notice` - 6 edges
10. `Privacy Policy (GDPR Enhanced)` - 6 edges

## Surprising Connections (you probably didn't know these)
- `find_detail_paths()` --calls--> `re`  [EXTRACTED]
  scripts/fetch_templates.py →   _Bridges community 4 → community 0_

## Import Cycles
- None detected.

## Communities (28 total, 8 thin omitted)

### Community 0 - "convert_docx.py"
Cohesion: 0.13
Nodes (9): convert(), get_list_level(), is_highlighted(), main(), normalize_text(), para_to_text(), run_to_text(), signature_block() (+1 more)

### Community 1 - "privacy-policy-gdpr/template.md"
Cohesion: 0.10
Nodes (20): Changes to this Privacy Policy, Children, How to contact us, How we share your personal information, International data transfer, <mark>Controller. [CompanyName] is the controller in respect of the processing of your personal information covered by this Privacy Policy for purposes of European data protection legislation (i.e., the and the so-called ' (as and where applicable, the "GDPR")). See the 'How to contact us' section above for our contact details.</mark>, <mark>General. European data protection laws give you certain rights regarding your personal information. If you are located in Europe, you may ask us to take the following actions in relation to your personal information that we hold:</mark>, <mark>In respect of each of the purposes for which we use your personal information, the GDPR requires us to ensure that we have a "legal basis" for that use.</mark> (+12 more)

### Community 2 - "business-associate-agreement/template.md"
Cohesion: 0.10
Nodes (19): "Applicable Law" means any national, state, or local laws, rules, regulations, and regulatory guidance applicable to either party's performance under the Services Agreement., Application This BAA shall only apply to HIPAA-Eligible Services purchased under the Services Agreement in an ordering document that expressly references and applies this BAA, and only to the extent that Customer is a Covered Entity or Business Associate., "Breach" shall have the meaning ascribed to it under the HIPAA Rules (45 CFR 164.402)., Customer Obligations, Definitions For the purposes of this BAA, capitalized terms shall have the meanings ascribed to them in Appendix A. Any capitalized terms used herein but not defined in Appendix A will have the meanings ascribed to them under HIPAA or the Services Agreement, respectively., General, "HIPAA-Eligible Services" means the products and services listed in an ordering document that: (1) expressly references being governed by this BAA; and (2) expressly identifies the services as being "HIPAA-Eligible services" or "Advanced Compliance services", regardless of whether they are purchased individually or as a part of a service package., "HIPAA" means the Health Insurance Portability and Accountability Act of 1996, as amended by Subtitle D of the 2009 Health Information Technology for Economic and Clinical Health (HITECH) Act, and their implementing regulations. (+11 more)

### Community 3 - "privacy-policy-us/template.md"
Cohesion: 0.12
Nodes (15): Changes to this Privacy Policy, Children, How to contact us, How we share your personal information, International data transfer, Other sites and services, [Retention, Security (+7 more)

### Community 4 - "fetch_templates.py"
Cohesion: 0.20
Nodes (5): fetch(), find_detail_paths(), find_docx_url(), main(), slug_from_path()

### Community 5 - "How we use your personal information"
Cohesion: 0.20
Nodes (10): Compliance and protection. We may use your personal information to:, Data sharing in the context of corporate events, we may share certain personal information in the context of actual or prospective corporate events - for more information, see How we share your personal information, below., Direct marketing. We may send you direct marketing communications and may personalize these messages based on your needs and interests. You may opt out of our marketing communications as described in the Opt-out of marketing section below., Events, promotions and contests. We may use your personal information to:, How we use your personal information, Interest-based advertising. We, our service providers, and third-party advertising partners may use cookies and other technologies to collect information about your interaction (including the data described in the automatic data collection section above) with the Service, our communications and other online services over time, and use that information to serve online ads that we or they think will interest you. This is called interest-based advertising. We may also share information about our users with these companies to facilitate interest-based advertising to those or similar users on other online platforms. You can learn more about your choices for limiting interest-based advertising in the Your choices section of our Cookie Notice., Marketing and advertising. We, our service providers and our third-party advertising partners may collect and use your personal information for marketing and advertising purposes:, Service delivery and operations. We may use your personal information to: (+2 more)

### Community 6 - "How we use your personal information"
Cohesion: 0.20
Nodes (10): Compliance and protection. We may use your personal information to:, Data sharing in the context of corporate events, we may share certain personal information in the context of actual or prospective corporate events - for more information, see How we share your personal information, below., Direct marketing. We may send you direct marketing communications and may personalize these messages based on your needs and interests. You may opt out of our marketing communications as described in the Opt-out of marketing section below., Events, promotions and contests. We may use your personal information to:, How we use your personal information, Interest-based advertising. We, our service providers, and third-party advertising partners may use cookies and other technologies to collect information about your interaction (including the data described in the automatic data collection section above) with the Service, our communications and other online services over time, and use that information to serve online ads that we or they think will interest you. This is called interest-based advertising. We may also share information about our users with these companies to facilitate interest-based advertising to those or similar users on other online platforms. You can learn more about your choices for limiting interest-based advertising in the Your choices section of our Cookie Notice., Marketing and advertising. We, our service providers and our third-party advertising partners may collect and use your personal information for marketing and advertising purposes:, Service delivery and operations. We may use your personal information to: (+2 more)

### Community 7 - "Your choices"
Cohesion: 0.22
Nodes (9): Access or update your information. If you have registered for an account with us through the Service, you may review and update certain account information by logging into the account., Blocking images/clear gifs: Most browsers and devices allow you to configure your device to prevent images from loading. To do this, follow the instructions in your particular browser or device settings., Declining to provide information. We need to collect personal information to provide certain services. If you do not provide the information we identify as required or mandatory, we may not be able to provide those services., Do Not Track. Some Internet browsers may be configured to send "Do Not Track" signals to the online services that you visit. We currently do not respond to "Do Not Track" signals. To find out more about "Do Not Track," please visit ., Linked third-party platforms. If you choose to connect to the Service through your social media account or other third-party platform, you may be able to use your settings in your account with that platform to limit the information we receive from it. If you revoke our ability to access information from a third-party platform, that choice will not apply to information that we have already received from that third party., [<mark>Mobile location data. You can disable our access to your device's precise geolocation in your mobile device settings.</mark>], [<mark>Privacy settings. We make available certain privacy settings on the Service, including options to control [ADD].</mark>], Opt-out of communications. You may opt out of marketing-related emails by following the opt-out or unsubscribe instructions at the bottom of the email, or by contacting us. Please note that if you choose to opt out of marketing-related emails, you may continue to receive service-related and other non-marketing emails. (+1 more)

### Community 8 - "Personal information we collect"
Cohesion: 0.22
Nodes (9): Automatic data collection. We, our service providers, and our business partners may automatically log information about you, your computer or mobile device, and your interaction over time with the Service, our communications and other online services, such as:, Customers, For more information concerning our automatic collection of data, please see the Tracking technologies section below., Information you provide to us. Personal information you may provide to us through the Service or otherwise includes:, [<mark>Third-party services, such as social media services, that you use to log into, or otherwise link to, your Service account. This data may include your username, profile picture and other information associated with your account on that third-party service that is made available to us based on your account settings on that service.</mark>], Personal information we collect, Public sources, such as government agencies, public records, social media platforms, and other publicly available sources., Service providers that provide services on our behalf or help us operate the Service or our business. (+1 more)

### Community 9 - "Your choices"
Cohesion: 0.22
Nodes (9): Access or update your information. If you have registered for an account with us through the Service, you may review and update certain account information by logging into the account., Blocking images/clear gifs: Most browsers and devices allow you to configure your device to prevent images from loading. To do this, follow the instructions in your particular browser or device settings., Declining to provide information. We need to collect personal information to provide certain services. If you do not provide the information we identify as required or mandatory, we may not be able to provide those services., Do Not Track. Some Internet browsers may be configured to send "Do Not Track" signals to the online services that you visit. We currently do not respond to "Do Not Track" signals. To find out more about "Do Not Track," please visit ., Linked third-party platforms. If you choose to connect to the Service through your social media account or other third-party platform, you may be able to use your settings in your account with that platform to limit the information we receive from it. If you revoke our ability to access information from a third-party platform, that choice will not apply to information that we have already received from that third party., [<mark>Mobile location data. You can disable our access to your device's precise geolocation in your mobile device settings.</mark>], [<mark>Privacy settings. We make available certain privacy settings on the Service, including options to control [ADD].</mark>], Opt-out of communications. You may opt out of marketing-related emails by following the opt-out or unsubscribe instructions at the bottom of the email, or by contacting us. Please note that if you choose to opt out of marketing-related emails, you may continue to receive service-related and other non-marketing emails. (+1 more)

### Community 10 - "Personal information we collect"
Cohesion: 0.22
Nodes (9): Automatic data collection. We, our service providers, and our business partners may automatically log information about you, your computer or mobile device, and your interaction over time with the Service, our communications and other online services, such as:, Customers, For more information concerning our automatic collection of data, please see the Tracking technologies section below., Information you provide to us. Personal information you may provide to us through the Service or otherwise includes:, [<mark>Third-party services, such as social media services, that you use to log into, or otherwise link to, your Service account. This data may include your username, profile picture and other information associated with your account on that third-party service that is made available to us based on your account settings on that service.</mark>], Personal information we collect, Public sources, such as government agencies, public records, social media platforms, and other publicly available sources., Service providers that provide services on our behalf or help us operate the Service or our business. (+1 more)

### Community 11 - "Privacy Policy (GDPR Enhanced)"
Cohesion: 0.25
Nodes (7): Distinguishing Features, Key Provisions, Overview, Privacy Policy (GDPR Enhanced), What It Covers, When You Need This Template, Why This Template

### Community 12 - "Cookie Notice"
Cohesion: 0.29
Nodes (6): Cookie Notice, Important Note, Key Provisions, Overview, When You Need This Template, Why This Template

### Community 13 - "Terms of Use"
Cohesion: 0.29
Nodes (6): Key Provisions, Overview, Terms of Use, What Are Terms of Use?, When You Need This Template, Why This Template

### Community 14 - "Business Associate Agreement (BAA)"
Cohesion: 0.33
Nodes (5): Business Associate Agreement (BAA), Key Provisions, Overview, When You Need a BAA, Why This Template

### Community 15 - "Mutual Non-Disclosure Agreement (NDA)"
Cohesion: 0.33
Nodes (5): Key Provisions, Mutual Non-Disclosure Agreement (NDA), Overview, When You Need This Template, Why This Template

### Community 16 - "One-Way Non-Disclosure Agreement (NDA)"
Cohesion: 0.33
Nodes (5): Key Provisions, One-Way Non-Disclosure Agreement (NDA), Overview, When You Need This Template, Why This Template

### Community 17 - "Privacy Policy (U.S. Only)"
Cohesion: 0.33
Nodes (5): Key Provisions, Overview, Privacy Policy (U.S. Only), When You Need This Template, Why This Template

### Community 18 - "Legal Templates"
Cohesion: 0.40
Nodes (4): Attribution, Legal Templates, Repository Structure, Templates

### Community 19 - "cookie-notice/template.md"
Cohesion: 0.50
Nodes (3): Changes, Questions, Your choices

## Knowledge Gaps
- **8 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `How we use your personal information` connect `How we use your personal information` to `privacy-policy-gdpr/template.md`?**
  _High betweenness centrality (0.017) - this node is a cross-community bridge._
- **Should `convert_docx.py` be split into smaller, more focused modules?**
  _Cohesion score 0.1341991341991342 - nodes in this community are weakly interconnected._
- **Why does `Personal information we collect` connect `Personal information we collect` to `privacy-policy-gdpr/template.md`?**
  _High betweenness centrality (0.016) - this node is a cross-community bridge._
- **Should `privacy-policy-gdpr/template.md` be split into smaller, more focused modules?**
  _Cohesion score 0.09523809523809523 - nodes in this community are weakly interconnected._
- **Why does `Your choices` connect `Your choices` to `privacy-policy-gdpr/template.md`?**
  _High betweenness centrality (0.016) - this node is a cross-community bridge._
- **Should `business-associate-agreement/template.md` be split into smaller, more focused modules?**
  _Cohesion score 0.1 - nodes in this community are weakly interconnected._
- **Should `privacy-policy-us/template.md` be split into smaller, more focused modules?**
  _Cohesion score 0.125 - nodes in this community are weakly interconnected._