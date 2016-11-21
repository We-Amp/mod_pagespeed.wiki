# ~~~ This is a draft, and explains how things will hopefully be soon, not how they are yet. ~~~

How to make changes to pagespeed:

1) If you don't have a github account, [make one](https://github.com/join).  Then [set up ssh keys](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/)

2) Set up a development client:

```
git clone git@github.com:pagespeed/ngx_pagespeed.git
cd ngx_pagespeed
scripts/build_ngx_pagespeed.sh --devel
```

This will put an ngx_pagespeed checkout in your current directory, download mod_pagespeed, apache, and nginx inside that, then build PSOL, apache, and nginx from source.  It will put the apache it builds in `~/apache2`, because you only have to build it once and multiple checkouts/branches can share the same copy.

2) Make changes to files.  Rough overview of the source tree:

[fill this in]

3) Run tests:


```
cd ~/ngx_pagespeed/testing_dependencies/mod_pagespeed/devel
make apache_test  # unit tests
make apache_debug_smoke_test  # system tests
make apache_debug_leak_test  # unit tests and smoke tests under valgrind
./checkin  # those tests, and many more, very slow

cd ~/ngx_pagespeed/
test/run_tests.sh
```