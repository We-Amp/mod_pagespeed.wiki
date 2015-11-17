Below are features we want to have in PageSpeed, but haven't gotten to yet.  If you're interested in getting started contributing to PageSpeed, here are good places to start:

* Insert subresource hints [#1158](https://github.com/pagespeed/mod_pagespeed/issues/1158)

* Add [SRI](http://www.w3.org/TR/SRI/) support. When PageSpeed puts resources on a CDN, put a hash in the html so the CDN can't modify the file. [#961](https://github.com/pagespeed/ngx_pagespeed/issues/961)

* Add support for [Redis](http://redis.io/) as a caching backend, similar to  the existing memcached 
support. [#777](https://github.com/pagespeed/ngx_pagespeed/issues/777)

* Add FreeBSD support [#1073](https://github.com/pagespeed/mod_pagespeed/issues/1073) and OSX support [#612](https://github.com/pagespeed/mod_pagespeed/issues/612)

* Handle redirects in resource fetching [#262](https://github.com/pagespeed/mod_pagespeed/issues/262)

* Support configurable TTL for IPRO resources instead of always counting down from 10min. [#928](https://github.com/pagespeed/ngx_pagespeed/issues/928)

* ~~Gzip resources in our HTTP cache; unzip them for clients that don't support gzip.~~
  * ~~crowell has looked into this some~~ Added in [1e516f](https://github.com/pagespeed/mod_pagespeed/commit/1e516f5a38cf43b07b20a511ca8aa8ce34275a1f)
  * Support Brotli [#1148](https://github.com/pagespeed/mod_pagespeed/issues/1148)

* Convert WOFF to WOFF2 for supporting browsers.  WOFF2 has a font-specific compression algorithm that makes for much smaller font files.

* Allow people to set headers on pagespeed-optimized resources [#1005](https://github.com/pagespeed/ngx_pagespeed/issues/1005)

* Find out when we're breaking things by changing urls.  Make the server check for corrupt .pagespeed. urls, look at the referrer, and turn off renaming appropriately.

* Allow people to turn on combining etc for resources with ids.  Maybe with an id regexp, that could be * or something more restrictive?