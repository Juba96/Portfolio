# Iraq (incl. Kurdistan Region): Payment Rails, DCB, Virtual-Currency and Payout Regulation for a Consumer Gaming PWA

Research date: 2026-12-01. Method: web search (about 17 queries). Direct page fetches to shafaq.com and cmc.iq failed because the session network blocks them, so many facts come from search-result summaries of those pages, not full-text reads. Treat every figure as "verify before relying on it". Where a source gives no year, this is noted.

---

## 1. Direct carrier billing (DCB): operators, market share, web/PWA support, aggregators, terms

### Takeaway
Zain Iraq and Asiacell are the only realistic DCB partners as of December 2026. Both have run Google Play DCB through DOCOMO Digital (now defunct), and Asiacell runs its own master aggregator, IQ Services. Korek is being shut down by the CMC, at least outside Kurdistan, as of 1 November 2026, so it is a poor integration target. I found no public evidence of web/PWA DCB terms in Iraq (price points, caps, revenue share, consent flow); these have to come from operator or aggregator negotiation.

### Cited Findings
**Market structure**
- 2022 subscriber shares: Zain 41.9%, Asiacell 39.2%, Korek 18.9%. Korek's base shrank about 30% between 2015 and 2022, down from a 34.8% share peak in 2015. — [AGBI, Jan 2024](https://www.agbi.com/analysis/industry/2024/01/iraqs-biggest-telecoms-firms-tap-into-resurgent-market/)
- As of Q3 2024, Zain was said to have the largest share, with Asiacell close behind; Korek dominated the Kurdistan Region. — summarized via search from [Capacity / TowerXchange-sourced profile](https://capacityglobal.com/news/country-profile-iraq/)
- Opensignal (Jan 2025) gave Asiacell the top network-experience awards. — [Opensignal Jan 2025](https://insights.opensignal.com/reports/2025/01/iraq/mobile-network-experience)
- Asiacell was described as having about 16 million customers (2022 press release). — [Telemedia, 2022](https://www.telemediamagazine.com/asiacell-iraq-choose-mcp-insight-to-protect-its-16m-customers-from-fraudulent-dcb-traffic/). A DOCOMO Digital release claims Zain's DCB gaming platform reached "more than 16 million subscribers" (year not given). — [Mobile Payments Today](https://www.mobilepaymentstoday.com/news/docomo-digital-zain-launch-mobile-gaming-with-direct-billing-in-iraq/)

**Korek shutdown (critical, 2026)**
- Korek's national licence (issued 2007) expired in 2022. The CMC cancelled a September 2025 debt settlement on 2 June 2026, ordered seizure of Korek's assets on 9 August 2026, and pushed its deadline back to 1 November 2026 at the request of parliament's communications committee. It then began shutting down Korek's network and switching centres across 14 provinces. The reported debt is about IQD 2 trillion (about USD 1.5bn). The CMC says it wants a new third national operator. — [DCD](https://www.datacenterdynamics.com/en/news/iraqs-cmc-pushes-to-shut-down-korek-telecoms-mobile-network/); [Telecom Review ME](https://www.telecomreview.com/articles/telecom-operators/29579-korek-telecom-faces-closure-as-iraq-signals-market-reset/); [Peregraf](https://peregraf.com/en/news/11777); [Kurdistan24](https://www.kurdistan24.net/en/story/931793/korek-subscribers-fear-disruption-as-iraq-moves-to-shut-down-network); [Wikipedia](https://en.wikipedia.org/wiki/Korek_Telecom)
- Court rulings conflict. Rusafa court suspended the CMC's actions on 23 August 2026, then upheld the CMC suspension on 26 August. The CMC says the ruling reinstated only the debt settlement, not operations. — [Peregraf](https://peregraf.com/en/news/12589); [Iraqi News](https://www.iraqinews.com/iraq/korek-telecom-iraq-cmc-lawsuit-settlement-dispute-2026/); [Channel8](https://channel8.com/english/news/63373)
- A secondary vendor guide says the 13 September 2026 CMC notice named Asiacell and Zain as "the two licensed mobile companies". Sources disagree on whether Korek keeps operating inside the Kurdistan Region. — [BroadNet A2P guide 2026](https://www.broadnet.me/blog/iraq-a2p-sms-guide-2026); [MobiMatter eSIM guide 2026](https://mobimatter.com/guides/iraq-esim-guide-30-questions-best-esim-for-iraq-2)

**Existing DCB deployments and aggregators**
- Google Play lists Iraqi carrier billing as an accepted payment method. — [Google Play Help (IQ)](https://support.google.com/googleplay/answer/2651410?hl=en&co=GENIE.CountryCode%3DIQ)
- Zain Iraq says it was the first Iraqi operator to offer Google Play purchases from phone balance, built with Google and DOCOMO Digital. — [Zain Iraq](https://www.iq.zain.com/en/first-time-iraq-android-subscribers-can-purchase-apps-games-and-digital-content-google-play-directly-phone-balance-exclusive-service-zain-iraq); [Zain Iraq Google Play page](https://www.iq.zain.com/en/direct-payment-service-google-play-store)
- Zain Iraq also launched carrier billing with SLA Digital, an operator-side DCB API platform. — [Zain Iraq](https://www.iq.zain.com/en/zain-iraq-launches-carrier-billing-with-sla-digital)
- DOCOMO Digital enabled Google Play DCB and Huawei AppGallery DCB for Asiacell. — [Cision](https://news.cision.com/docomo-digital-ltd-/r/docomo-digital-enables-google-play-carrier-billing-for-asiacell,c3450718); [Cision AppGallery](https://news.cision.com/docomo-digital-ltd-/r/docomo-digital-enables-huawei-appgallery-carrier-billing-for-asiacell,c3408034)
- Zain Iraq and DOCOMO Digital launched a DCB-billed mobile-gaming subscription platform, which is precedent for gaming subscriptions billed to the phone bill. — [Mobile Payments Today](https://www.mobilepaymentstoday.com/news/docomo-digital-zain-launch-mobile-gaming-with-direct-billing-in-iraq/)
- Asiacell's internal master aggregator is IQ Services (IQ Services DMCC, a VAS aggregator founded in 2010), which manages all merchants offering services on Asiacell. In June 2022 Asiacell hired MCP Insight for anti-fraud and compliance monitoring of VAS and DCB. — [Iraq Business News, Jun 2022](https://www.iraq-businessnews.com/2022/06/20/asiacell-chooses-mcp-insight-for-anti-fraud-and-compliance-monitoring/); [MCP Insight](https://mcpinsight.com/asiacell-iraq-partners-mcp-insight/)
- A November 2026 GitHub planning PR says Zain, Asiacell and Korek integrations are "gated on merchant approval and sandbox credentials". This is a project plan, not evidence of live merchant DCB. — [GitHub](https://github.com/orvexdcb/Super_phone/pull/17)

**Regulation**
- The CMC published a "Framework regulations for digital platforms and services" (English PDF, uploaded March 2025). It covers registration of service providers and CMC powers to monitor and regulate digital platforms operating in Iraq. I could not read the full text because cmc.iq is blocked from this session. — [CMC PDF](https://cmc.iq/ar/wp-content/uploads/2025/03/Framework-regulations-for-digital-platforms-and-services-en.pdf)
- A secondary vendor guide (2026) on CMC A2P SMS rules covers sender IDs. — [BroadNet](https://www.broadnet.me/blog/iraq-a2p-sms-guide-2026)

### Inferences
- DOCOMO Digital, which powered both operators' Google Play DCB, went into liquidation in 2023 (from general knowledge, not verified in this session). Store-billing connections have probably moved to other providers. For a non-store web/PWA merchant, the practical routes are Asiacell via IQ Services, Zain via SLA Digital or its own VAS team, or a regional aggregator with existing Iraqi connections. No aggregator presence (Tpay, Digital Virgo, Timwe, Fortumo/Boku, Centili/Infobip, Telecoming, Mondia) was confirmed for Iraq in this session; ask each one directly.
- Asiacell's use of MCP Insight implies anti-fraud script injection and consent monitoring, so a web/PWA flow will probably need operator-hosted payment pages with OTP or PIN, or header enrichment on mobile data, plus fraud scripts. This matches typical MENA DCB practice; the Iraq specifics are unverified.
- MENA DCB merchant revenue share is typically 30–60% net of tax and operator share. Assume the lower end for Iraq and add the 20% telecom levy risk (section 3) until terms are negotiated.
- Kurdistan exposure: if Korek is offline or in limbo, Kurdish users on Korek SIMs may be unbillable. Plan wallet or card fallback in the KRG.

### Gaps
- No public data found on Iraqi DCB price points, daily or monthly caps, one-off vs subscription support for web merchants, settlement periods, or merchant revenue share.
- No CMC VAS or premium-SMS consent rules (double opt-in, unsubscribe keywords) were found. The CMC site is unreachable from this session; check cmc.iq and Arabic terms such as "خدمات القيمة المضافة".
- No 2025–2026 subscriber counts from operators.
- Korek's status in the KRG after November 2026 is unresolved.

---

## 2. Digital wallets, gateways and cards: collection and payouts

### Takeaway
The main collection and payout rails are ZainCash (the first CBI-licensed wallet, with a documented redirect gateway API and dashboard bulk disbursement), Qi Card / SuperQi (about 10–11 million cardholders, driven by state salaries), and FIB (First Iraqi Bank, about 1.3 million customers, with a payments API and SDKs). All settle in IQD. Most need a locally registered merchant entity.

### Cited Findings
- **ZainCash gateway:** v2 redirect flow (OAuth token, then transaction init, then customer redirect, then customer pays with OTP), real-time status by API and webhooks, plus inquiry and reverse (refund) endpoints, with a UAT sandbox. — [ZainCash docs](https://docs.zaincash.iq/)
- **ZainCash merchant fees** (official page; date not confirmed): one tier charges 1% (minimum IQD 500) with a IQD 30M monthly limit; a larger tier charges 0.6% (minimum IQD 150) with a IQD 500M monthly limit. — [ZainCash business wallets](https://zaincash.iq/business-wallets)
- **ZainCash disbursement:** the merchant uploads beneficiary lists in a dashboard and approves them, and funds land in ZainCash wallets immediately. It is listed as free via the online dashboard. No disbursement API is documented publicly. — [ZainCash cash disbursement](https://www.zaincash.iq/cash-disbursement); [ZainCash merchant FAQ](https://www.zaincash.iq/help/faq-merchants-payments)
- A third-party guide says ZainCash always settles in IQD. — [Parakit](https://shahrammebashar.github.io/parakit/gateways/zaincash)
- ZainCash was the first e-wallet licensed by the CBI. — [NTU Journal 2025](https://journals.ntu.edu.iq/index.php/NTU-JMS/article/download/1528/591)
- **FIB:** a digital Islamic bank licensed by the CBI since 2020, with about 1.3 million registered customers (90% previously unbanked). Digital payment transactions grew more than 85% from 2024 to 2025, with QR payments a key driver. — [The National, Sep 2026](https://www.thenationalnews.com/news/mena/2026/09/20/how-iraqs-first-digital-bank-is-reshaping-cash-driven-economy/)
- FIB's merchant API supports creating payments, checking status and cancelling, with SDKs for Node, Python and PHP/Laravel. Credentials come from FIB support. QR payments from the FIB app carry no extra customer fee. — [FIB WordPress plugin](https://ido.wordpress.org/plugins/fib-payments-gateway/); [FIB QR](https://fib.iq/qr-payments/)
- **Qi Card:** founded in 2007 by Iraq's two biggest state banks with the Iraqi Electronic Payment System. It serves more than 10 million customers across cards, wallets, merchant services, and government salary and pension distribution. — [Zawya](https://www.zawya.com/en/press-release/events-and-conferences/how-qi-card-is-digitising-iraqs-financial-future-at-scale-igk66h3v)
- Qi and Ant International launched the SuperQi app with digital-banking functions. — [FF News](https://ffnews.com/newsarticle/fintech/iraqs-leading-fintech-qi-card-and-ant-international-launch-superqi-app-with-digital-banking-capabilities). In August 2025 Qi and Turkish Airlines launched a Mastercard debit card ("11 million Qi cardholders"). — [Khaleej Times](https://www.khaleejtimes.com/kt-network/iraqi-fintech-qi-card-turkish-airlines-launch-mastercard-debit-card?amp=1)
- The CBI governor cited 1.2 million "permanent" wallets and linkage of Iraq's e-payment system to global networks (article date about 2024). — [INA](https://ina.iq/en/economy/38541-cbi-governor-announces-integration-of-iraqs-e-payment-system-with-global-networks.html)
- A fintech CEO said the cashless push is gaining pace but much more is needed (October 2025). — [The National](https://www.thenationalnews.com/business/banking/2025/10/01/iraqs-cashless-push-gaining-pace-but-much-more-needs-to-be-done-fintech-boss-says)

### Inferences
- Recommended collection stack: ZainCash plus FIB plus Qi/SuperQi, with Visa/Mastercard through a local acquirer for Qi and other locally issued cards. Use DCB (Asiacell, Zain) for small top-ups.
- Creator payouts: ZainCash bulk disbursement (to the creator's phone wallet) and FIB transfers are the most practical routes. Both require the payer to hold a local merchant account, which means a local entity.

### Gaps
- No public data found on FastPay, AsiaHawala/AsiaPay, Switch, NassPay or Areeba merchant terms. No card-penetration statistics were found for 2025–2026.
- No disbursement API or per-transaction payout fee schedule was found for any provider. No merchant KYC document lists were found.

---

## 3. CBI regulation, e-money, AML, FX and tax

### Takeaway
Under the CBI's 2024 Electronic Payment Services regulation, wallets, e-money, transfers and aggregation are licensed activities. A merchant using licensed providers does not need a licence, but a coin balance that can be cashed out or transferred between users looks like stored value, so keep coins closed-loop. Dollar access is tight (traveller cash caps, advance customs duty, sanctions-driven bank restrictions), so plan for IQD-only operations and slow, costly repatriation. In the KRG there is no VAT. Federally, the 20% telecom-recharge levy has been on and off and was annulled by the Supreme Judicial Council (date unclear), which matters for DCB economics.

### Cited Findings
- The CBI's 2024 regulation authorises licensed electronic payment service providers (EPSPs) to issue cards, manage digital wallets and mobile payments, run e-fund transfers, and act as payment aggregators. — [Saif Law](https://saiflaw.com/news/electronic-payment-service-companies-the-fintech-legal-landscape-in-iraq); [Iraqi News analysis](https://www.iraqinews.com/iraq/iraq-new-fintech-regulation-2024-e-payment-law-analysis/)
- One secondary source calls it "Digital Payment Regulation No. 2 of 2024", with AML and cybersecurity requirements and about 16 licensed companies. Verify this against cbi.iq. — [dinarexchange](https://dinarexchange.com.au/news/iraq-digital-banking-boom-cbdc-dinar-fundamentals-2026)
- A CBI directive lets licensed providers open small-trader wallets with a maximum balance of IQD 3M and a monthly cap of IQD 10M. Registration is in person, with KYC. — [Etihad Law](https://etihad-law.com/electronic-payment/)
- **FX and dollar policy:**
  - In July 2026 the CBI cut the traveller cash dollar allowance from USD 3,000 to USD 2,000 per month. — [Shafaq](https://www.shafaq.com/en/Economy/Iraq-s-Central-Bank-cuts-traveler-dollar-allowance-to-2-000)
  - Since December 2025, Rafidain Bank has required advance electronic booking for traveller dollars. — [Shafaq](https://shafaq.com/en/society/Rafidain-Bank-tightens-rules-on-travelers-dollar-sales-in-Iraq)
  - Since 2025, foreign transfers have moved off the CBI dollar platform to correspondent banks; large importers wait weeks. — [Shafaq](https://shafaq.com/ar/Economy/Large-Iraqi-importer-wait-weeks-for-foreign-transfers)
  - A mandatory advance customs duty tied to ASYCUDA has applied since 1 January 2026. — [Channel8](https://channel8.com/english/news/51464)
  - Seven restricted banks passed phase 1 of reform in July 2026. — [Iraq Business News](https://www.iraq-businessnews.com/2026/06/23/restricted-banks-near-reinstatement-to-dollar-transfer-system/)
  - The US Treasury signalled a years-long plan to rebuild Iraq's banking sector (July 2026). — [The National](https://www.thenationalnews.com/business/banking/2026/07/22/us-treasury-signals-years-long-plan-to-rebuild-iraq-banking-sector/)
  - A CBI official said the bank is not responsible for the official-vs-market rate gap (February 2026). — [Rudaw](https://www.rudaw.net/english/business/25022026)
- **CBI block on TikTok payments (December 2024):** the CBI directed banks and financial institutions to suspend transactions with TikTok intermediaries in Iraq. Streamer earnings were being withdrawn via Payoneer, MoneyGram or bank transfers. In May 2026 the CMC asked TikTok to address alleged money laundering via accounts. — [Shafaq (search summary)](https://shafaq.com/en/Report/Iraq-blocks-TikTok-payments-igniting-controversy-over-digital-freedom-and-control)
- **Telecom recharge levy:** a 20% sales tax on mobile and internet recharge was set in 2015 and cancelled in 2022. It was reinstated in late 2025 (sources give 23 October or 24 December 2025). The Supreme Judicial Council later annulled the CMC decision imposing it as a tax without legislative authority (exact date unclear). — [Shafaq](https://shafaq.com/en/society/Iraq-revives-20-tax-on-mobile-and-internet-recharges); [MEA Tech Watch, Dec 2025](https://meatechwatch.com/2025/12/29/iraq-reinstates-20-tax-on-mobile-and-internet-recharge-cards-2/); [Shafaq SJC ruling](https://shafaq.com/en/society/Iraq-s-SJC-cancels-telecom-fee-ruling-it-an-unlawful-tax); [Zain Iraq on the 2022 cancellation](https://www.iq.zain.com/en/zain-iraq-welcomes-cabinet-resolution-cancel-recharge-cards-sales-tax)
- New taxes and tariffs caused unrest among merchants (January 2026). — [The National](https://www.thenationalnews.com/news/mena/2026/01/08/iraqs-new-taxes-and-customs-tariffs-cause-unrest-among-merchants)
- PwC's tax summary (reviewed June 2025) lists the federal "other taxes", including the 20% on recharge cards and internet. — [PwC](https://taxsummaries.pwc.com/iraq/corporate/other-taxes)
- KRG: no sales tax, VAT or GST; 0% dividend withholding (Deloitte 2023). — [Deloitte Iraq highlights 2023](https://www.deloitte.com/content/dam/assets-shared/docs/services/consulting/2024/dttl-tax-iraqhighlights-2023.pdf); [MEED](https://www.meed.com/taxation-and-compliance-in-the-kurdistan-region/)

### Inferences
- **Closed-loop coins:** purchased coins that are non-refundable, non-transferable and redeemable only for in-app items are most defensible as prepaid service credit. Allowing user-to-user transfer or cash-out of purchased coins likely makes the operator an e-money or wallet issuer requiring CBI EPSP licensing. This is my inference; the CBI text was not read.
- **Creator cash-out:** pay out from an "earnings" ledger that is separate from purchased coins (a service fee or revenue share to the creator), through licensed rails (ZainCash disbursement or FIB), with KYC. The December 2024 TikTok precedent shows the CBI will cut off live-gifting cash-out channels it sees as AML risk. This is the single biggest regulatory risk for a creator or streamer economy.
- **Tax:** Iraqi personal income tax on creator earnings (federal progressive rates up to 15%, from general knowledge, not verified here) and any withholding by the platform need a local adviser.

### Gaps
- I did not read the CBI regulation text (No. 2 of 2024?), the licensed-provider list, or any explicit rule on closed-loop virtual currency.
- No source found on withholding obligations for payments to individuals or creators, or on digital-services tax for foreign platforms.
- The date of the SJC annulment and whether the 20% levy is currently collected were not confirmed.

---

## 4. Gambling and content-regulation risk

### Takeaway
Gambling is criminal under Penal Code 111/1969 Art. 389, and judges reportedly treat online betting as covered. Iraq banned the Ludo game over its betting feature, so paid loot boxes or chance-based rewards bought with purchased coins carry real risk. Content risk is high: PUBG/Fortnite (2019 parliamentary vote, enforcement unclear), TikTok (2024 payment block, 2026 ban talk), Telegram (CMC ban, November 2026), and police registration of live streamers in Erbil. Paid mixed-gender "companion" features would be a red flag for morality enforcement.

### Cited Findings
- Art. 389 of Penal Code 111/1969 bans gambling (physical venues). It does not address online gambling explicitly, but sources say courts treat websites as "virtual venues". Penalties include imprisonment, fines and confiscation. In February 2026 judges called for amendments covering e-betting. — [964media](https://en.964media.com/45500/); [gamblingmaps](https://gamblingmaps.org/map/regulations/iraq); [UNEP LEAP Penal Code](https://leap.unep.org/en/countries/iq/national-legislation/penal-code-no-111-1969)
- The federal government banned the online Ludo game citing negative social effects, "particularly with its betting system". — [964media](https://en.964media.com/?p=32310) (date not confirmed)
- The National Security Service arrested 21 people for running illegal gambling operations in Baghdad. — [964media](https://en.964media.com/47479/)
- **PUBG/Fortnite:** in April 2019 parliament voted to ask the government to block PUBG, Fortnite and similar games. The communications ministry said it received no official order, and the game kept working. A 2024 article reports renewed moves to ban PUBG "for inciting violence". — [Rudaw 2019](https://www.rudaw.net/english/categories/middleeast/1035454); [Middle East Eye](https://www.middleeasteye.net/news/iraqs-parliament-votes-ban-popular-pubg-and-fortnite-video-games); [Pulse 2024](https://www.pulse.co.ke/story/iraq-moves-to-ban-online-game-pubg-for-inciting-violence-2024081722003449106)
- **TikTok:** in March 2024 the communications minister asked the cabinet to ban it. In 2026 Iraq considered blocking TikTok over social impact. TikTok banned more than 346,000 Iraqi hosts and closed about 650,000 lives in one quarter. — [Internet Society Pulse](https://pulse.internetsociety.org/en/news/iraq-authorities-threaten-to-ban-tiktok/); [Shafaq 2026](https://www.shafaq.com/en/Iraq/Iraq-considers-blocking-TikTok-over-social-impact-concerns); [Shafaq](https://shafaq.com/en/society/Iraq-records-highest-TikTok-violations-in-MENA)
- The CMC banned Telegram in November 2026 (national security, "inappropriate content"). — [Shafaq](https://shafaq.com/en/society/Iraq-bans-Telegram-over-security-concerns)
- **KRG live-stream policing:** Erbil gave live streamers 15 days to register with the police and sign content pledges. Sulaimani arrested 11 users in February 2025 over live-stream content. — [Rudaw](https://rudaw.net/english/categories/kurdistan/1080008)

### Inferences
- Design rules: no paid random loot; any chance mechanic should use earned (free) coins only, with prizes that have no cash value. Rewards should be fixed-price voucher redemptions, not draws. Avoid paid "pay-to-chat with a woman" companionship features, given morality policing of live streamers and the TikTok/Bigo precedents.
- Expect the CMC digital-platform framework (March 2025) to require registration or local representation for platforms serving Iraqis; the text was not verified.

### Gaps
- No Iraq-specific Bigo or Tango ban found. PUBG's 2026 legal status is unconfirmed; it appears widely available in practice.
- No explicit rule on loot boxes found.

---

## 5. Company setup and voucher/gift-card supply

### Takeaway
A foreign company can register a KRG branch with modest fees (about IQD 300k in government fees), provided the parent has completed its first financial year and its documents are legalised. Federal Iraq LLC vs branch details were not verified here. Gift-card supply exists through regional marketplaces (LikeCard, ARPAY) and a large informal UC/PSN resale market; wholesale margins were not found.

### Cited Findings
- KRG branch requirements: an official mailing address in the KRG; foreign documents certified by the KRG Department of Foreign Relations and Ministry of Justice; the parent registered abroad with its first financial year completed; parent incorporation certificate, board resolution, and a headquarters no-objection or liability letter. Fees: IQD 200,000 registration, 50,000 document audit, 25,000 advertising, 25,000 office inspection. — [KRG UK representation](https://www.uk.gov.krd/Economy-Detail?Jimara=28); [KRG eRegulations](https://krg.eregulations.org/procedure/76?l=en)
- KRG investment-law approvals can carry 10-year tax holidays (secondary source). — [Global Law Experts](https://globallawexperts.com/register-company-kurdistan-iraq) — see also [LLC vs branch](https://globallawexperts.com/llc-vs-branch-iraq/) and [Company formation 2026](https://globallawexperts.com/news/company-formation-in-iraq-2026-for-foreign-investors)
- LikeCard (LIKE CARD ELECTRONIC CARDS TRADING L.L.C.) is a MENA gift-card marketplace with more than 3,000 e-cards. — [App Store](https://apps.apple.com/kw/app/likecard/id1185859408). ARPAY Iraq sells digital gift cards in IQD (for example a Huawei gift card at IQD 73,000). — [ARPAY](https://ar-pay.com/en/product/huawei-gift-card-iraq-73000-iqd). OpenSooq has informal sellers of PUBG UC, PSN, Xbox and Roblox codes. — [OpenSooq](https://iq.opensooq.com/en/gaming-consoles/gift-cards/o19225-other)

### Inferences
- For voucher rewards, source from a B2B distributor API (LikeCard business, OneCard, or a global provider such as Reloadly or Tillo), not the informal market. Regional distributor margins are typically low single digits (unverified).
- A KRG branch is the cheapest entity, but CBI-licensed wallets (ZainCash, FIB) may require a federally registered entity. Confirm with each provider.

### Gaps
- Federal (Baghdad) registration timelines, minimum capital, and local-partner rules were not found.
- No wholesale margins for PSN, Steam or Google Play cards in Iraq were found. Midasbuy and OneCard availability in Iraq were not checked.
