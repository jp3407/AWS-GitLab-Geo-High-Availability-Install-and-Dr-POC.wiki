#
## Overview
The following steps will guide you through the process of updating the version for GitLab.

:warning: Due to background migrations, plan to pause before starting any further upgrades. All migrations must finish running before the next upgrade.

### How to access GitLab Background Migrations
:one:  Select GitLab Admin mode.

![GitLab Admin mode](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/171a9c388920864c449132bc6e39b54a17a844fa/images/RED%20How%20to%20access%20admin%20in%20the%20console.gif)

:two: Select GitLab Background Migrations

ℹ️ The following ques should = 0:
>- Queued

  and

>- Finalizing

![GitLab Background Migrations](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20how%20to%20access%20background%20job%20migration.gif)

---
### Pre-upgrade and post-upgrade check list
❗ Immediately before and after the upgrade, perform the pre-upgrade and post-upgrade checks to ensure the major components of GitLab are working:

ℹ️ sudo is not necessary if you are logged in as root

---
✅ Step 1, Check GitLab configuration

> ℹ️ The gitlab:check Rake task runs the following Rake tasks:
>- gitlab:gitlab_shell:check
>- gitlab:gitaly:check
>- gitlab:sidekiq:check
>- gitlab:incoming_email:check
>-, gitlab:ldap:check
>- gitlab:app:check

>> It checks that each component was set up according to the installation guide and suggest fixes for issues found. 
>>> This command must be run from your application server and doesn’t work correctly on component servers like Gitaly.

```nginx
sudo gitlab-rake gitlab:check
```
  
```nginx
sudo gitlab-rake gitlab:check SANITIZE=true
```

```nginx
sudo gitlab-rake gitlab:doctor:secrets
```

```nginx
sudo gitlab-rake gitlab:artifacts:check
```

```nginx
sudo gitlab-rake gitlab:lfs:check
```

```nginx
sudo gitlab-rake gitlab:uploads:check
```

---

✅ Step 2, Confirm that encrypted database values can be decrypted:
```nginx
sudo gitlab-rake gitlab:doctor:secrets
```
✅ Step 3, In GitLab UI, check that:
>- ☑Users can sign in.
>- ☑The project list is visible.
>- ☑Project issues and merge requests are accessible.
>- ☑Users can clone repositories from GitLab.
>- ☑Users can push commits to GitLab.
---
✅ Step 4, For GitLab CI/CD, check that:
>- ☑Runners pick up jobs.
![GitLab Runner que](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20How%20to%20access%20gitlab%20runners.gif)
---
ℹ Reference step 1 under (upgrade check list) on how to put GitLab in admin mode

✅ Step 5, For Geo, run the relevant checks on the primary and each secondary:
```nginx
  sudo gitlab-rake gitlab:geo:check
```
:warning: If in any case something goes wrong, see how to [troubleshoot]().

---
### Upgrade Check list
✅ Step 1, Complete the GitLab pre-upgrade check list.  
✅ Step 2, Check the background Jobs to verify there are no jobs in que.  
✅ Step 3, Disable Cron jobs.  
✅ Step 4, Put GitLab in maintenance mode.  
✅ Step 5, Stop GitLab ctl services.  
✅ Step 6, Update the Puppet Hiera file with the new GitLab version.  
✅ Step 7, Run Puppet on the GitLab server.  
✅ Step 8, Confirm the new version of GitLab is installed.  
✅ Step 9, Take the GitLab out of maintenance mode.  
✅ Step 10, Complete the GitLab post-upgrade check list.  

---
### ✅ Step 2, Check GitLab background jobs
>- :one: Check the background Jobs to verify there are no jobs in que

ℹ️ Background job que should = 0. If there are jobs qued, wait for the jobs to complete.
![Check Background jobs](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20how%20to%20access%20background%20jobs%20que.gif)

### ✅ Step 3, Disable Cron jobs
>- :one: Verify Gitlab internal cron jobs are disabled
![Disable GitLab internal cron jobs](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20background%20jobs%20_%20enable%20cron%20job.gif)

### ✅ Step 4, Put GitLab in maintenance mode
>- :one: Select GitLab Admin mode.

![GitLab Admin mode](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20How%20to%20access%20admin%20in%20the%20console.gif)

>- :two: Check the background Jobs to verify there are no jobs in que

ℹ️ Background job que should = 0. If there are jobs qued, wait for the jobs to complete.

![Check Background jobs](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED%20how%20to%20access%20background%20jobs%20que.gif)

>- :three: Enable GitLab in maintenance mode.
  
![GitLab Admin mode](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/RED_enable%20maintenance%20mode.gif)

### ✅ Step 5, Stop GitLab ctl services.

```nginx
sudo gitlab-ctl stop puma
```
  
```nginx
sudo gitlab-ctl stop sidekiq
```

### ✅ Step 6, Update the GitLab Puppet Hiera file

>- :one: Change the GitLab version number.  
![GitLab Puppet Hiera syntax example.](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/blob/f45a33df1f4a3a6742be095af4c5b95cfa80979e/images/gitlab_upgrade_hiera.png)

```
gitlab::package_ensure: 15.11.6-%{hiera('gitlab::manage_upstream_edition')}.0.amazon2
```

### ✅ Step 7, Run Puppet on the GitLab server
ℹ Use Puppet to push out the upgrade install.

>:one: SSH into the GitLab server you are upgrading and run
>> `Puppet agent -t`

  >:two: Once the Puppet run completes and has no errors run:
  >> `gitlab-ctl reconfigure`

:three: Re-verify GitLab using the post-upgrade check list

### ✅ Step 8, Confirm the new version of GitLab is installed.

```nginx
sudo gitlab-ctl start puma
```
  
```nginx
sudo gitlab-ctl start sidekiq
```

```nginx
sudo gitlab-ctl status
```

```nginx
sudo gitlab-rake gitlab:env:info
```

✅ Step 9, Take the GitLab out of maintenance mode.  
✅ Step 10, Complete the GitLab post-upgrade check list.