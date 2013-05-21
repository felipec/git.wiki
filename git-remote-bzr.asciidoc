'git-remote-bzr' is the official Bazaar bridge from the Git project, once installed, it allows you to clone, fetch and push to and from Bazaar repositories as if they were Git ones:

--------------------------------------
git clone "bzr::lp:ubuntu/hello"
--------------------------------------

To enable this, simply add the 'git-remote-bzr' script anywhere in your `$PATH`:

--------------------------------------
wget https://raw.github.com/felipec/git/fc/master/contrib/remote-helpers/git-remote-bzr.py -O ~/bin/git-remote-bzr
chmod +x ~/bin/git-remote-bzr
--------------------------------------

That's it :)

== Notes ==

Remember to run `git gc --aggressive` after cloning a repository, specially if it's a big one. Otherwise lots of space will be wasted.

The oldest version of mercurial supported is 2.0. Older versions are not tested.

=== Caveats ===

Limitations of the remote-helpers' framework apply. In particular, these commands don't work:

* `git push origin :branch-to-delete`
* `git push origin old:new` (it will push 'old') (patch available)
* `git push --dry-run origin branch` (it will push) (patch available)

== Other projects ==

There are other 'git-remote-bzr' projects out there, do not confuse this one, this is the one distributed officially by the Git project:

* https://launchpad.net/bzr-git[bzr-git's git-remote-hg]
* https://github.com/lelutin/git-remote-bzr[lelutin 's git-remote-bzr]