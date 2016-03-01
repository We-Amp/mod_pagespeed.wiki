_This list is maintained by jefftk.  If you have tasks you'd like to add, or you think something should move up or down on this list, write to jefftk@google.com or pagespeed-dev@googlegroups.com._

---

Issues that are ready to be worked on, in descending order of priority.

* ship a precompiled module for nginx for use with load_module
* strip subresource hints [#973](https://github.com/pagespeed/mod_pagespeed/issues/973)
* don't allow newlines when converting meta tags [#1083](https://github.com/pagespeed/mod_pagespeed/issues/1083)
* strip `Alternate-Protocol` and any other hop-by-hop headers in MapProxyDomain [#1090](https://github.com/pagespeed/mod_pagespeed/issues/1090)
* compose rel=canonical links [#1238](https://github.com/pagespeed/mod_pagespeed/issues/1238)
* allow setting headers on PageSpeed resources for CORS support [#1005](https://github.com/pagespeed/ngx_pagespeed/issues/1005)
* Optimize existing `srcset`s [#1274](https://github.com/pagespeed/mod_pagespeed/issues/1274)
* Support Brotli [#1148](https://github.com/pagespeed/mod_pagespeed/issues/1148)
* shorten ttl on ipro resources before they're optimized [#1220](https://github.com/pagespeed/mod_pagespeed/issues/1220)
* handle pages that set a content-security policy [#876](https://github.com/pagespeed/mod_pagespeed/issues/876)
* Handle redirects in resource fetching [#262](https://github.com/pagespeed/mod_pagespeed/issues/262)
* stop printing noise debug info in ngx_pagespeed [#895](https://github.com/pagespeed/ngx_pagespeed/issues/895)
* invalidate metadata cache entry on reconstruction failure [#1145](https://github.com/pagespeed/mod_pagespeed/issues/1145)
* automatically disable combining/sharding when running under http2 [#1166](https://github.com/pagespeed/mod_pagespeed/issues/1166)
* stop emitting multiple vary-accept-encoding headers [#1064](https://github.com/pagespeed/ngx_pagespeed/issues/1064)
* dedup_inlined_images fails if you switch away from the page mid-load [#1002](https://github.com/pagespeed/mod_pagespeed/issues/1002)
* Send back a new image size beacon on orientation change [#1199](https://github.com/pagespeed/mod_pagespeed/issues/1199)
* Apply extend_cache)images to svgs: [#1221](https://github.com/pagespeed/mod_pagespeed/issues/1221)
* keep defer_js from double-fetching [#1054](https://github.com/pagespeed/mod_pagespeed/issues/1054)
* Support Apache's [environment variables](https://httpd.apache.org/docs/2.2/env.html) [#1179](https://github.com/pagespeed/mod_pagespeed/issues/1179)
* Don't override static gzipping [#1053](https://github.com/pagespeed/ngx_pagespeed/issues/1053)
* ngx_pagespeed doesn't allow purging if off at the top level but on in a vhost [#1077](https://github.com/pagespeed/mod_pagespeed/issues/1077)
* Don't inline favicon images [#1022](https://github.com/pagespeed/mod_pagespeed/issues/1022)
* Support non-ascii urls [#1023](https://github.com/pagespeed/ngx_pagespeed/issues/1023)
* Don't accumulate waveforms if no one is looking at them [#1127](https://github.com/pagespeed/mod_pagespeed/issues/1127)
* Add support for [Redis](http://redis.io/) as a caching backend, similar to  the existing memcached 
support. [#777](https://github.com/pagespeed/ngx_pagespeed/issues/777) [intern project]
* Find out when we're breaking things by changing urls.  Make the server check for corrupt .pagespeed. urls, look at the referrer, and turn off renaming appropriately.
* Allow people to turn on combining etc for resources with ids.  Maybe with an id regexp, that could be * or something more restrictive?
* Respect configured forward proxies for fetching [#974](https://github.com/pagespeed/mod_pagespeed/issues/974)
* MapProxyDomain doesn't apply to insert_ga [#1099](https://github.com/pagespeed/mod_pagespeed/issues/1099)
* don't build boringssl if we're linking against system libraries (currently doing wasteful work) [#1139](https://github.com/pagespeed/mod_pagespeed/issues/1139)
* notice incomplete fetches with serf [#1046](https://github.com/pagespeed/mod_pagespeed/issues/1046)
* Insert subresource hints [#1158](https://github.com/pagespeed/mod_pagespeed/issues/1158)
* Convert WOFF to WOFF2 for supporting browsers.  WOFF2 has a font-specific compression algorithm that makes for much smaller font files.
* optimize existing svg files [#1231](https://github.com/pagespeed/mod_pagespeed/issues/1231)
* Add [SRI](http://www.w3.org/TR/SRI/) support. When PageSpeed puts resources on a CDN, put a hash in the html so the CDN can't modify the file. [#961](https://github.com/pagespeed/ngx_pagespeed/issues/961)
* Add FreeBSD support [#1073](https://github.com/pagespeed/mod_pagespeed/issues/1073) and OSX support [#612](https://github.com/pagespeed/mod_pagespeed/issues/612)
* create pedantic5 filter to disable optimizations that are not technically allowed even in html5 [#1153](https://github.com/pagespeed/mod_pagespeed/issues/1153)
* Don't emit type=text/javascript on script tags [#1207](https://github.com/pagespeed/mod_pagespeed/issues/1207)

This list is not complete; bugs earlier than #972 haven't been categorized.