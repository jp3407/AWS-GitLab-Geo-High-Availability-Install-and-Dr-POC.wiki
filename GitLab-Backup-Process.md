# Gitlab Backup process

---

## Overview

GitLab’s built-in backup utility exports data created by users on your GitLab instance. This includes everything in the GitLab database and you’re on-disk Git repositories.
Restoring the backup will reinstate your projects, groups, users, issues, uploaded file attachments, and CI/CD job logs. The backup also covers GitLab Pages websites and Docker images uploaded to the integrated container registry 
Packages added to GitLab’s package registries are not supported. You should configure your installation to save packages to an external object storage provider if you need them to be recoverable without a manual rebuild.


### GitLab provides a command line interface to back up your entire instance, including:

- Database
- Attachments
- Git repositories data
- CI/CD job output logs
- CI/CD job artifacts
- LFS objects
- Container Registry images
- GitLab Pages content
- Snippets
- Group wikis (PREMIUM) 


### Backups do not include:
- Terraform state files
- Package registry files
- Mattermost data

> Note: GitLab does not back up any configuration files, SSL certificates, or system files. You are highly advised to read about storing configuration files

### Steps to back up Gitlab

Follow these steps on your primary or secondary server:
(reference Gitlab docs [https://docs.gitlab.com/ee/administration/backup_restore/backup_gitlab.html])

> 1 - Shut down GitLab service 
- >> 2 - `sudo gitlab-ctl stop unicorn` 
- >> 3 - `sudo gitlab-ctl stop sidekiq`
> 4 - Back up GitLab
    `sudo gitlab-backup create` – this works on Gitlab 12.2 > and newer
	,or
    >> - `sudo gitlab-rake gitlab:backup:create` - this works on older versions of Gitlab (Gitlab 12.1 <)
5. Create a folder named gitlab-old on the server 
>`mkdir ~/gitlab-old` 

> Note: If there is not enough space at local path ~/gitlab-old/ then use gitlab backup directory at /efs/gitlab-bkup
>> The backup will be saved as a tar archive in the directory defined by your GitLab configuration file. Omnibus installations default to using /var/opt/gitlab/backups. Each backup archive is named with its creation timestamp and GitLab version. 
>>> Example (pe_backup-2023-08-25_15.06.01_UTC.tgz)

> 6 - Copy the GitLab file configuration on folder /etc/gitlab (gitlab.rb and gitlab-secrets.json)
and folder /etc/gitlab/ssl to ~/gitlab-old 
>>> Note: If you are at Root , you do not need to type sudo
>> - `sudo cp /etc/gitlab/gitlab.rb ~/gitlab-old`
>> - `sudo cp /etc/gitlab/gitlab-secrets.json ~/gitlab-old`
>> - `sudo cp -R /etc/gitlab/ssl ~/gitlab-old`

>>> Note: First figure out which is the last backup so you can replace the XXXXXXXXXX in the following instructions: look for the last one in the list.
	>>>>- `sudo ls -lart /var/opt/gitlab/backups/`

You’ll will see a listing like: rw-------  1 git  git  36864000 Jan 24 15:10 1598274515_2022_01_24_13.6.7-ee_gitlab_backup.tar

> 7 - Copy the backup file to folder ~/gitlab-old
	>> `sudo cp /var/opt/gitlab/backups/XXXXXXXXXX_gitlab_backup.tar`

> 8 - Change permission and ownership of ~/gitlab-old
	>> `sudo chown user:user -R ~/gitlab-old`

> 9 - Transfer gitlab-old folder to new server
	>> - `scp -r /root/gitlab-old user@<new_server_ip>:/root/??? or use rsync`


> Note: **(Important)** Back Up your Config file:
>>GitLab’s back up script only manages user-created data. There are two other critical files essential to the operation of your GitLab server. These must be backed up too to ensure successful recovery of your instance.
>> - /etc/gitlab/gitlab.rb – This is your GitLab configuration file. All but the most basic of installations will usually acquire many modifications over time. Backing up this file lets you drop it into a new GitLab installation without having to start from scratch.
>> - /etc/gitlab/gitlab-secrets.json – This file must be backed up. It includes your database encryption key, secrets used for two-factor authentication, and other non-recoverable sensitive data. Misplacing this file could render any recovery effort impossible, even if you’ve got a functioning backup archive available.
> - You could use another cron task to backup these two files. They should be copied off your server so you can still access them if you face a hardware failure.
>> - **Warning**: The backup Rake task GitLab provides does not store your configuration files. The primary reason for this is that your database contains items including encrypted information for two-factor authentication and the CI/CD secure variables. Storing encrypted information in the same location as its key defeats the purpose of using encryption in the first place. For example, the secrets file contains your database encryption key. If you lose it, then the GitLab application will not be able to decrypt any encrypted values in the database.

> The secrets file may change after upgrades.
You should back up the configuration directory. 

> At the very minimum, you must back up:
>>- /etc/gitlab/gitlab-secrets.json
>>- /etc/gitlab/gitlab.rb

You may also want to back up the following files in the event you have to perform a full machine restore.
>- TLS keys `/etc/gitlab/ssl`
>- Certificates `/etc/gitlab/trusted-certs`
>- SSH host keys `/etc/ssh/`

## Excluding data types or container registries during Back Up:

Defining the SKIP environment variable lets you exclude specific operations from running, slimming down your final archive. 

The environment variable takes a comma-separated list of data types. You can find the currently supported options in the GitLab wiki.[https://docs.gitlab.com/ee/administration/backup_restore/backup_gitlab.html#excluding-specific-directories-from-the-backup]

Here’s how to back up everything except container registry images:

---
>"Run cmd":
>> `sudo gitlab-backup create SKIP=registry`
---

### Excluding specific directories from the backup:
For example: You can do the backup/restore process while excluding the container registry completely and move that to S3 later?

> You can exclude specific directories from the backup by **adding the environment variable SKIP**, whose values are a comma-separated list of the following options:
- db (database)
- uploads (attachments)
- builds (CI job output logs)
- artifacts (CI job artifacts)
- lfs (LFS objects)
- registry (Container Registry images)
- pages (Pages content)
- repositories (Git repositories data)
>> `sudo gitlab-backup create SKIP=db,uploads`

> Note: All wikis are backed up as part of the repositories group. Non-existent wikis are skipped during a backup.

### On-Demand Back up process to S3
>Note: The following information assumes you have configuered and migrated to Object Storage.

GitLab can automatically save your backups to S3-compatible object storage providers. Uncomment the backup_upload_connection lines and add your connection details:
> 1 - Add the following to the /etc/gitlab/gitlab.rb
>> Note: (**If using an IAM Profile, do not configure aws_access_key_id & aws_secret_access_key**) 
> - Use the option:
> >>`use_iam_profile' => true`
>
>> If you are uploading to S3, you must set a backup_upload_remote_directory key. Find this line in the config file, see the example below, set the name of ypour S3 bucket you want to upload your backups to. If you are not uploading to S3 you can comment this line out as shown in the example below.
```js
gitlab_rails['backup_upload_connection'] = {
  'provider' => 'AWS',
  'region' => 'eu-west-1',
  'aws_access_key_id' => 'AKIAKIAKI',
  'aws_secret_access_key' => 'secret123'
  #'use_iam_profile' => 'true'
}
#gitlab_rails['backup_upload_remote_directory'] = 'my.s3.bucket'
```
**Use_IAM_Profile= true example**:
```js
gitlab_rails['backup_upload_connection'] = {
  'provider' => 'AWS',
  'region' => 'eu-west-1',
  'use_iam_profile' => 'true'
}
gitlab_rails['backup_upload_remote_directory'] = 'my.s3.bucket'
```

### Reconfigure GitLab for the changes to take effect

Reconfiguring GitLab should occur in the event that something in its configuration (/etc/gitlab/gitlab.rb) has changed

Run `sudo gitlab-ctl reconfigure` to apply your changes.

> FYI: When you run this command, Chef, the underlying configuration management application that powers Omnibus GitLab, makes sure that all things like directories, permissions, and services are in place and in the same shape that they were initially installed.
>  
>> It also restarts GitLab components where needed, if any of their configuration files have changed.

> >>If you manually edit any files in /var/opt/gitlab that are managed by Chef, running reconfigure reverts the changes and restarts the services that depend on those files.

### Storing configuration files


```
 The backup Rake task GitLab provides does not store your configuration files. The primary reason for this is that your database contains items including encrypted information for two-factor authentication and the CI/CD secure variables. Storing encrypted information in the same location as its key defeats the purpose of using encryption in the first place. For example, the secrets file contains your database encryption key. If you lose it, then the GitLab application will not be able to decrypt any encrypted values in the database.
```

You should back up the configuration directory. At the very minimum, you must back up:

Linux package
Self-compiled
Docker
GitLab Helm chart
/etc/gitlab/gitlab-secrets.json
/etc/gitlab/gitlab.rb
For more information, see Backup and restore Linux package (Omnibus) configuration.

You may also want to back up any TLS keys and certificates (/etc/gitlab/ssl, /etc/gitlab/trusted-certs), and your SSH host keys to avoid man-in-the-middle attack warnings if you have to perform a full machine restore.