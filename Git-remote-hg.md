The oldest version of mercurial supported is 1.9. For the most part 1.8 works, but you might experience some issues.

## Pushing branches

To push a branch, you need to use the "branch/" prefix:

% git checkout branch/next
\# do stuff
% git push origin branch/next

## Cloning HTTPS

The best way is specify the user and password in the URL:

https://user:password@bitbucket.org/user/repo