The following notes are from when we were transferring the site from TribApps-hosted EC2 instance to WPEngine, and we used S3 as an intermediate location to store the contents of `wp-content/uploads`. We probably won't have to do this again but the instructions could still help if we deal with S3 in the future.

***

Since I spun down the m3.medium instance mentioned previously due to inactivity and not wanting to be charged for it, I now need to spin up another instance. Here are the steps I've gone through:

- Create new m3.medium instance with 120 GB main volume mounted at / using SSD storage.
- Create new key pair I've called `kraken.pem`. Download this permission file, move to `~/.ssh` folder, change permissions with `chmod 0600 ~/.ssh/kraken.pem`.
- Add new host entry to `~/.ssh/config`:

```
Host ec2_download
  HostName ec2-54-68-188-99.us-west-2.compute.amazonaws.com
  User ubuntu
  IdentityFile ~/.ssh/kraken.pem
```

- SSH to the new instance with `ssh ec2_download`.
- Create `~/.screenrc` with the following contents:

```
term "screen-256color"
startup_message off
caption string "%?%F%{= Bk}%? %C%A %D %d-%m-%Y %{= kB} %t%= %?%F%{= Bk}%:%{= wk}%? %n "
hardstatus alwayslastline
hardstatus string '%{= kG}[ %{G}%H %{g}][%= %{= kw}%?%-Lw%?%{r}(%{W}%n*%f%t%?(%u)%?%{r})%{w}%?%+Lw%?%?%= %{g}][%{B} %d/%m %{W}%c %{g}]'
defscrollback 10000
```

- Start a screen session with `screen`.
- Create a `media` directory in the home folder with `mkdir ~/media` and change directory into it with `cd ~/media`. Create a subfolder `2014` with `mkdir 2014`.

## S3 Sync to Local

- Download s3cmd with `wget "http://downloads.sourceforge.net/project/s3tools/s3cmd/1.5.0-rc1/s3cmd-1.5.0-rc1.tar.gz?r=http%3A%2F%2Fsourceforge.net%2Fprojects%2Fs3tools%2Ffiles%2Fs3cmd%2F&ts=1410459949&use_mirror=superb-dca3" -O s3cmd.tar.gz`. Expand the archive with `tar czvf s3cmd.tar.gz`.
- Install s3cmd prerequisites with `sudo apt-get install python-dateutil`.
- Synchronize the uploads for 2014 from S3 to the local system with `./s3cmd-1.5.0-rc1/s3cmd --access_key="AKIAIDFX6LEN7Y5KK3LA" --secret_key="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" sync s3://wpmedia.vivelohoy.com/wp-content/uploads/2014/ ./2014/`.

## Mounting WPEngine SFTP

- Create a new screen window to continue working while this sync is working using the key combination CTRL-a CTRL-c (first do CTRL-a, release, then do CTRL-c).
- Install the `sshfs` program so we can mount the WPEngine SFTP account to a path with `sudo apt-get install sshfs`.
- Create a directory `wpengine` inside the `~/media` folder with `mkdir ~/media/wpengine`.
- Mount the uploads folder on WPEngine to this new folder using the command `sshfs vivelohoy3@sftp128.wpengine.com:/wp-content/uploads/ ./wpengine/`. Get the password from the DEV LOGINS spreadsheet.

## Copy Data to WPEngine

- Switch back to the first screen session to watch the s3cmd sync progress with the key combination CTRL-a CTRL-a. When it is finished, proceed.
- Copy the contents of `./2014/09` to `./wpengine/2014/09` with `rsync -av --ignore-existing ./2014/09/ ./wpengine/2014/09`.
- When the copy finishes, verify that you can access the last copied file by taking the name of the file and appending it to `http://vivelohoy3.wpengine.com/uploads/2014/09/` and opening that in a browser.