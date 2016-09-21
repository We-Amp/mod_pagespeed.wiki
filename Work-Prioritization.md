_This list is maintained by jefftk.  If you have tasks you'd like to add, or you think something should move up or down on this list, write to jefftk@google.com or pagespeed-dev@googlegroups.com._

---

Issues that are ready to be worked on, in descending order of priority.

* handle pages that set a content-security policy [#876](https://github.com/pagespeed/mod_pagespeed/issues/876) [morlovich has a [spec](https://docs.google.com/document/d/1Z_lPCyq3YE0Pk7-39txq5bZFTS9CjPj8HjaZi4k6lLg/edit#)]
* Handle redirects in resource fetching [#262](https://github.com/pagespeed/mod_pagespeed/issues/262) [in progress: otto]
* Insert preload hints [#1158](https://github.com/pagespeed/mod_pagespeed/issues/1158) [in progress: morlovich]
* Support Brotli [#1148](https://github.com/pagespeed/mod_pagespeed/issues/1148) [in progress: kees]
* automatically disable combining/sharding when running under http2 [#1166](https://github.com/pagespeed/mod_pagespeed/issues/1166) [in progress: morlovich]
* Load from File breaks large resources [#1386](https://github.com/pagespeed/mod_pagespeed/issues/1386) [in progress: jefftk]
* Allow people to turn on combining etc for resources with ids.  [#1384](https://github.com/pagespeed/mod_pagespeed/issues/1384) [in progress: jefftk]
* Fix X-Original-Content-Length [#1380](https://github.com/pagespeed/mod_pagespeed/issues/1380)
* Issues with stripping subresource hints [#1249](https://github.com/pagespeed/ngx_pagespeed/issues/1249) [in progress: jefftk]
* Respect `s-maxage` and `Age` [#1287](https://github.com/pagespeed/mod_pagespeed/issues/1287)
* inline_google_font_css should use minification [#1183](https://github.com/pagespeed/ngx_pagespeed/issues/1183)
* dedup_inlined_images fails if you switch away from the page mid-load [#1002](https://github.com/pagespeed/mod_pagespeed/issues/1002)
* Add support for [Redis](http://redis.io/) as a caching backend, similar to  the existing memcached 
support. [#777](https://github.com/pagespeed/ngx_pagespeed/issues/777) [in progess: yeputons]
* Strip Accept-Ranges when serving IPRO [#1383](https://github.com/pagespeed/mod_pagespeed/issues/1383)
* Send back a new image size beacon on orientation change [#1199](https://github.com/pagespeed/mod_pagespeed/issues/1199)
* Allow disabling optimizations via tags on attributes [#1320](https://github.com/pagespeed/mod_pagespeed/issues/1320) [in progress: jefftk]
* Support Apache's [environment variables](https://httpd.apache.org/docs/2.2/env.html) [#1179](https://github.com/pagespeed/mod_pagespeed/issues/1179)
* Don't override static gzipping [#1053](https://github.com/pagespeed/ngx_pagespeed/issues/1053)
* ngx_pagespeed doesn't allow purging if off at the top level but on in a vhost [#1077](https://github.com/pagespeed/mod_pagespeed/issues/1077)
* Support non-ascii urls [#1023](https://github.com/pagespeed/ngx_pagespeed/issues/1023)
* Don't accumulate waveforms if no one is looking at them [#1127](https://github.com/pagespeed/mod_pagespeed/issues/1127)
* Find out when we're breaking things by changing urls.  Make the server check for corrupt .pagespeed. urls, look at the referrer, and turn off renaming appropriately.
* Allow UrlValuedAttribute:image on elements with children [#1308](https://github.com/pagespeed/mod_pagespeed/issues/1308)
* Respect configured forward proxies for fetching [#974](https://github.com/pagespeed/mod_pagespeed/issues/974)
* MapProxyDomain doesn't apply to insert_ga [#1099](https://github.com/pagespeed/mod_pagespeed/issues/1099)
* don't build boringssl if we're linking against system libraries (currently doing wasteful work) [#1139](https://github.com/pagespeed/mod_pagespeed/issues/1139)
* notice incomplete fetches with serf [#1046](https://github.com/pagespeed/mod_pagespeed/issues/1046)
* Convert WOFF to WOFF2 for supporting browsers.  WOFF2 has a font-specific compression algorithm that makes for much smaller font files.
* Support JPEG-XR [#1346](https://github.com/pagespeed/mod_pagespeed/issues/1346)
* Support APNG [#1347](https://github.com/pagespeed/mod_pagespeed/issues/1347)
* Chunked encoding with IPRO+LFF [#1381](https://github.com/pagespeed/mod_pagespeed/issues/1381) and no etag present with IPRO+LFF [#1382](https://github.com/pagespeed/mod_pagespeed/issues/1382)
* Support unix sockets with memcached and redis [#760](https://github.com/pagespeed/mod_pagespeed/issues/760)
* Apply extend_cache_images to svgs: [#1221](https://github.com/pagespeed/mod_pagespeed/issues/1221)
* optimize existing svg files [#1231](https://github.com/pagespeed/mod_pagespeed/issues/1231)
* Add [SRI](http://www.w3.org/TR/SRI/) support. When PageSpeed puts resources on a CDN, put a hash in the html so the CDN can't modify the file. [#961](https://github.com/pagespeed/ngx_pagespeed/issues/961)
* Add FreeBSD support [#1073](https://github.com/pagespeed/mod_pagespeed/issues/1073) and OSX support [#612](https://github.com/pagespeed/mod_pagespeed/issues/612)
* Incompatible with mod_ruid2 [#635](https://github.com/pagespeed/mod_pagespeed/issues/635)
* create pedantic5 filter to disable optimizations that are not technically allowed even in html5 [#1153](https://github.com/pagespeed/mod_pagespeed/issues/1153)
* Don't emit type=text/javascript on script tags [#1207](https://github.com/pagespeed/mod_pagespeed/issues/1207)
* Support other platforms, like ARM [#1213](https://github.com/pagespeed/ngx_pagespeed/issues/1213)

This list is not complete; bugs earlier than #972 haven't been categorized unless they've come up as continuing issues.