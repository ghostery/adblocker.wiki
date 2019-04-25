
# Network Filters


| Feature | Supported | Note |
|:--- |:---:|:-- |
| `*`, wildcard | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#-aka-all-urls) |
| `^`, separator | ✓ | |
| `@@filter`, exceptions | ✓ | |
| `\|filter`, left anchor | ✓ | |
| `filter\|`, right anchor | ✓ | |
| `\|\|filter`, hostname anchor | ✓ | |
| RegExp | | |
| Pre-parsing directives | | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#pre-parsing-directives) |
| | | |
| | | |
| **Option** | **Supported** | **Note** |
| | | |
| | | |
| `$domain` | ✓ | `\|`-separated list of domains or hostnames |
| `$~domain` | ✓ | negated domains or hostnames |
| `$badfilter` | ✓ | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#badfilter) |
| `$important` | ✓ | [uBlockOrigin' Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#important) |
| `$third-party` | ✓ | only apply yo third-party resources |
| `$3p` | ✓ | alias for `third-party` |
| `$first-party` | ✓ | alias for `~third-party` |
| `$1p` | ✓ | alias for `first-party` |
| `$redirect` | ✓ [3] | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#redirect) |
| `$generichide` | ✓ | |
| `$elemhide` | ✓ | [using uBlockOrigin's semantics](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#not-supported) |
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
| `$xmlhttprequest` | ✓ | |
| `$xhr` | ✓ | alias for `xmlhttprequest` |
| `$websocket` | ✓ | |
| `$font` | ✓ | |
| `$collapse` | | |
| `$important` | ✓ [1]  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#important) |
| `$csp` | ✓ [2]  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#csp) |
| `$match-case` | | all filters are considered case insensitive |
| `$collapse` | | |
| `$content` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#content) |
| `$jsinject` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#jsinject) |
| `$urlblock` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#urlblock) |
| `$extension` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#extension) |
| `$empty` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#empty) |
| `$mp4` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#mp4) |
| `$replace` |  | [AdGuard KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#replace) |
| `$document` |  | [will not be supported](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#not-supported) |
| `$genericblock` |  | [will not be supported](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#not-supported) |

[1] Missing is proper handling of exceptions with `$important` flag but there is currently no such filter in use in popular lists.
[2] Missing strict validation of accepted CSP values
[3] Special `none` value is yet to be implemented and strict validation rules are not enforced

# Cosmetic Filters

**Features**

| Feature | Supported | Note |
|:---:|:---:|:--:|
| Entities | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#entity) |
| `:style` | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#style) |
| `script:inject(...)` | ✓ | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#scriptlet-injection) |
| `+js(...)` | ✓ | alias for `script:inject(...)` |
| | | |
| | | |
| Procedural filters | | [uBlockOrigin's Wiki](https://github.com/gorhill/uBlock/wiki/Static-filter-syntax#procedural-cosmetic-filters), [AgGuard's KB](https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#extended-css-selectors-1) |
| | | |
| `-abp-contains` |  | https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#cosmetic-css-rules-syntax-1 |
| `-abp-has` |  | |
| `:xpath(...)` | | |
| `:contains(...)` | | |
| `:has(...)` | | |
| `:has-text(...)` | | |
| `:if(...)` | | |
| `:if-not(...)` | | |
| `:properties(...)` | | |
| `:matches-css(...)` | | |
| `:matches-css-before(...)` | | |
| `:matches-css-after(...)` | | |

//  * Adguard
//    - #$# css rules (https://kb.adguard.com/en/general/how-to-create-your-own-ad-filters#cosmetic-css-rules-syntax-1)
//    - #@$# css rules exceptions
 * - contains