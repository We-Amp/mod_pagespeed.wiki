Incomplete list of bugs that are ready to be worked on, roughly in descending order of priority.

* strip subresource hints [#973](https://github.com/pagespeed/mod_pagespeed/issues/973)
* ngx_pagespeed should accept non .pagespeed. MapProxyDomain requests [#1015](https://github.com/pagespeed/ngx_pagespeed/issues/1015)
* don't allow newlines when converting meta tags [#1083](https://github.com/pagespeed/mod_pagespeed/issues/1083)
* strip `Alternate-Protocol` and any other hop-by-hop headers in MapProxyDomain [#1090](https://github.com/pagespeed/mod_pagespeed/issues/1090)
* add newlines between combined css files [#1165](https://github.com/pagespeed/mod_pagespeed/issues/1165)
* stop printing noise debug info in ngx_pagespeed [#895](https://github.com/pagespeed/ngx_pagespeed/issues/895)
* invalidate metadata cache entry on reconstruction failure [#1145](https://github.com/pagespeed/mod_pagespeed/issues/1145)
* automatically disable combining/sharding when running under http2 [#1166](https://github.com/pagespeed/mod_pagespeed/issues/1166)
* dedup_inlined_images fails if you switch away from the page mid-load [#1002](https://github.com/pagespeed/mod_pagespeed/issues/1002)
* ngx_pagespeed should work with the brotli module (currently optimizations are disabled) [#1021](https://github.com/pagespeed/ngx_pagespeed/issues/1021)
* keep defer_js from double-fetching [#1054](https://github.com/pagespeed/mod_pagespeed/issues/1054)
* Support Apache's [environment variables](https://httpd.apache.org/docs/2.2/env.html) [#1179](https://github.com/pagespeed/mod_pagespeed/issues/1179)
* ngx_pagespeed doesn't allow purging if off at the top level but on in a vhost [#1077](https://github.com/pagespeed/mod_pagespeed/issues/1077)
* Don't inline favicon images [#1022](https://github.com/pagespeed/mod_pagespeed/issues/1022)
* Don't accumulate waveforms if no one is looking at them [#1127](https://github.com/pagespeed/mod_pagespeed/issues/1127)
* Respect configured forward proxies for fetching [#974](https://github.com/pagespeed/mod_pagespeed/issues/974)
* MapProxyDomain doesn't apply to insert_ga [#1099](https://github.com/pagespeed/mod_pagespeed/issues/1099)
* don't build boringssl if we're linking against system libraries (currently doing wasteful work) [#1139](https://github.com/pagespeed/mod_pagespeed/issues/1139)
* notice incomplete fetches with serf [#1046](https://github.com/pagespeed/mod_pagespeed/issues/1046)
* create pedantic5 filter to disable optimizations that are not technically allowed even in html5 [#1153](https://github.com/pagespeed/mod_pagespeed/issues/1153)

Continue categorizing from: 972