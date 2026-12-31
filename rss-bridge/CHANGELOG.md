# Changelog

## 2026-12-19

- Upgrading from upstream version 2026-09-30 -> 2026-12-19

> Upstream 2026-12-19: https://github.com/RSS-Bridge/rss-bridge/releases/tag/2026-12-19
>
> Minimum php version is now 8.2.
>
> Notable changes worth checking out:
>
> * fix: introduce system env var, remove debug mode by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4658
> * feat: move logging settings to config by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4806
> * fix(http): prevent SSRF by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/5130
> * Non-public ipv4 addresses are rejected by default.
> * fix(http): add config for whether to follow location by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/5136
> * The http client does NOT follow location (default behaviour)
> * http client: ipv6 addresses are temporarily broken
>
> Thanks to @TomasVotruba for modernizing the code base.
>
>
> ## What's Changed (full changelog)
> * refactor: rename functions by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4655
> * lint: add returnClientError and returnServerError to forbiddenFunctions by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4656
> * docs: emphasize strict types by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4657
> * fix: introduce system env var, remove debug mode by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4658
> * fix: dont log user errors by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4660
> * fix: throw client exception in some bridges by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4661
> * [HeiseBridge] Remove "Videos by heise" ads by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4668
> * [GolemBridge] Fix removal of affiliate images by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4669
> * [prtester] improve prtester.py and prhtmlgenerator.yml for running in forks by @User123698745 in https://github.com/RSS-Bridge/rss-bridge/pull/4313
> * [SubitoBridge] Add bridge (#1800) by @bagnacauda in https://github.com/RSS-Bridge/rss-bridge/pull/4628
> * [ModrinthBridge] Add bridge by @xnand-dot-xyz in https://github.com/RSS-Bridge/rss-bridge/pull/4651
> * [CybernewsBridge] add bridge by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4665
> * pcgamer: meta tag change by @mdemoss in https://github.com/RSS-Bridge/rss-bridge/pull/4670
> * [ZDFMediathekBridge] add bridge by @nabakolu in https://github.com/RSS-Bridge/rss-bridge/pull/4672
> * [GolemBridge] Add multi-page headings by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4673
> * [EdfPricesBrige] Update for dom change by @floviolleau in https://github.com/RSS-Bridge/rss-bridge/pull/4675
> * [SamMobileBridge] New brige to fetches the latest security patches for Samsung devices by @floviolleau in https://github.com/RSS-Bridge/rss-bridge/pull/4676
> * [GolemBridge] changes due to redesign by @Tone866 in https://github.com/RSS-Bridge/rss-bridge/pull/4684
> * [CentreFranceBridge] Fix title parsing by @quent1-fr in https://github.com/RSS-Bridge/rss-bridge/pull/4680
> * [nginx.conf]: Set 'server_tokens off'; won't leak nginx version by @StrangeRanger in https://github.com/RSS-Bridge/rss-bridge/pull/4681
> * fix GolemBridge pagination by @miicha in https://github.com/RSS-Bridge/rss-bridge/pull/4690
> * [GolemBridge] Fix image extraction by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4692
> * [GolemBridge] Cleanup & Improvements by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4694
> * [AllgroBridge] Do not return related results by @wrobelda in https://github.com/RSS-Bridge/rss-bridge/pull/4693
> * [GolemBridge] fix youtube videos + remove empty div by @Tone866 in https://github.com/RSS-Bridge/rss-bridge/pull/4696
> * [IdealoBridge] Fix for cURL Error by @SebLaus in https://github.com/RSS-Bridge/rss-bridge/pull/4698
> * [GolemBridge] Fix pagination and empty list by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4710
> * Avoid GitHub/GitLab Issue Comments Warnings by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4711
> * fix(heise): try to fix memory leak issues by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4719
> * fix: deprecation error by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4720
> * [MinecraftBridge] Add article categories by @nairol203 in https://github.com/RSS-Bridge/rss-bridge/pull/4714
> * [MinecraftBridge] Add article image by @nairol203 in https://github.com/RSS-Bridge/rss-bridge/pull/4721
> * [FFXIVLodestoneNewsBridge] Add Bridge by @nairol203 in https://github.com/RSS-Bridge/rss-bridge/pull/4713
> * fix: Enclosure uses wrong image URL by @nairol203 in https://github.com/RSS-Bridge/rss-bridge/pull/4722
> * [CssSelectorComplexBridge] Use parsed timestamp as feed item time by @examosa in https://github.com/RSS-Bridge/rss-bridge/pull/4723
> * [KemonoBridge] Update to new API and add more services by @Phantop in https://github.com/RSS-Bridge/rss-bridge/pull/4699
> * [ReutersBridge] Add a new category "Artificial Intelligence" by @XruiDD in https://github.com/RSS-Bridge/rss-bridge/pull/4700
> * [RutubeBridge] Follow site updates to fix videos listing retrieval by @em92 in https://github.com/RSS-Bridge/rss-bridge/pull/4703
> * [NHKWorldJapanShowBridge] Add Bridge by @TReKiE in https://github.com/RSS-Bridge/rss-bridge/pull/4704
> * [InvestorsObserverBridge] add bridge by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4708
> * [SkyArteBridge] add bridge by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4718
> * [BrotFuerDieWeltBridge] Add bridge for "Brot für die Welt" by @lymnyx in https://github.com/RSS-Bridge/rss-bridge/pull/4709
> * [InvestorsObserverBridge] add `LIBXML_NONET` to prevent XXE by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4724
> * [TicketioBridge] Add Bridge by @SebLaus in https://github.com/RSS-Bridge/rss-bridge/pull/4687
> * [XPathBridge] Catch null values and improvements by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4706
> * [YouTubeFeedExpanderBridge] Add option to exclude shorts by @xnand-dot-xyz in https://github.com/RSS-Bridge/rss-bridge/pull/4729
> * [MagicTheGatheringBridge] Implement bridge for all categories on MTG website by @thefranke in https://github.com/RSS-Bridge/rss-bridge/pull/4730
> * The Oatmeal bridge by @t0stiman in https://github.com/RSS-Bridge/rss-bridge/pull/4732
> * test: fix deprecation error by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4733
> * chore: upgrade composer deps by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4734
> * chore: upgrade squizlabs/php_codesniffer 3.13.4 => 4.0.0 by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4735
> * chore: downgrade phpcs 4.0.0 => 3.13.4 by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4736
> * chore: try to fix failing ci by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4737
> * ci: update composer with php platform 7.4 by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4738
> * [HeiseBridge] Avoid double header image on some posts by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4740
> * [GolemBridge] Fix YouTube embeds by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4747
> * [HeiseBridge] Remove notice of embedded content by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4754
> * [GolemBridge] Fix multiple YouTube embeds by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4769
> * Normalize www.youtube.com links to this domain by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4771
> * Update AppleMusicBridge HTML parsing by @retinoic in https://github.com/RSS-Bridge/rss-bridge/pull/4746
> * [MinecraftBridge] fix: encode image URLs + refactor by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4750
> * [TldrTechBridge] Rename Webdev and add new channels by @BryanWall in https://github.com/RSS-Bridge/rss-bridge/pull/4758
> * [CybernewsBridge] add `LIBXML_NONET` and fix lint by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4727
> * [SkyArteBridge] add `LIBXML_NONET` and fix lint by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4726
> * [html] fix convertLazyLoading: set img src to valid single url by @User123698745 in https://github.com/RSS-Bridge/rss-bridge/pull/4743
> * [ComboiosDePortugalBridge] Support for new website by @FJSFerreira in https://github.com/RSS-Bridge/rss-bridge/pull/4741
> * [BadenOnlineBridge] add bridge by @tillcash in https://github.com/RSS-Bridge/rss-bridge/pull/4761
> * refactor(skyartebridge): replace simplexml with DOMDocument by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4772
> * feat: introduce convenience function get_sitemap by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4773
> * fix(http): http headers missing by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4774
> * fix(container): implement offsetExists by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4775
> * refactor(feed_item): remove logger dep by @dvikan in https://github.com/RSS-Bridge/rss-bridge/pull/4776
> * [CraigslistBridge] Updated selectors to match new structure by @KappaPrajd in https://github.com/RSS-Bridge/rss-bridge/pull/4753
> * Revert "[BadenOnlineBridge] add bridge" by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4777
> * [PokemonTVBridge] Remove by @Bockiii in https://github.com/RSS-Bridge/rss-bridge/pull/4783
> * [TeefuryBridge] Fixed by @Bockiii in https://github.com/RSS-Bridge/rss-bridge/pull/4784
> * CI: Use a SSH deploy key for PR HTML previews by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4782
> * [Oglaf] Add title and alt text to Oglaf feed by @Cyberax in https://github.com/RSS-Bridge/rss-bridge/pull/4332
> * [HackerNews] Fix tag containing comment by @rakoo in https://github.com/RSS-Bridge/rss-bridge/pull/4226
> * Change `ENV` in Containerfile from deprecated format by @Mynacol in https://github.com/RSS-Bridge/rss-bridge/pull/4788
> * [actions] prhtmlgenerator and other workflow improvements by @User123698745 in https://github.com/RSS-Bridge/rss-bridge/pull/4787
> …

## 2026-09-30

- Upgrading from upstream version 2025.08.05-1 -> 2026-09-30

## 2025.08.05-1

- Initial release.
- RSS-Bridge `2025-08-05`: thin wrapper, no options, no custom entrypoint —
  upstream's own Debian image (nginx + php-fpm) already supervises both
  processes via its own entrypoint, and all configuration is file-based
  (`config.ini.php`, `whitelist.txt`, custom bridges) via the mapped
  `/config` volume, which is exactly the directory upstream's own entrypoint
  already copies from on start.
- Upstream has no semver releases; tracks date-based tags (e.g.
  `2025-08-05`), confirmed matching 1:1 between GitHub releases and Docker
  Hub image tags.
- Ships an AppArmor profile (`apparmor.txt`).
- `icon.png`/`logo.png` rendered from upstream's own `static/favicon.svg`.
