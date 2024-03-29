
# Network Filters


| Feature | Supported | Note |
|:--- |:---:|:-- |
| `*`, wildcard | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#-aka-all-urls) |
| `^`, separator | ✓ | match any separator or EOL: `[^\w\d_.%-]\|$` |
| `@@filter`, exceptions | ✓ | |
| `\|filter`, left anchor | ✓ | match left of URL |
| `filter\|`, right anchor | ✓ | match right of URL |
| `\|\|filter`, hostname anchor | ✓ | match hostname of URL |
| RegExp | ✓ | |
| Pre-parsing directives | ✓ | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#pre-parsing-directives) |
| | | |
| | | |
| **Type** | **Supported** | **Note** |
| | | |
| | | |
| `$~type` (negation) | ✓ | |
| `$image` | ✓ | |
| `$media` | ✓ | |
| `$object` | ✓ | |
| `$object-subrequest` | ✓ | |
| `$other` | ✓ | |
| `$ping` | ✓ | |
| `$beacon` | ✓ | |
| `$script` | ✓ | |
| `$stylesheet` | ✓ | |
| `$css` | ✓ | alias for `stylesheet` |
| `$subdocument` | ✓ | |
| `$frame` | ✓ | alias for `subdocument` |
| `$xmlhttprequest` | ✓ | |
| `$xhr` | ✓ | alias for `xmlhttprequest` |
| `$font` | ✓ | |
| `$websocket` | ✓ | |
| `$webrtc` | ✗ | |
| `$popup` |  | [AdGuard's KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#popup) |
| | | |
| | | |
| **Option** | **Supported** | **Note** |
| | | |
| | | |
| `$domain` | ✓ | `\|`-separated list of domains or hostnames |
| `$~domain` | ✓ | negated domains or hostnames |
| `$badfilter` | ✓ | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#badfilter) |
| `$important` | ✓<sup>[1](#footnote1)</sup> | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#important), [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#important) |
| `$third-party` | ✓ | only apply yo third-party resources |
| `$3p` | ✓ | alias for `third-party` |
| `$first-party` | ✓ | alias for `~third-party` |
| `$1p` | ✓ | alias for `first-party` |
| `$redirect` | ✓<sup>[2](#footnote2)</sup> | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#redirect) |
| `$redirect=none` | ✓ | disable specific redirect filters |
| `$redirect-rule` | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#redirect-rule) |
| `$generichide` | ✓ | |
| `$ghide` | ✓ | alias for `generichide` |
| `$specifichide` | ✓ | |
| `$shide` | ✓ | alias for `specifichide` |
| `$elemhide` | ✓ | |
| `$ehide` | ✓ | alias for `elemhide` |
| `$csp` | ✓<sup>[3](#footnote3)</sup>  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#csp) |
| `$match-case` | ✗ | all filters are considered case insensitive |
| `$document` | ✓ | |
| `$doc` | ✓ | alias for `document` |
| `$genericblock` | ✗ | [will not be supported](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#not-supported) |
| `$collapse` | | |
| `$content` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#content) |
| `$jsinject` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#jsinject) |
| `$urlblock` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#urlblock) |
| `$extension` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#extension) |
| `$empty` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#empty) |
| `$mp4` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#mp4) |
| `$replace` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#replace) |

<a name="footnote1">[1]</a> Missing is proper handling of exceptions with `$important` flag but there is currently no such filter in use in popular lists.

<a name="footnote2">[2]</a> Strict validation rules are not currently enforced.

<a name="footnote3">[3]</a> Missing strict validation of accepted CSP values.

# Cosmetic Filters

| Feature | Supported | Note |
|:---:|:---:|:--:|
| `##` selector | ✓ | |
| `#@#` exception | ✓ | |
| `hostnames` | ✓ | |
| `~hostnames` (negation) | ✓ | |
| `entities` | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#entity) |
| `~entities` (negation) | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#entity) |
| `:style` | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#style) |
| `+js(...)` | ✓ | inject specific javascript code into pages |
| `#@#+js()` | ✓ | disable scriptlet injection for a given site |
| | | |
| | | |
| **HTML filters** | | [uBlockOrigin's Wiki](https://github.com/gorhill/ublock/wiki/Static-filter-syntax#html-filters), [AgGuard's KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#html-filtering-rules) |
| | | |
| | | |
| `^script:has-text(...)` | ✓ |  |
| operators chaining | ✓ | only for `has-text(...)` |
| | | |
| | | |
| **Procedural filters** | | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#procedural-cosmetic-filters), [AgGuard's KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#extended-css-selectors-1) |
| | | |
| | | |
| `-abp-contains` |  | https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#cosmetic-css-rules-syntax-1 |
| `-abp-has` |  | |
| `-abp-properties` | | |
| `:has(...)` | ✓ | |
| `:has-text(...)` | ✓ | |
| `:if(...)` | ✓ | Deprecated in favor of `:has(...)` |
| `:if-not(...)` | | Deprecated in favor of `:not(:has(...))` |
| `:matches-css(...)` | | |
| `:matches-css-after(...)` | | |
| `:matches-css-before(...)` | | |
| `:min-text-length(...)` | | |
| `:nth-ancestor(...)` | | |
| `:upward(...)` | | |
| `:watch-attr(...)` | | |
| `:watch-attrs(...)` | | Deprecated in favor of `:watch-attr(...)` |
| `:xpath(...)` | | |

***

As of April 2019 the following proportion of all filters are supported:
- *network* = 96%
- *cosmetic* = 99%

As a point of comparison, here are the same numbers for other blockers:

**uBlock Origin**:
- *network* = 99%
- *cosmetic* = 100%

**AdblockPlus**:
- *network* = 98%
- *cosmetic* = 98%

**Brave**:
- *network* = 55%
- *cosmetic* = ? (currently cosmetic filters are not applied)