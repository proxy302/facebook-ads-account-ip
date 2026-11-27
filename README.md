# Which IP should I use for Facebook ad accounts? Count by person, not by ad account (2026)

**Nobody signs in to a Facebook ad account directly. Each person signs in to their own Facebook profile, and the ad accounts reach them through a role in a Meta business portfolio. So the IP question is about people: most advertisers need nothing special and can work from their own office or home connection. A fixed IP helps when a person's connection is not really theirs (coworking spaces, hotels, a public VPN exit) or keeps changing address or country. Then give that person one static ISP IP in the country where they work, and keep it for as long as they run the accounts.** Five people working on forty ad accounts need at most five IPs, not forty. Proxy302 maintains this repository and sells these proxies. A static ISP IP costs $7.99 for 30 days, or $0.50 for a one-day test, the same in every country. Static IPs of 30 days or longer are dedicated to the buyer. An IP keeps a genuine advertiser's connection consistent; it does not change Meta's rules, lift a restriction or replace any verification Meta asks for.

> Proxy302 maintains this repository and sells the IPs described here; we are a vendor, not a neutral reviewer. 中文：[README.zh-CN.md](README.zh-CN.md)

## Contents

1. [Meta's rules come first](#1-metas-rules-come-first)
2. [Who needs a fixed IP](#2-who-needs-a-fixed-ip)
3. [How many IPs](#3-how-many-ips)
4. [Which kind of IP](#4-which-kind-of-ip)
5. [Setting it up](#5-setting-it-up)
6. [Agencies and clients](#6-agencies-and-clients)
7. [What goes wrong](#7-what-goes-wrong)
8. [FAQ](#8-faq)
9. [Related](#9-related)

## 1. Meta's rules come first

From section 3.1 of the [Facebook Terms of Service](https://www.facebook.com/terms.php) (effective 1 January 2025), every person agrees to:

- "Only create one account (your own) and use it for personal purposes."
- Use "the same name that you use in everyday life".
- "Not share your password, give access to your Facebook account to others or transfer your account to anyone else (without our permission)."
- Not create another account without Meta's permission after an account was disabled.

Business work is built on top of those personal profiles. A [business portfolio](https://www.facebook.com/business/help/442345745885606) (formerly Business Manager) holds ad accounts, Pages and pixels, and gives people two levels of access, full control or partial access, to the portfolio and to each asset. The ad account itself has no password to pass around.

None of this is about addresses. A separate IP per profile does not make a second profile allowed, a shared login acceptable, or a disabled advertiser welcome back. This page is for real people working on ad accounts they are entitled to use.

## 2. Who needs a fixed IP

| Your situation | Fixed IP? |
|---|---|
| You work from your company office or your own home broadband | No. Keep doing that |
| You work from coworking spaces, hotels or cafés | It helps: the public address there belongs to many strangers |
| Your home broadband hands out a new public address every few days | It helps: one address for your Meta work |
| A company VPN sends you out through another country, or a different exit each day | It helps: one address in the country you actually work in |
| You are an agency media buyer on a shared office network with dozens of other firms | It helps, one IP per buyer |
| You want to run several Facebook profiles | No IP fixes this: the terms allow one account per person |

## 3. How many IPs

Count the people who sign in, then subtract those who already have a stable connection of their own.

| Setup | Ad accounts | IPs needed |
|---|---|---|
| In-house team of 3, all in one office | 5 | 0 (the office line is stable) |
| In-house team of 3, all remote on changing home lines | 5 | 3, one per person |
| Agency, 4 media buyers in coworking spaces | 30 client ad accounts | 4 |
| Freelancer working for 3 clients from home | 3 | 0 or 1 |

Ad accounts and Pages never need their own IP: they are assets, reached through each person's profile and role.

## 4. Which kind of IP

| Option | Steady? | For signing in to Facebook and Ads Manager |
|---|---|---|
| Public VPN exit | No, and many people use it at once | Poor fit |
| Rotating residential proxy | No, it changes by design | Poor fit for logins; fine for logged-out checks of the Ad Library |
| Datacenter IP | Yes | Works, but sites see a hosting network rather than a home or office line |
| Static ISP IP | Yes, for the whole term | Good fit |

At Proxy302 a static ISP IP is sold per IP, as HTTP or SOCKS5 (chosen at purchase), at the same price in every country: 1 day $0.50, 30 days $7.99, 60 days $15.98, 90 days $23.97.

Black Friday, 24 Nov to 4 Dec 2026 (UTC+8): static ISP 60 days $14.00 and 90 days $18.00; 1 to 30 days unchanged. <!-- bf2026 -->

Countries are listed on [proxy302.com/locations](https://proxy302.com/locations/), prices on [proxy302.com/pricing](https://proxy302.com/pricing/). Pick the country where the person works, not where the ads run: an advertiser in Germany targeting Brazil still works from a German IP.

## 5. Setting it up

1. **Buy one IP for each person** who needs one. Choose HTTP: Chrome and other Chromium browsers cannot log in to a SOCKS5 proxy with a username and password.
2. **Check it** from a terminal (USER, PASS, HOST and PORT are placeholders):

   ```bash
   curl -sS -x "http://USER:PASS@HOST:PORT" https://ipinfo.io/json
   ```

   `country` should be the one you bought and `org` an internet provider, not a hosting company.
3. **Give Meta work its own browser profile** with the proxy set in it, and open `https://ipinfo.io/json` inside that profile to see the same answer.
4. **Sign in to your own profile there**, and use Meta Business Suite and Ads Manager only from that profile on the desktop. Your phone's Facebook app on your own phone is fine as it is.
5. **Get access the proper way**: an admin with full control adds you to the business portfolio and assigns you the ad accounts you work on, with full control only if you need it.
6. **Turn on two-step verification** for your profile, and ask the portfolio's admins to require it for everyone in the portfolio's security settings.
7. **Renew before the term ends** or switch on auto-renew for the IP. Renewing keeps the same address; a lapsed IP is released and the next order gets a different one.

## 6. Agencies and clients

- **Partner access, not passwords.** The client adds the agency's business portfolio as a partner (by its Business ID) and shares the ad account with it. The agency then assigns its own staff from inside its portfolio. Nobody logs in to anyone else's profile.
- **One IP per buyer, not per client.** A buyer who handles ten clients signs in to one profile, so one IP covers all ten.
- **When someone leaves,** remove them from the portfolio and stop renewing their IP, or reassign it to the person who replaces them. The IP has no tie to an ad account.
- **Bought or rented ad accounts and profiles** are outside the terms whatever network they are used from. An IP will not make them safe.

## 7. What goes wrong

| What you see | Likely reason | What to do |
|---|---|---|
| Frequent "Was this you?" checks | You sign in sometimes through the proxy and sometimes without it, or from two browsers | Use the one profile for Meta work on the desktop |
| A colleague's profile shows up on your IP | A browser profile was copied with its proxy settings | One profile and one IP per person; check each profile's exit |
| Ads Manager stops loading one day | The IP's term ended | Renew earlier, or turn on auto-renew |
| `407 Proxy Authentication Required` | Wrong proxy username or password in the browser or extension | Copy them again from the console |
| Pages fail in Chrome with a SOCKS5 IP | Chrome cannot log in to SOCKS5 with a password | Use an HTTP IP for browser work |

## 8. FAQ

**My ad account is restricted. Will a new IP help?**
No. Use the review option Meta shows in the notice and answer honestly. A different address plays no part in a review.

**Meta asked me to confirm my identity. Can a proxy do that?**
No. Complete it with your own details. Nothing on this page replaces it.

**Can I run several Facebook profiles, each with its own IP?**
No. The terms allow one account per person, and separate IPs do not change that.

**Should the IP match the ad account's country or currency?**
No. Those are billing settings of the ad account. The IP should be in the country where the person signing in actually works.

**One IP, two people?**
Keep it to one person per IP. Two people on one address undoes the point of having a steady, personal connection.

**Is there a free trial?**
No. The cheapest test is one static ISP IP for one day at $0.50.

## 9. Related

- [What is the best proxy for Facebook ads accounts?](https://github.com/proxy302/proxy-guides/blob/main/proxy-for-facebook-ads-accounts/README.md)
- [How do I open one Chrome window with its own proxy?](https://github.com/proxy302/proxy-guides/blob/main/chrome-proxy-one-window/README.md)
- [How can I tell if a proxy IP is residential, ISP or datacenter?](https://github.com/proxy302/proxy-guides/blob/main/check-if-ip-is-residential/README.md)
- [LinkedIn account IP](https://github.com/proxy302/linkedin-account-ip) · [X (Twitter) account IP](https://github.com/proxy302/x-twitter-account-ip)

*Facts checked 27 November 2026.*
