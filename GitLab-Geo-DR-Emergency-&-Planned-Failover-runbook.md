## Overview
Click [:hotel:](https://gitlab.test.com//documents/-/wikis/AWS/Gitlab-Documentation-Wiki "GitLab Wiki Home") to return to GitLab Home.


The steps below are to used in a planned failover scenario.

Server List
|Server Name | Sites | Physical Location |
|------------|---------|-------------------|
|ssv-e-gitp-i-1 | PRD - Primary | AWS East |
|ssv-w-gitp-i-1 | PRD - Secondary | AWS West |
|ssv-e-gitd-i-1 | TST - Primary | AWS East |
|ssv-w-gitd-i-1 | TST - Secondary |	AWS West |

❗ (Add steps on how to check what the current primary and secondary is)

<details>
  <Summary>‼️GitLab Geo emergency DR Failover runbook:</Summary>
> ❗ If possible, stop services on current primary. 
>> If not, cut off access to current primary however possible.

ℹ️ On the secondary (ssv-w-gitp-i-1 for testing use ssv-w-gitd-i-1) run:

✅ Step 1. run cmd on **Secondary** site

```bat
gitlab-ctl geo promote 
```

✅ Step 2. Update the DNS of the former primary site to point to the new primary site
> :one: Login into [Harness](https://test.harness.io/auth/#/signin?action=signout)  
> :two: Use the [Modify Infobox CNAME Record workflow](https://test.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=%2Fharness&branch=master&storeType=REMOTE) workflow in harness to update the DNS for GitLAb  
> :three: Click on Deploy and fill out the workflow variables (see example)
>> name = name of the alias/site you want to use in the west  
>> canonical = the name of the alias you are attaching to  
>> **Instructional gif pending**  

>>> Example: ![Harness GitLab DNS-Cname-Update-Api workflow ](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/Gitlabdns_cname_alliasupdate.gif)

✅ Step 3. Verify you can connect to the newly-promoted primary site using the URL used previously for the primary GitLab site.
> :a: If successful, the GitLab primary site https://gitlab.test.com/ is now accessible in the west .

✅ Step 4. Configure the replacement secondary site and add it to Geo

</details>

## GitLab Planned Failover runbook:

❗ On Primary site:  
> :warning: Allow replication to finish if possible  
>> :one:. Geo Sites - make sure secondary is 100% replicated, 0% failures   
>> :two:. Geo Sites - make sure secondary is 100% verified, 0% failures
> See example:
 ![Replication status](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/geosite_status.gif)

✅ Step 1. `Enable Maintenance` mode on the **primary** site
![Enable Maintenance mode](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_maintenance_mode.gif)

✅ Step 2. On the left sidebar, select **Monitoring > Background Jobs**.  
✅ Step 3. On the Sidekiq dashboard, select **Cron**.  
✅ Step 4. Select `Disable All` to disable non-Geo periodic background jobs.  
✅ Step 5. Select `Enable` `geo_sidekiq_cron_config_worker` cron job.  
> ℹ️ This job re-enables several other cron jobs that are essential for planned failover to complete successfully.
> See example:
![enable geo_sidekiq_cron](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/Enable_sidekiq_cron.gif)

✅ Step 6. `Geo Sites` - make sure secondary is `100% replicated`, 0% failures  
✅ Step 7. `Geo Sites` - make sure secondary is `100% verified`, 0% failures  

> See example:
 ![For step 6 & 7](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/geosite_status.gif)

### Secondary fail over to Primary (promote to Primary)

|Server Name | Sites | Physical Location |
|------------|---------|-------------------|
|ssv-w-gitp-i-1 | PRD - Secondary | AWS West |
|ssv-w-gitd-i-1 | TST - Secondary |	AWS West |

❗If an outage on the primary site happens, you should do everything possible to avoid a split-brain situation where writes can occur in two different GitLab instances, complicating recovery efforts. So to prepare for the failover, we must disable the primary site.

ℹ️ On the Sidekiq dashboard, select Queues, and wait for all the geo queues to drop to 0 queued and 0 running jobs.
>ℹ️ Background job que should = 0. If there are jobs qued, wait for the jobs to complete.
![Check Background jobs](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_admin_background_jobque.gif)

On the secondary site:
On the left sidebar, select Search or go to.  
> :one: Select Admin Area.  
> :two: On the left sidebar, select Geo > Sites.  
ℹ️ Replicated objects (shown in green) should be close to 100%, and there should be no failures (shown in red).
>> If a large proportion of objects aren’t yet replicated (shown in gray), consider giving the site more time to complete

✅ Step 1. SSH into the **former primary** site to stop and disable GitLab:

> :a: run cmd on the **former primary** site

```bat
sudo gitlab-ctl stop
```

✅ Step 2. Prevent GitLab from starting up again if the server unexpectedly reboots:

> :b: run cmd on the **former primary** site

```bat
sudo systemctl disable gitlab-runsvdir
```

ℹ️ ***Run the following commands on the secondary site***:

✅ Step 3. run cmd on **Secondary** site

```bat
gitlab-rake geo:status
```  

### Integrity checks

:information_source:️ Run an [integrity](https://docs.gitlab.com/ee/administration/raketasks/check.html) check on the secondary site to verify the integrity of CI artifacts, LFS objects, and uploads in file storage.

✅ Step 4. run cmd on **Secondary** site

```bat
gitlab-rake gitlab:git:fsck
```
> :information_source:️ Your results should be no errors

✅ Step 5. run cmd on **Secondary** site

```bat
gitlab-rake gitlab:artifacts:check
```
> your results should have 0 failures 
![artifacts:check](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_artifacts_check.jpg)

✅ Step 6. run cmd on **Secondary** site

```bat
gitlab-rake gitlab:lfs:check  
```
> your results should come back as done:
![lfs:check](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlabrake_gitlab_lfs_check.jpg)

✅ Step 7. run cmd on **Secondary** site

```bat
gitlab-rake gitlab:uploads:check 
```
> your results should come back as done:
![uploads:check](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_uploads_check.jpg)

✅ Step 8. run cmd on **Secondary** site

```bat
gitlab-ctl promotion-preflight-checks
```

✅ Step 9. answer `y` to question `Did you perform all manual preflight checks (y/N)?`
> ![preflight_checks_pt1](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_preflight_checks_confirmation_pt1.jpg)

✅ Step 10. answer `y` to question Is primary down (N/y)? Make sure your primary is down
> ![preflight_checks_pt2](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_preflight_checks_confirmation_pt2.jpg)

✅ Step 11. run cmd on **Secondary** site

:warning:(add steps to clarify how to run sha256sum and what to do if the results are not exact)

```bat
sudo sha256sum /etc/ssh/ssh_host* /etc/gitlab/gitlab-secrets.json
```
> :information_source:️ Compare data against former primary, the data should match.

✅ Step 12. UPDATE The Puppet Hiera file
> :a: Steps to update the Hiera file for the new primary site Hiera file can be found here:
[Update Hiera for the primary](https://gitlab.test.com//documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#configuring-the-primary-site)

> :b: Steps to update the Hiera file for the former primary / new secondary site can be found here:
[Update Hiera for the former primary/secondary](https://gitlab.test.com//documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#former-primary-puppet-example)
#### Promote secondary site to primary

✅ Step 13. run cmd on **Secondary** site

```bat
sudo gitlab-ctl geo promote  
```
> :warning: You will see a warning to confirm if you want to promote the secondary to a primary site. type `y`![promote secondary warning](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/promote_to_primary.jpg)

✅ Step 14. Update the DNS of the former primary site to point to the new primary site
> :one: Login into [Harness](https://test.harness.io/auth/#/signin?action=signout)  
> :two: Use the [GitLab DNS-Cname Update](https://test.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=%2Fharness&branch=master&storeType=REMOTE) workflow in harness to update the DNS for GitLAb  
> :three: Click on Run and fill out the workflow variables (see example)
>> name = name of the alias/site you want to use in the west  
>> canonical = the name of the alias you are attaching to  
>> VerifyGetMethod = `true`  
>> VerifyDeleteMethod = `false`  
>> VerifyPutMethod = `true`
>>> Example: ![Modify Infobox CNAME record](add new gif)

✅ Step 15. Verify you can connect to the newly-promoted primary site using the URL used previously for the primary GitLab site.
> :a: If successful, the GitLab primary site https://gitlab.test.com/ (or if testing it would be https://gitlab-dev.test.com) is now accessible in the west. 
---

✅ Step 16. Disable maintenance mode on the new primary (add steps)

> ℹ️ Promoting a secondary site to primary site using the process above does not enable Geo on the new primary site.
>>To bring a new secondary site online, follow the Primary failover to Secondary site checklist.
---
### Configure the former primary site to be a secondary site
 
ℹ️ Run the commands below on the former Primary site, to Configure the former primary site to be a secondary site.net
|Server Name | Sites | Physical Location |
|------------|---------|-------------------|
|ssv-e-gitp-i-1 | PRD - Primary | AWS East |
|ssv-e-gitd-i-1 | TST - Primary | AWS East |

✅ Step 1. Disable maintenance mode on former primary (add steps)

✅ Step 2. run cmd on **former primary site**

```bat
systemctl start gitlab-runsvdir.service
```
✅ Step 3. run cmd on **former primary site**

```bat
gitlab-ctl start
```

 !**(add steps)**

✅ Step 4. Remove the secondary and the Primary Geo site from the **former primary** UI/console (add steps)
> DEV/test env link = https://gitlab-dev-east.test.com/admin/geo/sites  
>>PRD env link = https://gitlab-east.test.com/admin/geo/sites

✅ Step 5. run cmd on **former primary site**

```bat
gitlab-ctl stop sidekiq
```

✅ Step 6. Check new primary and former primary if `/etc/gitlab/gitlab-cluster.json` exists, delete it. (add steps)

```bat
cd /etc/gitlab
```
Then run
```bat
rm -rf gitlab-cluster.json
```

✅ Step 7. run cmd on **former primary site**

```bat
gitlab-ctl stop geo-logcursor
 ```

✅ Step 8. run cmd on **former primary site**

```bat
mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories-bak 
```

✅ Step 9. run cmd on **former primary site**

```bat
mkdir -p /var/opt/gitlab/git-data/repositories
```

✅ Step 10. run cmd on **former primary site**

```bat
chown git:git /var/opt/gitlab/git-data/repositories 
```
✅ Step 11. Update the UI - add the secondary site in the ui(add steps)
 !**(Add steps)**

✅ Step 12. run cmd on **former primary site**

```bat
gitlab-ctl reconfigure
```

✅ Step 13. run cmd on **former primary site**

```bat
gitlab-rake db:migrate:geo
```
 ! **You should see the following results(add image)

✅ Step 14. run cmd on **former primary site**

```bat
gitlab-ctl start
```

### Geo Setup Post-check cmds

ℹ️ Run on both primary and secondary

✅ Step 1. run cmd on **Primary** and **Secondary** site

```bat
gitlab-rake gitlab:check
```

✅ Step 2. run cmd on **Primary** and **Secondary** site

```bat
gitlab-rake gitlab:geo:check
```

✅ Step 3. run cmd on **Primary** and **Secondary** site

```bat
gitlab-rake gitlab:env:info
 ```

✅ Step 3. **Check** the **replication** and **health** status for the gitlab Geo sites, make sure the **primary** and **secondary** is reporting **healthy**.  
ℹ️ **Add steps on what should be expected**

ℹ️ Run on secondary only  
✅ Step 4. run cmd on **Secondary** site

```bat
gitlab-rake geo:status  
 ```

## Setup Geo former Primary (new secondary) for replication

### Configure the secondary server

For more details on how to [Configure the secondary server](https://gitlab.test.com//documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#configure-the-secondary-server) follow the link.

> ℹ️ Run the following commands on the secondary/former primary site
:exclamation: (Add steps on how to validate what the current primary and secondary is)

✅ Step 1. SSH into the former primary site that has fallen behind.

✅ Step 2. Remove /etc/gitlab/gitlab-cluster.json if it exists.

✅ Step 3. run cmd on **former primary site**

```bat
gitlab-ctl start
```

✅ Step 4. run cmd on **former primary site**

```bat
gitlab-ctl stop puma
```

✅ Step 5. run cmd on **former primary site**

```bat
gitlab-ctl stop sidekiq
```

✅ Step 6. Check TCP connectivity to the primary site PostgreSQL server: run cmd on **former primary site**
> ℹ️ change the IP to the corresponding primary site IP
>> The results should be succeeded (add pic)

```bat
gitlab-rake gitlab:tcp_check[10.198.2.81,5432]
```

:exclamation: (Add steps on what the expected results should be)

✅ Step 7. delete the .pgpass file

```bat
rm -rf /var/opt/gitlab/postgresql/.pgpass
```

✅ Step 8. Test that the `gitlab-psql` user can connect to the primary site data base
> ℹ️ Change the IP to the corresponding primary site IP
>> The results should be succeeded (add pic)

```bat
sudo    -u gitlab-psql /opt/gitlab/embedded/bin/psql    --list    -U gitlab_replicator    -d "dbname=gitlabhq_production sslmode=verify-full"    -W    -h 10.198.2.81
```

>> DEV = password Ge@02022
>>> PRD = Ge0db2022Rep!

✅ Step 9. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl reconfigure
```

✅ Step 10. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl restart postgresql
```

✅ Step 11. Execute the following command to back up and restore the database, and **begin the replication** on the former primary / new secondary.
> ℹ️ Change the host IP to the corresponding primary site IP
>> Change the slot name to the corresponding Secondary site name
>> The results should be succeeded

:warning:**(add pic)**

```bat
gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force
```

>> password Ge@02022
>>> PRD = Ge0db2022Rep!
>>>> Type in `replicate`
![replication](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/replicate_message.jpg)

✅ Step 12. If prompted input the password for the replication

👍 A successful replication will show the results seen below
![Successful Geo replication](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg)

:warning: (add steps on validating the status geo on the secondary) if tracking db error pulls up follow steps below (add image of error)

### Tracking db error complete the following steps to reset the Geo secondary replication

✅ Step 13. Stop Sidekiq. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl stop Sidekiq
```

✅ Step 14. Stop Geo LogCursor. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl stop Geo-LogCursor
```

> :information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:
>> :a: run cmd

```bat
gitlab-ctl tail sidekiq
```

✅ Step 15. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl stop
```

✅ Step 16. Rename repository storage folders and create new ones. If you are not concerned about possible orphaned directories and files, you can skip this step.

```bat
mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories.old
```

```bat
mkdir -p /var/opt/gitlab/git-data/repositories
chown git:git /var/opt/gitlab/git-data/repositories
```

```bat
mv /var/opt/gitlab/gitlab-rails/shared /var/opt/gitlab/gitlab-rails/shared.old
```

```bat
mkdir -p /var/opt/gitlab/gitlab-rails/shared
```

```bat
mv /var/opt/gitlab/gitlab-rails/uploads /var/opt/gitlab/gitlab-rails/uploads.old
```

```bat
mkdir -p /var/opt/gitlab/gitlab-rails/uploads
```

✅ Step 17. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl start geo-postgresql
```

✅ Step 18. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl start postgresql
```

✅ Step 19. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl reconfigure
```

✅ Step 20. run cmd on **former primary / new secondary site**

```bat
gitlab-rake db:drop:geo DISABLE_DATABASE_ENVIRONMENT_CHECK=1
```

✅ Step 21. run cmd on **former primary / new secondary site**

```bat
gitlab-ctl reconfigure
```

✅ Step 22. run cmd on **former primary / new secondary site**

```bat
gitlab-rake db:migrate:geo
```

✅ Step 23. delete the .pgpass file

```bat
rm -rf /var/opt/gitlab/postgresql/.pgpass
```

✅ Step 24. run cmd on **former primary / new secondary site**

```bat
gitlab-rake gitlab:geo:check
```

✅ Step 25. run cmd on **former primary / new secondary site**

```bat
gitlab-rake geo:status
```

✅ Step 26. Execute the following command to back up and restore the database, and **begin the replication** on the former primary / new secondary.
> ℹ️ Change the host IP to the corresponding primary site IP
>> Change the database slot name to the corresponding Secondary site name
>> The results should be succeeded
:warning:**(add pic)**

```bat
gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force
```

>> password Ge@02022
>>> PRD = Ge0db2022Rep!
>>>> Type in `replicate`
![replication](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/replicate_message.jpg)

✅ Step 27. If prompted input the password for the replication

👍 A successful replication will show the results seen below
![Successful Geo replication](https://gitlab.test.com//documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg)

> :information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:
>> :a: run cmd

```bat
gitlab-ctl tail sidekiq
```

✅ Step 28. run cmd on **former primary / new secondary site**

```bat
gitlab-rake geo:status
```

✅ Step 29. run cmd on **former primary / secondary site**

```bat
gitlab-ctl start
```

Your Secondary should now be healthy and replicating. Give the status a few minutes to update in the Geo console.