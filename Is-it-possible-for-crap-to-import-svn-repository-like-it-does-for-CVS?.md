I've been using `crap` professionally to bridge `CVS` into git for two years, and I've been very satisfied with it. However, I now have to do the same thing at work with `svn`. Therefore, I'm wondering if it would be possible to use `crap` for this purpose. If not, in your opinion, which tool is the best? Is `git-svn` good enough?

>   `git-svn` seems pretty good to me, it works very well for 2-way connectivity and supports many svn features.
   When you do the initial clone, make sure you get the git branch/tag structure properly matching the svn structure. 