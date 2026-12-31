---
category: Components
component:
  about: false
  name: banner
  status: ready
  package: usa-banner
lead: Banners identify official websites of government organizations in the United States.
permalink: /components/banner/
redirect_from:
  - /banner/
  - /components/banners/
subnav:
- text: Banner accessibility tests
  href: /components/banner/accessibility-tests/
title: Banner
type: component
variants:
  - variant: "`<usa-banner>`"
    description: 'An HTML Web Component version of Banner. Easier to implement and update but potentially harder to customize. <a href="#banner-web-component" data-proofer-ignore>See above</a> for details.'
changelog:
  key: component-banner
regenerate: true
---

{:.site-note}
**Note:** Banners and [identifiers]({{ site.baseurl }}/components/identifier) are core components. We recommend using both core components on most sites. Together, they are the most recognizable and standardized design elements of a government site.

You should use the banner to identify your site as an official government site.

The banner explains how to identify an official `.gov` or `.mil` domain and that these sites have secure HTTPS connections. It doesn't prove that a site is official. Read [what we know about the banner](#what-we-know-about-the-banner).

Most government sites should use the banner, but some should not use the banner. Do NOT use the banner on non-government domains such as a .com or .org.

If you are unable to update to [USWDS 2.8.0](https://github.com/uswds/uswds/releases) (described on GitHub) or higher but still want to include the new language in your banner, we recommend editing your content to the language outlined in the component preview.

## What we know about the banner

No published evidence shows that the banner helps people tell an official, secure government website from an impostor. The USWDS usability studies so far didn't test that. In a [2021 study](https://github.com/uswds/uswds/wiki/2021-07-29-External-Link-Indicator-Research-Findings), participants tended to miss the banner. In a [2024 study](https://github.com/uswds/uswds/wiki/%E2%80%9CZebra-batch%E2%80%9D-component-usability-research-findings-Q1-2024), most participants found and opened it easily. The banner's text and design can be copied onto any website, so it can't be what proves a site is real.

We recommend these instead, as the true ways to show people they're on a secure government website:

- **Integrate with [America.gov](https://america.gov/) and [Login.gov](https://login.gov/).** America.gov gives people one government-run place to start. Login.gov gives them one government-run way to sign in, with [options that resist phishing](https://login.gov/help/create-account/authentication-methods/), like face or touch unlock and security keys. Work toward making those the way people find and sign in to your service. Your team still secures its own pages, permissions, and data.
- **Use a `.gov` domain, or `.mil` for the military, for every website and every email you send.** Only verified U.S. government organizations can [register a `.gov` domain](https://get.gov/domains/eligibility/). An impostor can copy your banner or register a similar name with a different ending, but it can't get a `.gov`. Send email from the same domain, with SPF and DKIM set up and DMARC set to reject, so mail providers know to reject messages that only pretend to come from you.

Until there's evidence for it, treat the banner as a familiar visual element, not a security control.

{% include child-sections.html parent='Banner' %}