## Common Problems

### fatal: bad object type

Sometimes when you try to deploy, you'll get an error something like this:

```
$ fab staging branch:comments deploy
[sftp128.wpengine.com] Executing task 'branch'
On comments
[sftp128.wpengine.com] Executing task 'deploy'
[sftp128.wpengine.com] download: <file obj> <- /.git-ftp.log
Setting rollback point...
[localhost] local: git tag -af rollback d3f9456d38b221da9d8de573b1351f04b65a83d2 -m "rollback tag"
fatal: bad object type.

Fatal error: local() encountered an error (return code 128) while executing 'git tag -af rollback d3f9456d38b221da9d8de573b1351f04b65a83d2 -m "rollback tag"'

Aborting.
Disconnecting from sftp128.wpengine.com... done.
```

You can replicate the `fatal: bad object type` error by copying and pasting the line that appears just before it, after the colon (`git tag -af rollback d3f9456d38b221da9d8de573b1351f04b65a83d2 -m "rollback tag"` in the example above). This is an error that occurs on your local system. Not a very helpful error message.

My theory is that this occurs when someone else has deployed to the same server, and in the process has set the rollback tag on their end, but your rollback tag is out of sync with theirs.

When Lucio experienced this issue today, and I was the last person to deploy to staging, we resolved it by doing the following:

1. Nick checked out his master branch.
2. Nick pushed tags to Github with `git push --tags`.
3. Lucio checked out his master branch.
4. Lucio pulled tags from Github with `git pull --tags`.

Lucio was then able to push to staging with `fab staging master deploy`. Following this successful deployment, he was also able to deploy his `comments` branch to staging as seen in the example above.