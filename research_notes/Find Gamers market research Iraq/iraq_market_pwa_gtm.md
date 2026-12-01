# Iraq (and MENA) Gaming Market + PWA Go-to-Market Considerations for "Find Gamers"

Research date: 2026-12-01. Method note: page fetches to datareportal.com, intellinews.com and ar-pay.com were blocked by this session's network, so several figures come from search-engine summaries of those pages rather than direct reads. Each such item is flagged "(via search summary)". All figures dated; estimates flagged.

## 1. Iraq demographics & connectivity

### Takeaway
Iraq is a very young (median age ~21), heavily online (~84-92% social media reach), Android-dominant (~80% of mobile web traffic) market, but connectivity is politically fragile: the state cuts the internet nationwide on exam mornings every year (100+ shutdowns since 2023), and 5G is only just arriving (Zain commercial launch reported Aug 2026).

### Cited Findings
- Internet users: 38.0 million at start of 2025, 81.7% penetration — [DataReportal Digital 2025: Iraq](https://datareportal.com/reports/digital-2025-iraq) (via search summary).
- Internet users: 39.6 million, 83.8% penetration, +1.8M (+4.7%) vs Oct 2024 — [DataReportal Digital 2026: Iraq](https://datareportal.com/reports/digital-2026-iraq) (via a secondary-source search summary; not read directly).
- Comparison: 36.22 million internet users Jan 2024 — [DataReportal Digital 2024: Iraq](https://datareportal.com/reports/digital-2024-iraq) (via search summary).
- Social media user identities: 40.1 million (84.9% of population) in Oct 2025 — [DataReportal Digital 2026: Iraq](https://datareportal.com/reports/digital-2026-iraq); 44.2 million (91.6%) in Oct 2026 — [DataReportal Digital 2027: Iraq](https://datareportal.com/reports/digital-2027-iraq) (both via search summary; "user identities" may not equal unique people).
- Cellular connections: 50.8 million end-2025 (~108% of population) — [DataReportal Digital 2026](https://datareportal.com/reports/digital-2026-iraq); 50.2 million late 2026 (~104%) — [DataReportal Digital 2027](https://datareportal.com/reports/digital-2027-iraq) (via search summary). Multi-SIM use is common.
- Median age: 20.8 (late 2025, per a secondary blog citing Digital 2026) and 21.1 (end 2026, per Digital 2027 page) — [DataReportal Digital 2027: Iraq](https://datareportal.com/reports/digital-2027-iraq) (via search summary; minor inconsistency between sources).
- Implied population (from 39.6M = 83.8%): ~47 million — derived from [DataReportal Digital 2026](https://datareportal.com/reports/digital-2026-iraq) (calculation, not a stated figure).
- Mobile OS share (mobile only, StatCounter, Jun–Sep 2026): Android ~79–82%, iOS ~17–21% (e.g., Jun 2026 Android 81.19% / iOS 18.79%) — [StatCounter Iraq mobile OS](https://gs.statcounter.com/os-market-share/mobile/iraq). All-platform view Jun 2026: Android 49.56%, Unknown 26.36%, iOS 12.12%, Windows 8.29% — [StatCounter Iraq all platforms](https://gs.statcounter.com/os-market-share/all/iraq/2025).
- 5G: Zain Iraq reported as first operator to commercially launch 5G (Aug 2026) — [MEA Tech Watch, 2026-08-07](https://meatechwatch.com/2026/08/07/zain-iraq-becomes-first-operator-in-the-country-to-launch-commercial-5g-services/) (single source, not independently corroborated). Asiacell opened a 5G lab at Al-Nahrain University and is preparing commercial rollout (Apr 2026) — [PR Newswire, 2026-04-14](https://tools.prnewswire.com/en-us/live/20823/release/20260414EN31508). State 5G carrier (NMTC) created 2025; licence signing frozen by a judge Oct 2025 — [Shafaq News](https://www.shafaq.com/en/Report/Judicial-freeze-Iraq-s-new-national-5G-carrier-on-hold); minister vowed to revive it (May 2026) — [Shafaq News](https://shafaq.com/en/Economy/Communications-Minister-vows-to-revive-stalled-5G-operator-in-Iraq); NMTC launch — [Iraq Business News, 2025-09-02](https://www.iraq-businessnews.com/2025/09/02/iraq-launches-5g-telecom-company/).
- Mobile data cost: No cable.co.uk/ITU Iraq per-GB figure retrieved. Proxy only: travel eSIM averages ~$1.76/GB across listed plans — [Travel eSIM Expert](https://travelesimexpert.com/iraq-esim-price-comparison/) (travel eSIMs, not local prepaid rates; local rates are likely lower). An ITU-derived monthly mobile basket of ~US$11.40 for Iraq in 2025 is cited — [StatRanker](https://statranker.org/?p=6860) (basket, not per-GB; low-confidence aggregator). Global average 1GB price US$2.59 — [Cable.co.uk](https://Cable.CO.UK/mobiles/worldwide-data-pricing/).
- Exam shutdowns 2025: Ministry of Communications announced on 19 May 2025 it would cut internet on exam days at the Education Ministry's request, approved by the Council of Ministers — [Internet Society](https://news.internetsociety.org/iraq-to-shutdown-internet-during-2025-exam-period/). Typical window ~06:00–08:00 local, 1–2 hours; middle-school round 20 May–4 Jun; high-school round from ~1 Jul (Cloudflare/IODA saw drop 06:00–07:45 on 1 Jul); second round incl. 28 Aug national; Kurdistan Region ran its own shutdowns 23 Aug–8 Sep 2025 (last 06:30–07:45) — [ISOC Pulse 1 Jul](https://pulse.internetsociety.org/en/shutdowns/internet-shutdown-for-iraq-exam-1-july-2025), [ISOC Pulse 28 Aug](https://pulse.internetsociety.org/en/shutdowns/internet-shutdown-for-iraq-exam-28-august-2025), [ISOC Pulse Kurdistan 8 Sep](https://pulse.internetsociety.org/en/shutdowns/exams-shutdown-kurdistan-iraq-8-september-2025/).
- ISOC Pulse counts >100 exam-related shutdowns in Iraq since 2023 — [ISOC Pulse blog](https://pulse.internetsociety.org/blog/iraq-to-shutdown-internet-during-2025-exam-period).
- Telegram was blocked nationally in Aug 2023 over alleged security concerns — [JURIST, Aug 2023](https://www.jurist.org/news/2023/08/iraq-blocks-messaging-app-telegram-over-alleged-national-security-fears/).

### Inferences
- Exam shutdowns hit early mornings, which is low-traffic for gaming anyway, so the direct usage impact is modest; the bigger impact is that the exam season (May–Sep) suppresses student play and the app must tolerate abrupt full disconnects (queue offline writes, resume sessions, never charge for a paid session interrupted by a network-wide outage).
- An Android-first build (~80% of mobile) aligns well with a PWA + later TWA on Google Play; iOS (~18–20%) is a meaningful but secondary segment whose PWA limitations are acceptable at launch.
- 5G is too new to plan around; design for 4G/variable 3G and Wi-Fi.

### Gaps
- Could not read DataReportal directly: no confirmed figures for median mobile/fixed download speeds, gender split of social users, or platform ad-reach (YouTube/TikTok/Snapchat/Instagram) for Iraq 2026.
- No authoritative local per-GB price (cable.co.uk Iraq row not retrieved). No 2026 exam-shutdown schedule found (2026 shutdowns very likely recurred, but not verified in this pass).
- 4G coverage % (GSMA) not retrieved.

## 2. Iraq gaming market size, game popularity and regulatory risk

### Takeaway
No credible Iraq-specific figure from Newzoo/Niko exists in open sources; low-confidence estimates put Iraq's games market at roughly $0.4–0.5B (2025). It is mobile-first and PUBG Mobile–centric, but the regulatory climate is hostile and escalating: Roblox banned (Oct 2025), an announced Interior Ministry suspension of PUBG/Fortnite/Roblox (Oct 2025), and a Ludo ban (Dec 2025).

### Cited Findings
- Overall Iraq video game market: USD 440 million in 2025, projected USD 593 million by 2032 — [6Wresearch](https://www.6wresearch.com/industry-report/iraq-video-game-market-2020-2026) (ESTIMATE; low-transparency market-research vendor).
- Iraq game consoles market revenue US$45.2m in 2024 — [Statista Market Insights](https://statista.com/outlook/cmo/consumer-electronics/gaming-equipment/game-consoles/iraq) (model estimate).
- Iraq download games segment projected US$97.07m in 2024, ARPU US$14.89 — [Statista](https://statista.com/outlook/dmo/digital-media/video-games/download-games/iraq) (older projection, ESTIMATE).
- Niko Partners MENA coverage focuses on MENA-3 (Saudi, UAE, Egypt); Iraq not broken out in free coverage. MENA-3 games market $2bn (2024) -> $2.8bn by 2029 (6.8% CAGR) — [PocketGamer.biz, Jul 2025](https://www.pocketgamer.biz/mena-3-games-market-set-to-reach-28bn-by-2029); 72M gamers end-2024 -> 84.3M by 2029 — [Niko Partners Substack](https://substack.nikopartners.com/p/the-future-of-gaming-in-mena-3-understanding). Sports is #1 genre on PC/console, #2 on mobile (behind puzzle) in MENA-3 — same source.
- Top Iraqi esports earners (Jan 2025): HAMODY ~$191.46k, LORD ~$184k — [Statista](https://statista.com/statistics/1389276/iraq-top-5-esports-players-based-on-total-winnings) (via search summary).
- Iraqi youth have been dubbed the "PUBG generation"; coffee shops were a common venue for play — [Arab News/AFP, 2021](https://www.arabnews.pk/node/1859856); [The National](https://www.thenationalnews.com/mena/iraq/young-iraqis-escape-horrors-of-real-life-conflict-on-a-virtual-battleground-1.1224441).
- 2019 PUBG/Fortnite ban: Parliament voted unanimously in April 2019 to block PUBG and Fortnite, following Moqtada al-Sadr's call; a full ban required cabinet action and enforcement was weak — [Al Jazeera, May 2019](https://www.aljazeera.com/news/2019/05/iraq-government-bans-computer-games-including-pubg-190505093722737.html); [Middle East Eye](https://www.middleeasteye.net/news/iraqs-parliament-votes-ban-popular-pubg-and-fortnite-video-games); [PC Gamer](https://www.pcgamer.com/fortnite-and-pubg-are-now-banned-in-iraq).
- Jan 2024: Security Media Cell announced closure of nine video games in coordination with the media regulator — [Shafaq News](https://shafaq.com/en/Iraq/Iraq-to-ban-9-video-games-fueling-violence) (via search summary).
- Oct 2025: Ministry of Communications announced nationwide Roblox ban after a Federal Supreme Court ruling, citing child exploitation/cyber-extortion via chat — [Shafaq News](https://shafaq.com/en/society/Baghdad-blocks-Roblox-over-child-safety); [Rudaw](https://www.rudaw.net/english/middleeast/iraq/201020252); [PocketGamer.biz](https://www.pocketgamer.biz/iraq-bans-roblox-over-child-safety-concerns). KRG (Kurdistan) also banned Roblox — [Rudaw](https://www.rudaw.net/english/kurdistan/301020254).
- Oct 20, 2025: Interior Ministry announced a ban/suspension of "violent" electronic games, naming PUBG, Fortnite and Roblox, to take effect over the following months, under Law No. 2 of 2013 — [bne IntelliNews](https://www.intellinews.com/roblox-fortnite-banned-in-iraq-over-child-safety-concerns-407177/) (via search summary; page not read).
- PUBG competitive play nonetheless continued in 2026 (PMNC Iraq 2026 Spring held, Iraqi team at PUBG Mobile World Cup) — see Section 3. This suggests the PUBG suspension was not (fully) enforced as of mid-2026.
- Dec 9, 2025: Ministry of Communications (Minister Hiyam al-Yasiri) blocked Ludo citing "cyber extortion" tied to betting; enforcement scope unclear — [Shafaq News](https://www.shafaq.com/en/society/Iraq-blocks-Ludo-over-dangerous-threats-to-families); [Kurdistan24](https://www.kurdistan24.net/en/story/880158). IraqiNews pages dated July 2026 conflict on timing — [IraqiNews](https://www.iraqinews.com/iraq/iraq-bans-online-ludo-game-over-social-concerns/).
- Global context: Free Fire + Free Fire Max were #3 most downloaded mobile games worldwide in 2025 (279.6M installs), Roblox #2 (286M) — [PocketGamer.biz / AppMagic](https://www.pocketgamer.biz/the-most-downloaded-mobile-games-of-2025).
- PUBG Mobile UC is sold in Iraq via local voucher resellers (global server) — [Ar-pay](https://ar-pay.com/en-iq/product/pubg-mobile-600-60-uc); [Recharge.com](https://www.recharge.com/es/iq/pubg).

### Inferences
- PUBG Mobile is the anchor title for an Iraq launch (esports, creators and telco investment all orbit it), but it carries legal tail risk; the product should be multi-game (CoD Mobile, Free Fire, EA FC/eFootball, Mobile Legends) so a single-title block does not kill the app.
- The regulator's repeated justification is chat-enabled child exploitation/extortion (Roblox, Ludo). A teammate-finder with voice/DM and paid sessions sits squarely in that risk zone: 18+ (or strict age gating), robust reporting/blocking, no gambling/betting mechanics, and coins that are not cash-out-able by minors are essential to avoid being the next ban.
- The coin wallet must not resemble betting (Ludo ban reasoning).

### Gaps
- No Newzoo/Niko/Sensor Tower/AppMagic Iraq-specific player counts, revenue, or top-grossing/download charts found in open sources. No mobile vs console vs PC split for Iraq.
- No sourced data on PlayStation ownership, EA FC culture, gaming-café counts, or Steam usage in Iraq (search returned only PUBG/café anecdotes). Iraq's FIFA/PlayStation-café culture is widely assumed but unverified here.
- No current (late 2026) confirmation of whether PUBG Mobile is actually blocked at ISP level; status of Jawaker in Iraq not found.

## 3. Creators, streamers and esports

### Takeaway
Iraq has globally significant PUBG Mobile creators (Million Roses, Hb1, Atro, TiMoR claims) and an active, telco-sponsored PUBG esports scene led by Zain Iraq and Kurdish org iKURD; but creator monetization via TikTok is being squeezed by the Central Bank (TikTok agent payments halted, influencers classified high-risk), which creates an opening for alternative creator income such as paid sessions.

### Cited Findings
- Million Roses (Iraqi PUBG creator): ~6.63M YouTube subs, 3.2M Facebook, 1.4M Instagram, 788K TikTok; described as 6th most subscribed YouTuber in Iraq — [Sportskeeda Wiki](https://wiki.sportskeeda.com/youtube/who-is-million-roses) (data dated ~Aug 2022; stale).
- Atro described as the most subscribed PUBG Mobile YouTuber in the world (2022) — [Sportskeeda](https://www.sportskeeda.com/esports/5-subscribed-pubg-mobile-youtubers-2022).
- Hb1: Baghdad/Erbil PUBG Mobile creator, ~3M combined followers (YouTube + Instagram) — [CreatorDB, Jul 2026](https://creatordb.app/creatorstats/hb1/).
- Iraqi gaming creator list led by TiMoR at ~5.7M followers (platform/date unclear) — [Yoloco](https://yoloco.io/top-youtubers-gaming-iraq) (low confidence).
- Mohammed Abdul Hussein profiled as Iraq's most popular gaming streamer — [Deccan Chronicle](https://www.deccanchronicle.com/in-focus/130921/iraqs-most-popular-gaming-streamer-mohammed-abdul-hussein.html) (via search title only; details not verified).
- Top Iraqi gaming TikTok accounts per Heepsy (Sep 2026) were mostly ~100K followers in the excerpt — [Heepsy](https://www.heepsy.com/top-tiktok/gaming/iraq).
- Zain Iraq hosted PMNC Iraq Spring 2025 grand finals in Baghdad; 7,319 players in qualifiers; winner seeded into PUBG Mobile Super League — [Zain Iraq](https://www.iq.zain.com/en/about-us/media-coverage/zain-iraq-hosts-pubg-mobile-national-championship-reinforcing-its-leadership-youth-empowerment-and-esports-development); [Liquipedia PMNC Iraq Spring 2025](https://liquipedia.net/pubgmobile/PUBG_Mobile_National_Championship/Iraq/2025/Spring).
- iKURD Esports (Kurdistan): 1st PMNC Iraq 2026 Spring (Apr 2026; Lost Savage 2nd, Rage Esports 3rd), 9th PMGO 2026 S1 MENA Finals (May 2026), 7th PMSL MENA Spring 2025 — [Liquipedia iKURD](https://liquipedia.net/pubgmobile/IKURD_ESPORTS).
- A Kurdistan/Iraq team competed at the PUBG Mobile World Cup (Esports World Cup 2026) and advanced to the Survival Stage — [Rudaw](https://rudaw.net/english/categories/world/1078743); [Rudaw](https://rudaw.net/english/categories/world/1078755).
- PUBG Mobile is a title at the inaugural Esports Nations Cup (Nov 3–8, 2026); Team Iraq listed in the MENA qualifier — [PocketGamer.biz](https://www.pocketgamer.biz/pubg-mobile-joins-the-esports-nations-cup-2026-as-its-16th-competitive-title); [Esports Charts](https://escharts.com/teams/pubg-mobile/iraq).
- Zain Iraq signed an MoU with KRAFTON (Apr 2025) to bring Krafton's portfolio to subscribers under Zain Esports — [Zain Iraq](https://www.iq.zain.com/en/personal/about-us/media-coverage/zain-iraq-signs-mou-krafton-elevate-subscribers-gaming-and-esports-experience).
- Central Bank of Iraq directed banks/financial institutions to suspend transactions with TikTok intermediaries (agents) in Iraq (Dec 2024), disrupting gift/coin purchases and creator income — [Rudaw, Dec 2024](https://www.rudaw.net/english/middleeast/iraq/01122024); [Shafaq News](https://shafaq.com/en/Report/Iraq-blocks-TikTok-payments-igniting-controversy-over-digital-freedom-and-control).
- 2026: CBI ordered banks/e-payment firms to classify social media influencers as high-risk clients; >11,000 creators under enhanced scrutiny — [Shafaq News](https://www.shafaq.com/en/Report/Iraq-s-influencers-How-CBI-rules-could-push-a-booming-digital-economy-underground). New fees on influencers — [Arab News](https://www.arabnews.pk/node/2595059/media).
- TikTok reported banning >346,000 hosts and shutting ~650,000 live streams in Iraq in one reporting period; Iraq records the highest TikTok violations in MENA — [Shafaq News](https://shafaq.com/en/society/Iraq-records-highest-TikTok-violations-in-MENA). Communications Ministry has repeatedly floated a TikTok ban — [Arab News](https://www.arabnews.pk/node/2483781/media).

### Inferences
- Paid sessions with streamers directly address a monetization gap created by CBI's TikTok restrictions, but the same CBI rules (influencers = high-risk KYC clients) will apply to payouts from Find Gamers; payouts must go through licensed e-money (ZainCash/Qi/FIB) with KYC.
- Zain is the natural first telco partner (existing PUBG esports, Krafton MoU, 5G first-mover); Kurdistan orgs like iKURD are strong partners for Kurdish-speaking audience.

### Gaps
- No verified current (2026) ranking of top Iraqi gaming streamers by platform; no data found on Kick or Twitch usage in Iraq. Iraqi Esports Federation details not retrieved.

## 4. Cultural and payments factors

### Takeaway
Payments infrastructure is maturing fast (ZainCash ~95% of mobile payments; Qi Card 12M+ users; e-payments $16.7B in Jan–Jul 2026), making an in-PWA coin wallet feasible without app-store fees. Cultural/language specifics (mixed-gender norms, Kurdish dialects) were not well covered by sources found and rely on inference.

### Cited Findings
- ZainCash accounts for ~95% of mobile payments per central bank data; CEO says Iraq is "5 years behind" in digital payments, constrained by cash reliance and low fees — [AGBI, Jun 2026](https://www.agbi.com/banking-finance/2026/06/zaincash-ceo-iraq-is-5-years-behind-in-digital-payments/).
- Qi Card: >12M Iraqis, >70,000 POS; 6 of 10 Qi payments start from a smartphone wallet or QR — [Zawya press release](https://www.zawya.com/en/press-release/events-and-conferences/how-qi-card-is-digitising-iraqs-financial-future-at-scale-igk66h3v) (company-sourced).
- First Iraqi Bank (FIB): digital transactions +85% 2024->2025 and +70% in H1 2026 (company figure) — [The National, Sep 2026](https://www.thenationalnews.com/news/mena/2026/09/20/how-iraqs-first-digital-bank-is-reshaping-cash-driven-economy/).
- E-payments in Iraq totaled IQD 25.4 trillion (~$16.71B) in Jan–Jul 2026 — [Shafaq News citing Eco Iraq Observatory](https://shafaq.com/ar/Economy/Iraq-s-digital-payments-reach-16-7B-in-2026).
- CBI plan: all government payments to electronic channels by July 2026; national instant-payment platform — [Fintech Times](https://thefintechtimes.com/the-fintech-ecosystem-in-the-middle-east-iraq-in-2026/).
- Asiacell, Qi Card and Digital Zone partnership on digital payments — [IBS Intelligence](https://ibsintelligence.com/ibsi-news/asiacell-qicard-digital-zone-join-forces-to-reshape-digital-payments-in-iraq).

### Inferences
- Integrate ZainCash first (dominant), then Qi/FIB; carrier billing (Zain/Asiacell credit) is a likely additional rail but unverified.
- Arabic (Iraqi dialect) RTL UI is mandatory; Kurdish Sorani (Arabic script, RTL) for Sulaymaniyah/Erbil and Badini/Kurmanji (often Latin or Arabic script) for Duhok — standard knowledge, not sourced in this pass.
- Given conservative norms and the regulator's child-safety focus, offer gender-filtered matchmaking, voice-off defaults, women-only lobbies, and avoid profile photos by default (inference).

### Gaps
- No sources found on mixed-gender gaming interaction norms in Iraq, female gamer share, or Kurdish-language gaming content demand.
- No source confirmed carrier-billing availability for third-party web apps in Iraq.

## 5. PWA technical suitability

### Takeaway
A PWA is well suited to an Android-dominant, data-sensitive market and avoids app-store fees on coins; iOS works but with install friction (Add to Home Screen required for push) and push reliability quirks. A TWA wrapper allows a later Google Play listing.

### Cited Findings
- iOS/iPadOS 16.4+: web push works only for Home Screen web apps, not Safari tabs — [MagicBell guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide); [firt.dev iOS PWA notes](https://firt.dev/notes/pwa-ios/).
- iOS 18.4 (Mar 2025) added Declarative Web Push (notification shown without service worker running) and Screen Wake Lock; iOS 26 opens Home Screen sites as web apps by default — [MagicBell guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide) (secondary; verify vs WebKit blog).
- No silent/background push on iOS; every push must show a visible notification — [MagicBell guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide).
- Reliability: iOS PWA push subscriptions sometimes revoked outside user interaction; `pushsubscriptionchange` unsupported — [WebKit Bugzilla 273063](https://bugs.webkit.org/show_bug.cgi?id=273063); token expiration issues reported Jun 2025 — [Apple Developer Forums](https://developer.apple.com/forums/thread/786360).
- WebKit storage policy (2023): up to 60% of disk per origin, 80% total — [MagicBell guide](https://www.magicbell.com/blog/pwa-ios-limitations-safari-support-complete-guide).
- Twitter Lite PWA: ~600KB vs 23.5MB Android app, up to 70% data savings, aimed at emerging markets with slow networks — [web.dev case study](https://web.dev/case-studies/twitter).
- Ola PWA ~200KB vs 60MB app (2017) for smaller Indian cities; Konga PWA 92% less data on first load; Tokopedia PWA 5x conversion vs old mobile site — [Mobiloud](https://mobiloud.com/blog/progressive-web-app-examples) (secondary; some figures weakly sourced); [Think with Google PWA PDF](https://www.thinkwithgoogle.com/_qs/documents/1964/1008-Progressive-Web-Apps.pdf).
- Trusted Web Activity described as the most cost-effective way to put a PWA on Google Play — [PWA Book ch. 2](https://pwa-book.awwwards.com/chapter-2).

### Inferences
- Coins sold on the web bypass Apple/Google IAP fees; but if wrapped as a TWA on Play, Google Play billing policy for digital goods applies (likely requiring Play Billing or user-choice billing where offered) — check before listing (not verified in this pass).
- WebRTC voice in installed PWAs is generally feasible on Android Chrome and iOS Safari; on iOS, background audio when the PWA is backgrounded is unreliable — recommend deep-linking to Discord/in-game voice as a fallback (inference; not sourced).
- Shell <1MB, aggressive caching, low-res avatars, and an offline queue fit Iraq's shutdown pattern.

### Gaps
- No primary WebKit-blog confirmation fetched; no source retrieved on WebRTC/background audio limits in iOS PWAs or Google Play's digital-goods billing rules for TWAs in Iraq.

## 6. Go-to-market tactics proven in Iraq/MENA

### Takeaway
The proven levers in Iraq are telco-sponsored PUBG tournaments (Zain), creator partnerships, and Telegram/TikTok community channels, tempered by platform-block risk (Telegram blocked 2023, TikTok ban threats).

### Cited Findings
- Zain Iraq's PMNC drew record participation and media coverage (7,319 players in Spring 2025 qualifiers) — [Zain Iraq](https://www.iq.zain.com/en/about-us/media-coverage/record-breaking-participation-and-media-coverage-zain-iraq-concludes-pubg-mobile-national-championship).
- Zain Esports banner + Krafton MoU (Apr 2025) — [Zain Iraq](https://www.iq.zain.com/en/personal/about-us/media-coverage/zain-iraq-signs-mou-krafton-elevate-subscribers-gaming-and-esports-experience).
- Asiacell's bundle partnerships are in video streaming (1001 OTT, May 2026; StarzPlay; LaLiga) rather than gaming — [Iraq Business News, May 2026](https://www.iraq-businessnews.com/2026/05/12/1001-partners-with-asiacell-for-telco-bundled-streaming/). No Asiacell gaming bundle found.
- Coffee shops historically a venue for group PUBG play — [Arab News/AFP](https://www.arabnews.pk/node/1859856).
- Telegram blocked Aug 2023 — [JURIST](https://www.jurist.org/news/2023/08/iraq-blocks-messaging-app-telegram-over-alleged-national-security-fears/).

### Inferences
- Sequence: (1) sign 10–20 mid-tier Iraqi PUBG/CoD creators for paid-session launch (they need non-TikTok income); (2) run weekly community scrims/cups with Kurdish and Arab orgs (iKURD, Rage, Lost Savage); (3) pitch Zain for a zero-rated or co-branded tournament + ZainCash coin top-ups; (4) seed in universities and cafés with QR "find a squad" posters; (5) diversify community channels (Telegram + WhatsApp Channels + Instagram) given block risk.
- Time launch outside May–Sep exam season, or ride summer holidays after exams end.

### Gaps
- No data on Iraqi university esports clubs, gaming-café counts, or Telegram gaming channel sizes. Iraqi Esports Federation activities not found.
