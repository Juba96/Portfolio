# Gaming Platform APIs and Policies for Account Linking (Find Gamers, Iraq/MENA PWA)

Research date: 2026-12-01. Method note: WebFetch could not reach developer.riotgames.com, steamcommunity.com or docs.discord.com from this session (DNS blocked by the session network policy), so findings come from search-result extracts of those official pages plus secondary sources. Items labelled "background knowledge" in Inferences were not re-verified in this session and should be checked before building.

## 1. Steam (Valve): sign-in, owned games, playtime, achievements

### Takeaway
Steam is the easiest major platform: there is a free, official Web API with a self-serve key, and a sign-in flow. The catch is that data only comes back for public profiles. There is a default cap of 100,000 calls per day, and the API Terms of Use date from 2010.

### Cited Findings
- The Steam Web API Terms of Use cap usage at 100,000 calls per day: "You are limited to one hundred thousand (100,000) calls to the Steam Web API per day." — [Steam Web API Terms of Use](https://steamcommunity.com/dev/apiterms)
- A 2019 Steam forum thread says Valve may approve higher daily limits for developers who follow the API Terms. — [Steam forum thread](https://steamcommunity.com/discussions/forum/1/1651043320652485159)
- GetOwnedGames returns owned games plus playtime "if the profile is publicly visible"; "Nothing will be returned if the profile is private." — [Valve Developer Wiki: Steam Web API](https://developer.valvesoftware.com/wiki/Steam_Web_API)
- Steamworks documentation says using the APIs requires agreeing to the Steam API Terms of Use. — [Steamworks Web API Overview](https://partner.steamgames.com/doc/webapi_overview)
- A third-party guide suggests OpenID login lets users grant apps access to their own private data. This is not confirmed by Valve, and it conflicts with the wiki's private-profile behaviour. — [steam-navigator guide](https://steam-navigator.vercel.app/blog/steam-web-api-guide); contradicted by [Valve Developer Wiki](https://developer.valvesoftware.com/wiki/Steam_Web_API)

### Inferences
- Background knowledge: Steam sign-in for websites is OpenID 2.0 at steamcommunity.com/openid. It returns only a verified SteamID64, with no email or OAuth scopes. All profile, game and achievement data then comes from Web API calls using your server-side key (GetPlayerSummaries, GetOwnedGames, GetRecentlyPlayedGames, GetPlayerAchievements, GetFriendList, GetSteamLevel). Friends lists and achievements also depend on the user's privacy settings ("Game details" must be Public).
- UX implication: after linking, show a "make your game details public" prompt. A failed GetOwnedGames call should be treated as a private profile, not an error.
- 100,000 calls a day is enough for an early-stage app if owned games and achievements are cached and refreshed on login or daily, not on every page view.
- Background knowledge: the API Terms forbid misrepresenting the app as Valve's or as endorsed by Valve, and let Valve revoke keys. The Terms do not forbid commercial use outright.

### Gaps
- No current (2025-2026) Valve page confirming the 100,000/day figure was retrieved. The Terms text itself could not be fetched.
- Steam has no official API for CS2 match stats or Dota match history beyond legacy endpoints. This was not verified this session.

## 2. Xbox / Microsoft

### Takeaway
There is no open, self-serve Xbox achievements API for third-party websites. The `XboxLive.signin` scope is gated behind enrolment in a Microsoft/Xbox program, and the official Xbox services documentation is aimed at game titles. Most third-party sites use OpenXBL, an unofficial paid aggregator, or reverse-engineered libraries.

### Cited Findings
- Developers report that `XboxLive.signin` does not appear in Azure's "Request API permissions" menu. One answer says that "once you have enrolled into the program, you will be able to use the XboxLive.signin service." Another developer got a 403 "Invalid app registration" error and asked how individuals can get the permission, with no answer. — [Microsoft Q&A: XboxLive.signin permission](https://learn.microsoft.com/en-us/answers/questions/5768276/how-to-get-xboxlive-signin-permission-for-azure-ap); [Microsoft Q&A: Azure AD Xbox Live API access](https://learn.microsoft.com/en-us/answers/questions/1416915/how-to-get-azure-ad-xbox-live-api-access)
- The signin scope is used to get a token that is then exchanged for an XSTS (Xbox Services security) token before calling Xbox services. — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/1327441/is-there-a-scope-that-can-be-used-in-oauth-2-for-g)
- One developer reported getting the scope through the `consumers` endpoint without pre-registering it; others said this did not work for them. This is unverified. — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/1251517/where-is-the-xboxlive-scope-in-azure-ad-app)
- Microsoft documents Xbox Live REST URIs for achievements (achievements v2), but the documentation targets title developers. — [Achievements URIs](https://docs.microsoft.com/cs-CZ/gaming/xbox-live/api-ref/xbox-live-rest/uri/achievements/atoc-reference-achievementsv2); [Xbox Live docs](https://learn.microsoft.com/en-us/gaming/xbox-live)
- Xbox Creators Program titles cannot use achievements, which shows achievements are a tightly controlled feature. — [devdocs.xbox.com achievements](https://devdocs.xbox.com/build/steam-porting-guide/features/stats-and-achievements)
- Microsoft has an "XBOX services sign-in for title websites" document, which suggests website sign-in is meant for publishers with a title. — [devdocs.xbox.com Requesting User Store ID](https://devdocs.xbox.com/publishing/xstore-commerce/xstore-requesting-userstoreid-oauth)
- OpenXBL (xbl.io) is a third-party Xbox Live API. A forum-hosted FAQ says the default access level is 500 requests per hour, and subscriptions unlock 5,000 for $35 every 3 months. Users can "Sign in with Xbox" through it. These figures are not from OpenXBL's own site and may be outdated. — [XenForo OpenXBL resource FAQ](https://www.xenforo.com/community/resources/openxbl.5436/field?field=faq)

### Inferences
- Realistic options: (a) OpenXBL for sign-in plus profile, achievements, friends and presence. Risk is medium: it is a third party sitting between you and Microsoft, with a dependency and ToS grey area. (b) A self-built flow on reverse-engineered libraries (background knowledge: xbox-webapi-python, xal). Risk is higher because it relies on client IDs from Microsoft apps. (c) Plain Microsoft account (MSA) OpenID Connect login for identity only, which does not return a gamertag reliably.
- Background knowledge: ID@Xbox or a managed-partner relationship is the official route to Xbox services. A social or matchmaking site without a game is unlikely to qualify.

### Gaps
- Microsoft's current written policy on non-title websites reading achievements was not found.
- OpenXBL's current official pricing and terms were not retrieved.

## 3. PlayStation Network (Sony)

### Takeaway
There is no official public PSN API for third parties. Trophy and profile data is reachable only through reverse-engineered endpoints authenticated with a user's NPSSO cookie, via libraries such as psn-api (JS) and PSNAWP (Python). This is the highest-risk integration among the major platforms.

### Cited Findings
- psn-api is a community library for trophy, user and game data. It requires extracting an NPSSO token from a logged-in browser and exchanging it for access and refresh tokens. — [psn-api on GitHub](https://github.com/FunkeyFlo/psn-api); [psn-api README (unpkg)](https://unpkg.com/psn-api@2.18.0/README.md)
- PSNAWP describes itself as "an unofficial and reverse-engineered API wrapper for the PlayStation Network." It advises using a dedicated account "so that in the worst-case scenario you do not lose access to your primary account." It also says generating a new NPSSO expires the previous one, and the refresh token lasts about 2 months. — [PSNAWP on PyPI](https://pypi.org/pypi/PSNAWP); [PSNAWP GitHub](https://github.com/Dev-R/psnawp)
- psn-api's code is MIT-licensed, but that licence does not cover Sony's terms. — [Snyk advisor: psn-api](https://snyk.io/advisor/npm-package/psn-api)

### Inferences
- Safe pattern: the app holds one service account's NPSSO and looks up public trophy data by PSN Online ID. Never ask users for their NPSSO, which is effectively a full login credential. Ownership can be verified by having the user put a one-time code in their PSN "About me", then reading it back.
- Risk: high. Sony can break the endpoints or ban the service account at any time, and storing user NPSSO tokens would be a serious security and ToS liability.
- Background knowledge: PSNProfiles and Exophase scrape or sync trophies the same unofficial way and offer no public API.

### Gaps
- Sony's ToS wording on automated access, and any current Sony partner program for non-game web apps, were not found.

## 4. Nintendo

### Takeaway
Nintendo has no public API for profiles, play activity or achievements, and Nintendo Switch has no achievement system.

### Cited Findings
- No sources were retrieved this session.

### Inferences
- Background knowledge: the only data paths are reverse-engineered Nintendo Switch Online app endpoints, which are high-risk and fragile. Recommended approach: let users type in their Friend Code (SW-xxxx-xxxx-xxxx) as a self-declared, unverified field.

### Gaps
- No official Nintendo statement was found in this session.

## 5. Epic Games (Epic Account Services / EOS)

### Takeaway
Epic Account Services (EAS) gives official OAuth sign-in with `basic_profile`, `friends_list` and `presence` scopes. Epic reviews the application first, and the friends list only includes friends who also authorized your app. Fortnite stats and game libraries are not available through it.

### Cited Findings
- Integrations enable Basic Profile, Online Presence and Friends List under the EAS application's Permissions. The default scopes are `basic_profile`, `presence` and `friends_list`. — [AccelByte Epic identity guide](https://docs.accelbyte.io/gaming-services/modules/foundations/identity-access/authentication/epic-identity/); [Composio Epic connector](https://docs.composio.dev/tools/epic_games)
- Epic requires application review before releasing `basic_profile` and adjacent scopes. — [Ory: Sign in with Epic Games](https://www.ory.com/docs/integrates-with/social-sign-in/epic-games)
- A game can see a player's friends only if those friends have also authorized it. Friends APIs do not return the full launcher friend list by default. — [Epic help: what account info is shared](https://www.epicgames.com/help/en-US/c-Category_Fortnite/c-Fortnite_Accounts/how-do-i-change-my-voice-chat-settings-in-fortnite-a000084862); [Epic Online Services blog](https://onlineservices.epicgames.com/news/querying-for-epic-friends-and-their-status)
- One forum report says `scope_not_found` errors were fixed by completing the EAS setup, the age-rating questionnaire and the client policy's allowed scopes. — [Unreal Engine forums](https://forums.unrealengine.com/t/eos-auth-login-fails-with-scope-not-found-on-basic-profile-despite-application-permissions-being-enabled/2754164)
- Only Basic Profile is needed for SSO-only use. — [mod.io Epic auth docs](https://docs.mod.io/platforms/epic/authentication)

### Inferences
- Use EAS for "verified Epic display name" only. Fortnite and Rocket League stats would need a third party such as Tracker Network, and no official Fortnite stats API was found.
- Risk: low on the official path.

### Gaps
- Epic's brand-review and approval timeline for a non-game website was not confirmed.

## 6. Riot Games (RSO, LoL/Valorant/TFT APIs, policies)

### Takeaway
Riot has the most complete official API (LoL, TFT, Valorant match data, plus Riot Sign-On), but it is policy-heavy. Production keys and RSO are only for approved, working products. Products must keep a free tier. Policies explicitly ban boosting disguised as coaching and charging for matchmaking (2XKO policy). Riot's ToS bans boosting and account trading. A paid "play with me" companion marketplace needs explicit Riot confirmation.

### Cited Findings
- RSO "allows players to safely link their Riot Account to other applications" and "is only available to developers with Production Level API Keys." — [Riot developer FAQ](https://developer.riotgames.com/docs/faqs); [Developer API Policy (support)](https://support-developer.riotgames.com/hc/en-us/articles/22698769097107)
- Apps for public use may not run on a personal key. Production keys are "reserved for fully functioning applications that can clearly demonstrate their user flows." — [Riot application process](https://developer.riotgames.com/application-process.html); [Riot General Policies, last updated March 11, 2025](https://developer.riotgames.com/policies/general)
- The policies require a free tier ("You must have a free tier of access for players, which may include advertising"). Developers should contact Riot if unsure whether monetization is acceptable (VALORANT). — [Developer API Policy: VALORANT](https://support-developer.riotgames.com/hc/en-us/articles/22698769097107-VALORANT)
- The 2XKO policy says products cannot add "a boosting service disguised as coaching/training" or "charge for a matchmaking service like FaceIT." — [Riot 2XKO developer docs](https://developer.riotgames.com/docs/2xko)
- Tournaments with entry fees must allot at least 70% of fees to the prize pool. — [Riot General Policies](https://developer.riotgames.com/policies/general)
- Rate limits are documented on the developer portal. — [Riot rate limiting](https://developer.riotgames.com/rate-limiting.html)
- Riot's Terms of Service define and prohibit boosting (playing on another person's account to raise its rank). Buying, selling or transferring accounts violates the ToS. — [ConductAtlas summary of Riot ToS](https://conductatlas.com/platform/riot-games/riot-games-terms-of-service/boosting-and-stream-sniping-prohibited/); [Riot Community Pact](https://riotgames.com/en/community-pact); [Wild Rift: Account Sharing](https://support-wildrift.riotgames.com/hc/en-us/articles/360053284953-Account-Sharing)
- Riot penalizes creators whose sponsorships promote boosting or account selling. — [Dexerto](https://dexerto.com/gaming/new-riot-games-policy-can-get-lol-valorant-streamers-banned-for-their-sponsors-2992736); [GamesRadar](https://gamesradar.com/games/league-of-legends/riot-games-cracks-down-on-valorant-and-league-of-legends-streamers-who-promote-boosting-smurfing-and-buying-accounts)

### Inferences
- A marketplace where a user pays a companion to play alongside them (duo queue on the buyer's own account) is not boosting by Riot's definition, which is playing on someone else's account. It is close to "paid duo / carry" services, though, and the 2XKO wording shows Riot polices disguised boosting. Riot data or RSO must not power ranked-carry listings. Ask Riot through the Developer Portal before launching paid listings for Riot titles.
- Background knowledge: Valorant match-history data requires RSO opt-in for each player, and the Valorant API is production-only. MENA players are on the EUW/EUNE/ME1 shards; Riot launched an ME server for LoL.
- Risk: low on the official path; policy rejection risk is medium for a paid marketplace.

### Gaps
- The full current text of the general and VALORANT monetization policies could not be fetched (host blocked). No 2026 policy update was found.

## 7. Battle.net / Blizzard

### Takeaway
Battle.net OAuth (authorization code flow, `openid`, `wow.profile` and others) is official and self-serve, and WoW character data is available. Overwatch has no official API for rank or stats, even through OAuth.

### Cited Findings
- User-level WoW endpoints such as /profile/user/wow need an authorization-code token with the `wow.profile` scope. Without it, calls return 403 insufficient_scope. — [Blizzard forums: Wow Account profile returns 403](https://us.forums.blizzard.com/en/blizzard/t/wow-account-profile-returns-403/12076); [Getting started with the WoW API](https://us.forums.blizzard.com/en/blizzard/t/getting-started-with-the-wow-api/12097)
- Battle.net scopes include `openid` and `wow.profile` (WoW characters). — [apis.io Battle.net scopes](https://apis.io/scopes/battle-net/battle-net-scopes/)
- A developer noted that OAuth "does not provide an official way to retrieve or verify an authenticated user's Overwatch competitive rank." — [Blizzard forums](https://us.forums.blizzard.com/en/blizzard/t/request-for-an-oauth-linked-overwatch-competitive-rank-verif/59003); [Looking for Overwatch API?](https://us.forums.blizzard.com/en/blizzard/t/looking-for-overwatch-api/5215)
- Recent change: Discord's changelog says newly created Battle.net connections are no longer returned by Discord's Get Current User Connections endpoint. — [Discord developer changelog](https://docs.discord.com/developers/changelog)

### Inferences
- Use Battle.net OAuth for a verified BattleTag (via the `openid` userinfo). Overwatch rank would be self-reported or taken from an unofficial scraper of public career profiles (medium risk, fragile).

### Gaps
- Blizzard's API ToS details on monetization and data retention were not retrieved.

## 8. PUBG / Krafton, PUBG Mobile, Free Fire, CoD Mobile, Mobile Legends (MENA-critical)

### Takeaway
The official PUBG Developer API covers PC and console only. The FAQ is explicit that PUBG Mobile data is not available. None of the big MENA mobile titles (PUBG Mobile, Free Fire, CoD Mobile, MLBB) has an official public API. Apps verify these IDs by self-declaration, screenshots, or unofficial "check IGN" services that piggyback on top-up storefront lookups (risky).

### Cited Findings
- The PUBG API supports "PC, PS4, Stadia, and Xbox. Data from PUBG Mobile is not available." The default rate limit is 10 requests per minute, for development only. Platform-ID mapping (e.g. SteamID to IGN) is not supported "due to privacy concerns." Data cannot be used or stored to create a competing API. — [PUBG Developer FAQ](https://developer.pubg.com/faq); [documentation.pubg.com](https://documentation.pubg.com/en/getting-started.html)
- PUBG Mobile's Rules of Conduct list account boosting as prohibited, including "making unfair gains for cash or real-world goods through an arrangement with another user." — [PUBG Mobile Esports Rules of Conduct](https://esports.pubgmobile.kr/en/policy/rulesofconduct/latest)
- PUBG Mobile has supplementary terms on the Midas top-up site. Their real-money-trading clause could not be confirmed. — [Midasbuy PUBG Mobile supplementary terms](https://cdn.midasbuy.com/h5/overseah5/html/supplementary-terms.html)
- Overwolf has PUBG Mobile-related developer threads, but no verified ID API. — [Overwolf forum](https://discuss.overwolf.com/t/how-to-get-pubg-mobile-api-status/966)
- Unofficial lookup services and open-source projects return nicknames for MLBB (needs user ID plus zone ID), Free Fire (region-specific, can return region) and CoD Mobile IDs. — [check-ign (GitHub)](https://github.com/aditamagf/check-ign); [game-account-lookup (Packagist)](https://packagist.org/packages/refatbd/game-account-lookup); [Neferbyte API docs](https://neferbyte.com/docs/); [proceck-api](https://github.com/ariear/proceck-api)
- A guide warns that much Free Fire tooling is "a tool Garena never built." It recommends confirming the nickname shown on official top-up screens. — [Joytify Free Fire ID check](https://www.joytify.com/blog/en-my/fps-check-id-free-fire/); [VCGamers CODM ID format](https://www.vcgamers.com/news/en/codm-player-id-how-to-find-verification-format/)

### Inferences
- Background knowledge: the "check IGN" services work by calling the player-validation step of top-up merchants (Codashop, Midasbuy and similar) before payment. This is unofficial, rate-limited and may break or breach merchant terms. Risk is medium-high, and it proves only that the ID exists, not that the user owns it.
- Recommended MVP: self-declared ID plus nickname lookup for typo-checking, plus optional proof of ownership (a screenshot of the in-game profile with a one-time code in the bio or squad name, reviewed manually or with OCR). For paid companions, require stronger verification.
- PUBG Mobile in MENA is published by Tencent/Level Infinite (Krafton owns the IP). Background knowledge: its user agreement bans account sharing, selling and boosting, which matters for companion listings.

### Gaps
- No official statement from Tencent, Garena or Moonton on third-party ID verification was found. The full PUBG Mobile ToS text on paid co-play was not retrieved.

## 9. Activision / Call of Duty

### Takeaway
There is no public CoD stats API. Activision locked its API in 2019, has sent cease-and-desist demands to stats sites (SBMM Warzone), and privatized player data by default. Only official partners such as tracker.gg kept access, and only for public profiles.

### Cited Findings
- From March 1, 2019, the CoD API required authentication and strict rate limits, restricting third parties "until we're able to roll out an improved API." — [Charlie Intel](https://charlieintel.com/call-of-duty-api-changes-kill-third-party-statistic-tracking-websites-and-services/52576); [ComicBook](https://comicbook.com/gaming/news/call-of-duty-black-ops-4-api-stat-tracking-activision-responds)
- Activision's lawyers ordered SBMM Warzone to shut down, citing ToS and privacy. — [PC Gamer](https://www.pcgamer.com/uk/activision-shuts-down-warzones-largest-stat-tracking-site); [NME](https://www.nme.com/news/activision-demand-shut-down-of-call-of-duty-warzone-stat-site-2909351)
- Official partners such as tracker.gg were reportedly unaffected. All player accounts were privatized, so only manually public profiles can be tracked. — [IBTimes](https://www.ibtimes.com/activision-starts-crackdown-third-party-statistics-websites-asks-sbmm-warzone-shut-3170994); [Dexerto](https://dexerto.com/call-of-duty/warzone-sbmm-services-down-as-devs-randomly-privatize-all-player-accounts-1605166)

### Inferences
- Treat Activision IDs as self-declared. Do not scrape; legal risk is high, given Activision has enforced before.

### Gaps
- The current (2026) state of Activision's partner API was not found.

## 10. Discord (OAuth2, `connections` scope, Social SDK)

### Takeaway
Discord OAuth2 with the `identify` and `connections` scopes can return a user's linked Steam, Xbox, PSN, Riot, Epic, Twitch and other accounts in one step, which is a strong shortcut for MENA gamers, who use Discord heavily. However, Discord's docs now describe `connections` as part of the Social SDK with a "submit for access" note, and newly created Battle.net connections are no longer returned. Expect approval gating, and verify before relying on it.

### Cited Findings
- `connections` lets `/users/@me/connections` return linked third-party accounts ("View the user's linked accounts (Twitch, Steam, etc.)"). The docs mark the scope as part of the Social SDK with "submit for access here." — [Discord OAuth2 docs](https://docs.discord.com/developers/topics/oauth2.md); [Social SDK OAuth2 scopes](https://docs.discord.com/developers/discord-social-sdk/core-concepts/oauth2-scopes)
- Launch platforms for linked-account verification included Xbox, PlayStation, Steam, Epic Games, Battle.net, League of Legends, Riot Games, YouTube and Twitch (2022). — [Engadget](https://www.engadget.com/discord-connections-server-roles-170028296.html)
- Newly created Battle.net connections are no longer returned by Get Current User Connections. A February 2026 changelog entry says "Publisher Level Account Linking" requires Discord approval. — [Discord developer changelog](https://docs.discord.com/developers/changelog)
- Some connections (e.g. Steam) carry "Connection details," and users may need to reconnect for Discord to fetch them. — [Discord support](https://support.discord.com/hc/articles/8063233404823)
- The Discord Social SDK terms took effect March 17, 2025. Communication features such as `sdk.social_layer` have limited access and need an approval submission. — [Discord Social SDK Terms](https://support-dev.discord.com/hc/en-us/articles/30225844245271-Discord-Social-SDK-Terms); [Discord press release](https://discord.com/press-releases/social-sdk-ingame-communications)
- Linked Roles / account-linking flows exist for verifying connected accounts. — [Discord account linking docs](https://docs.discord.com/developers/platform/account-linking)

### Inferences
- Background knowledge: each connection object includes `type` (e.g. steam, xbox, playstation, riotgames, epicgames, battlenet, twitch, youtube), `id`, `name` and `verified`, plus `visibility`. Discord verified the link when the user connected it, so it is a reasonable "linked via Discord" proof. It gives identity only, not stats or achievements.
- Strategy: make "Sign in with Discord" the primary login, request `connections`, and pre-fill platform IDs. Then call the platform APIs (Steam, Riot via its public endpoints) by ID. If the `connections` scope is denied without approval, fall back to direct platform linking.
- Risk: low (official), but subject to approval.

### Gaps
- It is unclear whether a brand-new non-SDK app can still request `connections` without approval. The page text could not be fetched to confirm the exact gating wording or date.

## 11. Twitch, Kick, YouTube (streamer verification)

### Takeaway
All three have official OAuth APIs that can verify channel ownership and live status. Kick's public API launched in 2025 and is still maturing.

### Cited Findings
- Kick launched its public API in early 2025, with a developer bounty, covering subscriptions, follows, chat and channel data. — [App Developer Magazine](https://appdevelopermagazine.com/kick-streaming-launches-public-api-and-developer-bounty-program/amp/)
- Community docs describe the base URL api.kick.com/public/v1, OAuth 2.1 with PKCE, 2-hour access tokens, and scopes such as `user:read`, `channel:read` and `chat:write`. Webhooks are signed with Ed25519. — [KickDevDocs README](https://raw.githubusercontent.com/KickEngineering/KickDevDocs/main/README.md); [kick-api crate](https://docs.rs/crate/kick-api/0.1.9/source/README.md); [Appwrite Kick OAuth](https://appwrite.io/integrations/oauth-kick)

### Inferences
- Background knowledge (not re-verified): Twitch uses OAuth 2.0 with OIDC. Helix `Get Users` and `Get Streams` return channel and live status, and EventSub webhooks give stream.online/offline events. Twitch also publishes developer agreement rules on data caching. YouTube Data API v3 with the `youtube.readonly` scope gives channel ownership. Live status via search or liveBroadcasts is quota-costly: the default is 10,000 units/day and search costs 100 units.
- Kick is very popular with Arabic streamers, so supporting it early is worthwhile even though the API is young.

### Gaps
- Twitch rate limits and current YouTube quota figures were not verified this session.

## 12. Aggregators: Tracker Network, OpenXBL, PSNProfiles, Exophase, Overwolf, Mobalytics

### Takeaway
Tracker Network's public API is free for hobby and non-commercial use and covers only a few titles. Commercial use needs written consent. The others either have no public API (PSNProfiles, Exophase, Mobalytics) or are app platforms rather than data APIs (Overwolf).

### Cited Findings
- The TRN API is "100% free for hobby and non-commercial projects," with credit required. The official repo lists Apex Legends, The Division 2 and CS:GO. Auth uses the `TRN-Api-Key` header. — [TRN.Developers GitHub](https://www.github.com/TrackerNetwork/TRN.Developers); [tracker.gg auth docs](https://tracker.gg/developers/docs/authentication)
- TRN's terms restrict sublicensing and require contacting support@tracker.network for express consent for restricted uses. — [TRN terms document](https://docs.google.com/document/d/1p3C7hV1WOo4figK2CNzSG_muAuszUIJ-hzzrv2toqrE/export?format=pdf)
- Users have reported errors creating apps on the portal. — [TRN.Developers issue #63](https://www.github.com/TrackerNetwork/TRN.Developers/issues/63)
- OpenXBL: see section 2. — [XenForo OpenXBL FAQ](https://www.xenforo.com/community/resources/openxbl.5436/field?field=faq)

### Inferences
- A paid marketplace counts as commercial use, so a TRN agreement would be needed. TRN's coverage (no Valorant or Fortnite in the public list) is limited anyway.
- Background knowledge: Overwolf provides in-game event APIs for desktop apps, not a web stats API. Mobalytics, PSNProfiles and Exophase offer no public developer APIs, and scraping them is a ToS breach (medium-high risk).

### Gaps
- No confirmation of Overwolf, Mobalytics or Exophase API status in 2026 was found.

## 13. Cross-platform ToS: paid companionship, boosting, real money

### Takeaway
Every publisher examined prohibits boosting (someone else playing on the buyer's account) and account selling or sharing. Riot's developer policies additionally police monetization and "disguised" boosting. Paid "play together on your own accounts" companion services are not clearly banned by the sources found, but they are a grey zone that publishers may view as boosting or real-money trading.

### Cited Findings
- Riot bans boosting, account trading, and promotion of them, and requires a free tier for API products. — see section 6 sources: [Riot Community Pact](https://riotgames.com/en/community-pact); [Riot 2XKO docs](https://developer.riotgames.com/docs/2xko)
- PUBG Mobile bans boosting "for cash or real-world goods through an arrangement with another user." — [PUBG Mobile Rules of Conduct](https://esports.pubgmobile.kr/en/policy/rulesofconduct/latest)
- Krafton terms reportedly prohibit selling or buying PUBG accounts (reported by a reseller, not primary). — [Eneba hub](https://www.eneba.com/hub/?p=73458)
- Activision enforces its ToS against third-party data use. — [PC Gamer](https://www.pcgamer.com/uk/activision-shuts-down-warzones-largest-stat-tracking-site)

### Inferences
- Product guardrails: (1) Companions must never log into the buyer's account. Enforce this in the ToS, and ban credential sharing in chat via keyword detection. (2) Do not market "rank up / carry / guaranteed tier." Frame it as social co-play, coaching or entertainment. (3) Keep a free tier (Riot requirement). (4) Do not use Riot API or RSO data to price or advertise rank-carry. (5) Keep paid tournaments within Riot's 70% prize-pool rule if Riot data is used.
- The PUBG Mobile wording ("arrangement with another user ... for cash") is broad enough that paid co-play aimed at rank gains could be read as boosting. Positioning matters.

### Gaps
- Primary ToS text from Sony, Microsoft, Tencent (PUBG Mobile), Garena and Moonton on paid co-play was not retrieved. Legal review is recommended.
