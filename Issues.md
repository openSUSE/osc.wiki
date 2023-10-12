# Issues

These are known issue trackers related to osc.


## GitHub
* https://github.com/openSUSE/osc/issues
* https://github.com/openSUSE/osc/pulls


## build.opensuse.org
* https://build.opensuse.org/package/requests/openSUSE:Tools/osc
* https://build.opensuse.org/package/requests/openSUSE:Factory/osc


## bugzilla.opensuse.org
* All open bugs assigned to 'osc' component:
  https://bugzilla.opensuse.org/buglist.cgi?bug_status=UNCONFIRMED&bug_status=NEW&bug_status=CONFIRMED&bug_status=IN_PROGRESS&bug_status=REOPENED&bug_status=VERIFIED&component=osc
  * this is the osc backlog in openSUSE bugzilla

* All open bugs with summary starting with 'osc' that are not assigned to 'osc' component:
  https://bugzilla.opensuse.org/buglist.cgi?bug_status=UNCONFIRMED&bug_status=NEW&bug_status=CONFIRMED&bug_status=IN_PROGRESS&bug_status=REOPENED&bug_status=VERIFIED&f1=component&o1=notequals&v1=osc&short_desc=%5E%5B%5Ea-z%5D*osc&short_desc_type=regexp
  * most of the listed bugs should be moved to `openSUSE Build Service / osc`

* All open bugs with 'osc' in summary that do not fall to any of the previous queries:
  https://bugzilla.opensuse.org/buglist.cgi?bug_status=UNCONFIRMED&bug_status=NEW&bug_status=CONFIRMED&bug_status=IN_PROGRESS&bug_status=REOPENED&bug_status=VERIFIED&f1=component&o1=notequals&v1=osc&f2=short_desc&o2=notregexp&v2=^[^a-z]*osc&short_desc=osc&short_desc_type=allwordssubstr
  * some of the listed bugs should be moved to `openSUSE Build Service / osc`


## bugzilla.redhat.com
* All open bugs assigned to 'osc' component:
  https://bugzilla.redhat.com/buglist.cgi?bug_status=__open__&component=osc