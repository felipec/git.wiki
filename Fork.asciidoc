git-fc is a friendly fork, which means it's a fork that won't deviate from the mainline; it is more like a branch in Git terms. This branch will move forward close to Git's mainline, and it could be merged at any point in time, if the maintainer wished to do so.

git-fc doesn't include experimental code, or half-assed features, so you can expect the same level of stability as Git's mainline. Also, it doesn't remove any feature, or do any backwards incompatible changes, so you can replace git with git-fc and you wouldn't notice the difference. The difference comes in the extra features. That is all.

=== @ shortcut ===

Foobar. Basically you can use `@` as a shortcut of `HEAD`, in all the cases you can do `@{something}`.

=== Nice 'branch -v' ===

Currently `git branch -v` will show you the tracking status (ahead/behind), but wouldn't show you which from which branch, and it takes considerable amount of time (compared to most Git commands).

This is fixed so the branch is showed instead, which is more useful and faster. If you want the tracking status, you can use `git branch -vv` which shows everything, as with Git mainline.

  fc/branch/fast      177dcad [master] branch: reorganize verbose options
  fc/stage            abb6ad5 [master] completion: update 'git reset' new stage options
  fc/transport/improv eb4d3c7 [master] transport-helper: don't update refs in dry-run

=== Default aliases ===

Many (if not all) version control system tools have shortcuts for their most common operations; hg ci, svn co, cvs st. But not Git, git-fc does:

  co = checkout
  ci = commit
  rb = rebase
  st = status

If you have already these aliases, or mapped to something else, your aliases would take precedence over the default ones, so you won't have any problems.

=== New core.mode configuration ===

Git is already preparing users for the v2.0 release which would bring minor backward compatibility breakage, but some people would rather get rid of the warnings which are going to stay probably for many releases more and just move to the new behavior already.

Testing Git v2.0 behavior today would not only help git-fc, but also the Git mainline, and you can do that by setting core.mode = next, so if you do this and provide feedback about any issues, that would be greatly appreciated. Unfortunately you cannot test the v2.0 behavior in Git mainline because they rejected the patches, but you can in git-fc.

Please note that the v2.0 behavior might change in the future, before v2.0 is released, so if you enable this mode you need to be aware of that. Chances are you are not going to notice any difference anyway.

In addition to the "next" (v2.0) mode, there's the "progress" mode. This mode enables "next" plus other configurations that have been proposed to change by default in v2.0, but hasn't yet been agreed.

In particular, you get these:

  merge.defaulttoupstream = true
  branch.autosetupmerge = always
  mergetool.prompt = false

There might be more in the future, and suggestions are welcome.

=== Streamlined remote helpers ===

git-remote-hg and git-remote-bzr are remote helpers that allow two-way communication between Git and Mercurial/Bazaar. These are relatively new but already quite stable and solid. In order to use them in Git mainline you might need a bit of tinkering, and it's not straight-forward to package them for distributions.

With git-fc they are installed by default, and int the right way, making things easier for distributions.

=== Improvements to the transport helper ===

Git mainline doesn't support --force, --dry-run, or old:new refspecs for remote helpers, git-fc does.

The two way bridges between Git and Mercurial/Bazaar already work quite well, but they lack some features, specifically you cannot do --force, or --dry-run, or use an old:new refspec. If you are not familiar with the old:new refspec; you can do 'git push master:my-master', which would push your 'master' branch, as if it was named 'my-master' in the remote repository.

This is extremely useful if you are really serious about using Git as a transparent client to access a Mercurial repository.