Issues that still need to be fixed:

* [#1044](https://github.com/pagespeed/mod_pagespeed/issues/1044) resource corruption

Fixed issues that need cherry-picking:

In master(ngx) or branch 32(apache):
* [#913](https://github.com/pagespeed/ngx_pagespeed/issues/913) nginx date issue on 32 bit 
* [#956](https://github.com/pagespeed/ngx_pagespeed/issues/956) `pagespeed off` requiring `FileCachePath` 
* [#1060](https://github.com/pagespeed/mod_pagespeed/issues/1060) spurious warning
* [#1043](https://github.com/pagespeed/mod_pagespeed/issues/1043) source maps and javascript
* [#1040](https://github.com/pagespeed/mod_pagespeed/issues/1040) inline google font css
* [#1070](https://github.com/pagespeed/mod_pagespeed/issues/1070) blacklist opera mini for lazyload images
* [#965] (https://github.com/pagespeed/ngx_pagespeed/issues/965)  PageSpeed silently crashing returning partial web pages
* [#1050](https://github.com/pagespeed/mod_pagespeed/issues/1050) empty resources & followup cl 6c78f97f5ac569ea16cf936eda33abeeb5010a06
* [#1081](https://github.com/pagespeed/mod_pagespeed/issues/1081) bad ipro caching of incomplete responses
* [#1078](https://github.com/pagespeed/mod_pagespeed/issues/1078) dcheck-fail on bad images
* [#1039](https://github.com/pagespeed/mod_pagespeed/issues/1039) leaked rewrite drivers on destruction
* [#1068](https://github.com/pagespeed/mod_pagespeed/issues/1068) css import flattening
* [#1087](https://github.com/pagespeed/mod_pagespeed/issues/1087) critical images js
* [#1048](https://github.com/pagespeed/mod_pagespeed/issues/1048) waiting for completion
* [#972](https://github.com/pagespeed/ngx_pagespeed/issues/972) better debug messages

# Release was moved to 1.9.32.6-beta, 1.9.32.4 was a security patch release.