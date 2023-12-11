Click [[:hotel:]()]() to return to GitLab Home.

# Gitlab restore process

---

## Overview

GitLab’s built-in restore process.
Restoring the backup will reinstate your projects, groups, users, issues, uploaded file attachments, and CI/CD job logs.

### Restore for Omnibus GitLab installations:

> Prerequisites:
> 
> 
> > This procedure assumes that:
> > 
> > - You have installed the exact same version and type (CE/EE) of GitLab Omnibus with which the backup was created.
> > - You have run `sudo gitlab-ctl reconfigure` at least once.
> > - GitLab is running. If not, start it using `sudo gitlab-ctl start`.

> Make sure the backup tar file that you are going to use for the restore, is in the backup directory described in your gitlab.rb configuration file (gitlab_rails['backup_path']).
If it is not, then copy the file to your backup location.See the example:sudo cp 114966637454_2022_04_25_10.6.4-ce_gitlab_backup.tar /var/opt/gitlab/backups/ sudo chown git.git /var/opt/gitlab/backups/114966637454_2022_04_25_10.6.4-ce_gitlab_backup.tar
> 

---

> Note: The default path for Gitlab backups is /var/opt/gitlab/backups. The directory is owned by the user git.
> 

### Gitlab Restore Steps:

> Stop the processes that are connected to the database. Leave the rest of the Gitlab processes running:
> 
> 
> > 1a. sudo gitlab-ctl stop unicorn
> > 
> > 
> > > 1b. sudo gitlab-ctl stop sidekiq
> > > 

> Verify the status of Gitlab
> 
> 
> > 2a. Run cmd: sudo gitlab-ctl status
> > 

> Note: GitLab does not back up the following configuration files,
> 
> 
> > SSL certificates,or system files.
> > 

> You are highly advised to read about storing configuration files. The Gitlab backup process document covers this.
> 

> Run the GitLab restore command, specifying the timestamp of the backup you wish to restore.
> 
> 
> > (Warning!!!) This command will overwrite the contents of your GitLab database!
> > 
> > 
> > > (example) sudo gitlab-rake gitlab:backup:restore BACKUP=1493107454_2018_04_25_10.6.4-ce
> > > 

> Once the GitLab restore process is complete, copy over the gitlab-secrets.json file.
> 
> 
> > /etc/gitlab/gitlab-secrets.json
> > 

> Restart GitLab
> 
> 
> > sudo gitlab-ctl restart
> > 

> Check the status of GitLab
> 
> 
> > sudo gitlab-rake gitlab:check SANITIZE=true
> > 

> (Note) If there is a GitLab version mismatch between your backup tar file and the installed version of GitLab, the restore command will abort with an error. Install the correct GitLab version and try again.
>