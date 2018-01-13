Links to design documents, explaining changes to mod_pagespeed and ngx_pagespeed.  Some of these have been implemented, some haven't, and they're generally only current as of the date they're marked.  In general, it's best to assume that information here is obsolete, but it's useful for understanding why things were done the way they were done.

Ones marked with an `*` are relatively significant and generally still relevant (as of 2017-01-05).

* 2018-01-13 [Handling Subresource Integrity](https://github.com/apache/incubator-pagespeed-mod/wiki/Handling-Subresource-Integrity) `*`
* 2017-01-11 [Thoughts on what's needed to support CSP properly](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Brainstorming-PageSpeed-Optimization-Products-and-Content-Security-Policy)
* 2016-12-16 [Central Controller](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Central-Controller) `*`
* 2013-06-25 [Below the Fold Beaconing for Split HTML](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Below-the-Fold-Beaconing-for-Split-HTML)
* 2013-05-20 [Using Scanline as Intermediate Data for Image Rewriting](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Using-Scanline-as-Intermediate-Data-for-Image-Rewriting) `*`
* 2013-05-16 [UserAgent classes for fragmenting cached rewritten HTML](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-UserAgent-classes-for-fragmenting-cached-rewritten-HTML)
* 2013-04-12 [Securing Critical CSS Beacons](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Securing-Critical-CSS-Beacons)
* 2013-04-10 [HTML Caching + PageSpeed: Use cases](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-HTML-Caching-plus-PageSpeed)
* 2013-04-08 [HTML Caching in PageSpeed (Plan)](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-HTML-Caching-in-PageSpeed-(Plan))
* 2013-04-?? [Beaconing dependent optimizations and downstream caching](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Beaconing-dependent-optimizations-and-downstream-caching)
* 2013-03-21 [Flushing individual cache entries in mod_pagespeed](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Flushing-individual-cache-entries-in-mod_pagespeed)
* 2013-03-14 [HTML Caching in PageSpeed](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-HTML-Caching-in-PageSpeed)
* 2013-03-?? [Cache Purge API](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Cache-Purge-API)
* 2013-03-07 [PSOL Console](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-PSOL-Console)
* 2013-03-04 [Critical CSS Beaconing](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Critical-CSS-Beaconing)
* 2013-03-04 [Fully Shared PSOL System Tests](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Fully-Shared-PSOL-System-Tests)
* 2013-02-27 [Beaconing vs PhantomJS](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Beaconing-vs-PhantomJS)
* 2013-02-11 [Shared Apache/Nginx System Tests](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Shared-Apache-Nginx-System-Tests)
* 2013-01-15 [Caching compressed content in PSOL](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc: Caching-compressed-content-in-PSOL)
* 2013-01-11 [Embedding Image settings in .pagespeed. URLs](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Embedding-Image-settings-in-.pagespeed.-URLs)
* 2013-01-03 [IPRO Metadata Cache Lookup New Design](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-IPRO-Metadata-Cache-Lookup-New-Design)
* 2012-12-26 [Critical Image Beaconing](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Critical-Image-Beaconing) `*`
* 2012-12-15 [Property Cache Modifications](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Property-Cache-Modifications)
* 2012-11-28 [Cache Html Rewriter Flow](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Cache-Html-Rewriter-Flow)
* 2012-11-07 [Adding new features to MPS by changing PSOL](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Adding-new-features-to-MPS-by-changing-PSOL)
* 2012-10-07 [Split HTML Rewriter](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Split-HTML-Rewriter)
* 2012-07-19 [Cache invalidation of URL patterns](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Cache-invalidation-of-URL-patterns)
* 2012-03-09 [Flush Subresources Early](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Flush-Subresources-Early)
* 2012-03-05 [Detecting and Fixing Reflows](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Detecting-and-Fixing-Reflows)
* 2012-02-29 [Flush Head Early](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Flush-Head-Early)
* 2012-01-10 [Property Cache](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Caching-Properties-of-HTML-Files)
* 2012-01-?? [Javascript Rewriting Ideas](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Javascript-rewriting-ideas)
* 2011-11-?? [Inline Preview Images](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Inline-Preview-Images)
* 2011-11-?? [Javascript Embedding](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Javascript-Embedding)
* 2011-11-29 [Prefetching Page Resources](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Prefetching-page-resources)
* 2011-10-?? [Inline CSS Imports](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Inline-CSS-Imports)
* 2011-08-?? [Automatic Prerendering](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Automatic-Prerendering)
* 2011-04-?? [Asynchronous Rewriting Framework](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Asynchronous-Rewriting-Framework) `*`
* 2011-02-?? [Rewrite Result Metadata Caching](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Rewrite-Result-Metadata-Caching)
* 2011-01-?? [Prefetch Proposal](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Prefetch-Proposal)
* 2010-11-?? [CSS Parsing](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-CSS-Parsing)
* 2010-11-?? [Parsing and Rewriting Framework](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Parsing-and-Rewriting-Framework)
* 2010-11-?? [Image rewriting specification](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Image-rewriting-specification)
* 2010-10-?? [Resource Naming](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Resource-Naming)
* 2010-04-10 [Resource Cache Extension](https://github.com/pagespeed/mod_pagespeed/wiki/Design-Doc:-Resource-Cache-Extension)
