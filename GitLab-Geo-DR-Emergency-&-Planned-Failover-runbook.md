<html>
<body>
<!--StartFragment--><h2></h2>
<h2>Overview</h2>
<p>The steps below are to used in a planned failover scenario.</p>
<p>Server List</p>

Server Name | Sites | Physical Location
-- | -- | --
ssv-e-gitp-i-1 | PRD - Primary | AWS East
ssv-w-gitp-i-1 | PRD - Secondary | AWS West
ssv-e-gitd-i-1 | TST - Primary | AWS East
ssv-w-gitd-i-1 | TST - Secondary | AWS West


<p>✅ Step 1. Disable maintenance mode on former primary (add steps)</p>
<p>✅ Step 2. run cmd on <strong>former primary site</strong></p>
<pre><code>systemctl start gitlab-runsvdir.service

</code></pre>
<p>✅ Step 3. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl start

</code></pre>
<p>!<strong>(add steps)</strong></p>
<p>✅ Step 4. Remove the secondary and the Primary Geo site from the <strong>former primary</strong> UI/console (add steps)</p>
<blockquote>
<p>DEV/test env link = <a href="https://gitlab-dev-east.putnam.com/admin/geo/sites">https://gitlab-dev-east.putnam.com/admin/geo/sites</a></p>
<blockquote>
<p>PRD env link = <a href="https://gitlab-east.putnam.com/admin/geo/sites">https://gitlab-east.putnam.com/admin/geo/sites</a></p>
</blockquote>
</blockquote>
<p>✅ Step 5. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl stop sidekiq

</code></pre>
<p>✅ Step 6. Check new primary and former primary if <code>/etc/gitlab/gitlab-cluster.json</code> exists, delete it. (add steps)</p>
<pre><code>cd /etc/gitlab

</code></pre>
<p>Then run</p>
<pre><code>rm -rf gitlab-cluster.json

</code></pre>
<p>✅ Step 7. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl stop geo-logcursor

</code></pre>
<p>✅ Step 8. run cmd on <strong>former primary site</strong></p>
<pre><code>mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories-bak

</code></pre>
<p>✅ Step 9. run cmd on <strong>former primary site</strong></p>
<pre><code>mkdir -p /var/opt/gitlab/git-data/repositories

</code></pre>
<p>✅ Step 10. run cmd on <strong>former primary site</strong></p>
<pre><code>chown git:git /var/opt/gitlab/git-data/repositories

</code></pre>
<p>✅ Step 11. Update the UI - add the secondary site in the ui(add steps)
!<strong>(Add steps)</strong></p>
<p>✅ Step 12. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl reconfigure

</code></pre>
<p>✅ Step 13. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-rake db:migrate:geo

</code></pre>
<p>! **You should see the following results(add image)</p>
<p>✅ Step 14. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl start

</code></pre>
<h3>Geo Setup Post-check cmds</h3>
<p>ℹ️ Run on both primary and secondary</p>
<p>✅ Step 1. run cmd on <strong>Primary</strong> and <strong>Secondary</strong> site</p>
<pre><code>gitlab-rake gitlab:check

</code></pre>
<p>✅ Step 2. run cmd on <strong>Primary</strong> and <strong>Secondary</strong> site</p>
<pre><code>gitlab-rake gitlab:geo:check

</code></pre>
<p>✅ Step 3. run cmd on <strong>Primary</strong> and <strong>Secondary</strong> site</p>
<pre><code>gitlab-rake gitlab:env:info

</code></pre>
<p>✅ Step 3. <strong>Check</strong> the <strong>replication</strong> and <strong>health</strong> status for the gitlab Geo sites, make sure the <strong>primary</strong> and <strong>secondary</strong> is reporting <strong>healthy</strong>.</p>
<p>ℹ️ <strong>Add steps on what should be expected</strong></p>
<p>ℹ️ Run on secondary only</p>
<p>✅ Step 4. run cmd on <strong>Secondary</strong> site</p>
<pre><code>gitlab-rake geo:status

</code></pre>
<h2>Setup Geo former Primary (new secondary) for replication</h2>
<h3>Configure the secondary server</h3>
<p>For more details on how to <a href="https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#configure-the-secondary-server">Configure the secondary server</a> follow the link.</p>
<blockquote>
<p>ℹ️ Run the following commands on the secondary/former primary site
:exclamation: (Add steps on how to validate what the current primary and secondary is)</p>
</blockquote>
<p>✅ Step 1. SSH into the former primary site that has fallen behind.</p>
<p>✅ Step 2. Remove /etc/gitlab/gitlab-cluster.json if it exists.</p>
<p>✅ Step 3. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl start

</code></pre>
<p>✅ Step 4. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl stop puma

</code></pre>
<p>✅ Step 5. run cmd on <strong>former primary site</strong></p>
<pre><code>gitlab-ctl stop sidekiq

</code></pre>
<p>✅ Step 6. Check TCP connectivity to the primary site PostgreSQL server: run cmd on <strong>former primary site</strong></p>
<blockquote>
<p>ℹ️ change the IP to the corresponding primary site IP</p>
<blockquote>
<p>The results should be succeeded (add pic)</p>
</blockquote>
</blockquote>
<pre><code>gitlab-rake gitlab:tcp_check[10.198.2.81,5432]

</code></pre>
<p>:exclamation: (Add steps on what the expected results should be)</p>
<p>✅ Step 7. delete the .pgpass file</p>
<pre><code>rm -rf /var/opt/gitlab/postgresql/.pgpass

</code></pre>
<p>✅ Step 8. Test that the <code>gitlab-psql</code> user can connect to the primary site data base</p>
<blockquote>
<p>ℹ️ Change the IP to the corresponding primary site IP</p>
<blockquote>
<p>The results should be succeeded (add pic)</p>
</blockquote>
</blockquote>
<pre><code>sudo    -u gitlab-psql /opt/gitlab/embedded/bin/psql    --list    -U gitlab_replicator    -d &quot;dbname=gitlabhq_production sslmode=verify-full&quot;    -W    -h 10.198.2.81

</code></pre>
<blockquote>
<p>DEV = password Ge@02022PRD = Ge0db2022Rep!</p>
</blockquote>
<p>✅ Step 9. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl reconfigure

</code></pre>
<p>✅ Step 10. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl restart postgresql

</code></pre>
<p>✅ Step 11. Execute the following command to back up and restore the database, and <strong>begin the replication</strong> on the former primary / new secondary.</p>
<blockquote>
<p>ℹ️ Change the host IP to the corresponding primary site IP</p>
<blockquote>
<p>Change the slot name to the corresponding Secondary site name
The results should be succeeded</p>
</blockquote>
</blockquote>
<p>:warning:<strong>(add pic)</strong></p>
<pre><code>gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force

</code></pre>
<blockquote>
<p>password Ge@02022PRD = Ge0db2022Rep!Type in replicate</p>
</blockquote>
<p>✅ Step 12. If prompted input the password for the replication</p>
<p>👍 A successful replication will show the results seen below</p>
<p>!<a href="https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg">https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg</a></p>
<p>:warning: (add steps on validating the status geo on the secondary) if tracking db error pulls up follow steps below (add image of error)</p>
<h3>Tracking db error complete the following steps to reset the Geo secondary replication</h3>
<p>✅ Step 13. Stop Sidekiq. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl stop Sidekiq

</code></pre>
<p>✅ Step 14. Stop Geo LogCursor. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl stop Geo-LogCursor

</code></pre>
<blockquote>
<p>:information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:</p>
<blockquote>
<p>:a: run cmd</p>
</blockquote>
</blockquote>
<pre><code>gitlab-ctl tail sidekiq

</code></pre>
<p>✅ Step 15. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl stop

</code></pre>
<p>✅ Step 16. Rename repository storage folders and create new ones. If you are not concerned about possible orphaned directories and files, you can skip this step.</p>
<pre><code>mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories.old

</code></pre>
<pre><code>mkdir -p /var/opt/gitlab/git-data/repositories
chown git:git /var/opt/gitlab/git-data/repositories

</code></pre>
<pre><code>mv /var/opt/gitlab/gitlab-rails/shared /var/opt/gitlab/gitlab-rails/shared.old

</code></pre>
<pre><code>mkdir -p /var/opt/gitlab/gitlab-rails/shared

</code></pre>
<pre><code>mv /var/opt/gitlab/gitlab-rails/uploads /var/opt/gitlab/gitlab-rails/uploads.old

</code></pre>
<pre><code>mkdir -p /var/opt/gitlab/gitlab-rails/uploads

</code></pre>
<p>✅ Step 17. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl start geo-postgresql

</code></pre>
<p>✅ Step 18. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl start postgresql

</code></pre>
<p>✅ Step 19. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl reconfigure

</code></pre>
<p>✅ Step 20. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-rake db:drop:geo DISABLE_DATABASE_ENVIRONMENT_CHECK=1

</code></pre>
<p>✅ Step 21. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-ctl reconfigure

</code></pre>
<p>✅ Step 22. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-rake db:migrate:geo

</code></pre>
<p>✅ Step 23. delete the .pgpass file</p>
<pre><code>rm -rf /var/opt/gitlab/postgresql/.pgpass

</code></pre>
<p>✅ Step 24. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-rake gitlab:geo:check

</code></pre>
<p>✅ Step 25. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-rake geo:status

</code></pre>
<p>✅ Step 26. Execute the following command to back up and restore the database, and <strong>begin the replication</strong> on the former primary / new secondary.</p>
<blockquote>
<p>ℹ️ Change the host IP to the corresponding primary site IP</p>
<blockquote>
<p>Change the database slot name to the corresponding Secondary site name
The results should be succeeded
:warning:(add pic)</p>
</blockquote>
</blockquote>
<pre><code>gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force

</code></pre>
<blockquote>
<p>password Ge@02022PRD = Ge0db2022Rep!Type in replicate</p>
</blockquote>
<p>✅ Step 27. If prompted input the password for the replication</p>
<p>👍 A successful replication will show the results seen below</p>
<p>!<a href="https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg">https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg</a></p>
<blockquote>
<p>:information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:</p>
<blockquote>
<p>:a: run cmd</p>
</blockquote>
</blockquote>
<pre><code>gitlab-ctl tail sidekiq

</code></pre>
<p>✅ Step 28. run cmd on <strong>former primary / new secondary site</strong></p>
<pre><code>gitlab-rake geo:status

</code></pre>
<p>✅ Step 29. run cmd on <strong>former primary / secondary site</strong></p>
<pre><code>gitlab-ctl start

</code></pre>
<p>Your Secondary should now be healthy and replicating. Give the status a few minutes to update in the Geo console.</p>
<!-- notionvc: 19870ee4-9ed4-408a-b78c-2145e165e95c --><!--EndFragment-->
</body>
</html>## 

## Overview

The steps below are to used in a planned failover scenario.

Server List

| Server Name | Sites | Physical Location |
| --- | --- | --- |
| ssv-e-gitp-i-1 | PRD - Primary | AWS East |
| ssv-w-gitp-i-1 | PRD - Secondary | AWS West |
| ssv-e-gitd-i-1 | TST - Primary | AWS East |
| ssv-w-gitd-i-1 | TST - Secondary | AWS West |

❗ (Add steps on how to check what the current primary and secondary is)

<details>
<Summary>‼️GitLab Geo emergency DR Failover runbook:</Summary>

> ❗ If possible, stop services on current primary.
> 
> 
> > If not, cut off access to current primary however possible.
> > 

ℹ️ On the secondary (ssv-w-gitp-i-1 for testing use ssv-w-gitd-i-1) run:

✅ Step 1. run cmd on **Secondary** site

```
gitlab-ctl geo promote

```

✅ Step 2. Update the DNS of the former primary site to point to the new primary site

> :one: Login into Harness
> 
> 
> :two: Use the [[Modify Infobox CNAME Record workflow](https://putnam.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=unixeng%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=unixeng%2Fharness&branch=master&storeType=REMOTE)](https://putnam.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=unixeng%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=unixeng%2Fharness&branch=master&storeType=REMOTE) workflow in harness to update the DNS for GitLAb
> 
> :three: Click on Deploy and fill out the workflow variables (see example)
> 
> > name = name of the alias/site you want to use in the west
> > 
> > 
> > canonical = the name of the alias you are attaching to
> > 
> > **Instructional gif pending**
> > 

> Example:
> 

✅ Step 3. Verify you can connect to the newly-promoted primary site using the URL used previously for the primary GitLab site.

> :a: If successful, the GitLab primary site https://gitlab.putnaminv.com/ is now accessible in the west .
> 

✅ Step 4. Configure the replacement secondary site and add it to Geo

</details>

## GitLab Planned Failover runbook:

❗ On Primary site:

> :warning: Allow replication to finish if possible
> 
> 
> > :one:. Geo Sites - make sure secondary is 100% replicated, 0% failures
> > 
> > 
> > !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/geosite_status.gif
> > 

✅ Step 1.

```
Enable Maintenance
```

mode on the

**primary**

site

!https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_maintenance_mode.gif

✅ Step 2. On the left sidebar, select **Monitoring > Background Jobs**.

✅ Step 3. On the Sidekiq dashboard, select **Cron**.

✅ Step 4. Select `Disable All` to disable non-Geo periodic background jobs.

✅ Step 5. Select `Enable` `geo_sidekiq_cron_config_worker` cron job.

> ℹ️ This job re-enables several other cron jobs that are essential for planned failover to complete successfully.
See example:
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/Enable_sidekiq_cron.gif
> 

✅ Step 6. `Geo Sites` - make sure secondary is `100% replicated`, 0% failures

✅ Step 7. `Geo Sites` - make sure secondary is `100% verified`, 0% failures

> See example:
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/geosite_status.gif
> 

### Secondary fail over to Primary (promote to Primary)

| Server Name | Sites | Physical Location |
| --- | --- | --- |
| ssv-w-gitp-i-1 | PRD - Secondary | AWS West |
| ssv-w-gitd-i-1 | TST - Secondary | AWS West |

❗If an outage on the primary site happens, you should do everything possible to avoid a split-brain situation where writes can occur in two different GitLab instances, complicating recovery efforts. So to prepare for the failover, we must disable the primary site.

ℹ️ On the Sidekiq dashboard, select Queues, and wait for all the geo queues to drop to 0 queued and 0 running jobs.

> ℹ️ Background job que should = 0. If there are jobs qued, wait for the jobs to complete.
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_admin_background_jobque.gif
> 

On the secondary site:
On the left sidebar, select Search or go to.

> :one: Select Admin Area.
> 
> 
> :two: On the left sidebar, select Geo > Sites.
> 
> ℹ️ Replicated objects (shown in green) should be close to 100%, and there should be no failures (shown in red).
> 
> > If a large proportion of objects aren’t yet replicated (shown in gray), consider giving the site more time to complete
> > 

✅ Step 1. SSH into the **former primary** site to stop and disable GitLab:

> :a: run cmd on the former primary site
> 

```
sudo gitlab-ctl stop

```

✅ Step 2. Prevent GitLab from starting up again if the server unexpectedly reboots:

> :b: run cmd on the former primary site
> 

```
sudo systemctl disable gitlab-runsvdir

```

ℹ️ ***Run the following commands on the secondary site***:

✅ Step 3. run cmd on **Secondary** site

```
gitlab-rake geo:status

```

### Integrity checks

:information_source:️ Run an [[integrity](https://docs.gitlab.com/ee/administration/raketasks/check.html)](https://docs.gitlab.com/ee/administration/raketasks/check.html) check on the secondary site to verify the integrity of CI artifacts, LFS objects, and uploads in file storage.

✅ Step 4. run cmd on **Secondary** site

```
gitlab-rake gitlab:git:fsck

```

> :information_source:️ Your results should be no errors
> 

✅ Step 5. run cmd on **Secondary** site

```
gitlab-rake gitlab:artifacts:check

```

> your results should have 0 failures
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_artifacts_check.jpg
> 

✅ Step 6. run cmd on **Secondary** site

```
gitlab-rake gitlab:lfs:check

```

> your results should come back as done:
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlabrake_gitlab_lfs_check.jpg
> 

✅ Step 7. run cmd on **Secondary** site

```
gitlab-rake gitlab:uploads:check

```

> your results should come back as done:
> 
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_uploads_check.jpg
> 

✅ Step 8. run cmd on **Secondary** site

```
gitlab-ctl promotion-preflight-checks

```

✅ Step 9. answer `y` to question `Did you perform all manual preflight checks (y/N)?`

> 
> 

✅ Step 10. answer `y` to question Is primary down (N/y)? Make sure your primary is down

> 
> 

✅ Step 11. run cmd on **Secondary** site

:warning:(add steps to clarify how to run sha256sum and what to do if the results are not exact)

```
sudo sha256sum /etc/ssh/ssh_host* /etc/gitlab/gitlab-secrets.json

```

> :information_source:️ Compare data against former primary, the data should match.
> 

✅ Step 12. UPDATE The Puppet Hiera file

> :a: Steps to update the Hiera file for the new primary site Hiera file can be found here:
Update Hiera for the primary
> 

> :b: Steps to update the Hiera file for the former primary / new secondary site can be found here:
Update Hiera for the former primary/secondary
> 

### Promote secondary site to primary

✅ Step 13. run cmd on **Secondary** site

```
sudo gitlab-ctl geo promote

```

> :warning: You will see a warning to confirm if you want to promote the secondary to a primary site. type
> 
> 
> ```
> y
> ```
> 
> !https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/promote_to_primary.jpg
> 

✅ Step 14. Update the DNS of the former primary site to point to the new primary site

> :one: Login into Harness
> 
> 
> :two: Use the [[GitLab DNS-Cname Update](https://putnam.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=unixeng%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=unixeng%2Fharness&branch=master&storeType=REMOTE)](https://putnam.harness.io/ng/account/afg2tMGkRQOVwOe8t8FV1Q/cd/orgs/CloudEng/projects/Day_2_Operations/pipelines/ModifyInfoboxCnameRecord/executions?repoIdentifier=unixeng%2Fharness&connectorRef=account.Harness_SaaS_NextGen&repoName=unixeng%2Fharness&branch=master&storeType=REMOTE) workflow in harness to update the DNS for GitLAb
> 
> :three: Click on Run and fill out the workflow variables (see example)
> 
> > name = name of the alias/site you want to use in the west
> > 
> > 
> > canonical = the name of the alias you are attaching to
> > 
> > VerifyGetMethod = `true`
> > 
> > VerifyDeleteMethod = `false`
> > 
> > VerifyPutMethod = `true`
> > 
> > > Example: ![Modify Infobox CNAME record](add new gif)
> > > 

✅ Step 15. Verify you can connect to the newly-promoted primary site using the URL used previously for the primary GitLab site.

> :a: If successful, the GitLab primary site https://gitlab.putnaminv.com/ (or if testing it would be https://gitlab-dev.putnam.com/) is now accessible in the west.
> 

---

✅ Step 16. Disable maintenance mode on the new primary (add steps)

> ℹ️ Promoting a secondary site to primary site using the process above does not enable Geo on the new primary site.
> 
> 
> > To bring a new secondary site online, follow the Primary failover to Secondary site checklist.
> > 

---

### Configure the former primary site to be a secondary site

ℹ️ Run the commands below on the former Primary site, to Configure the former primary site to be a secondary [[site.net](http://site.net/)](http://site.net/)

| Server Name | Sites | Physical Location |
| --- | --- | --- |
| ssv-e-gitp-i-1 | PRD - Primary | AWS East |
| ssv-e-gitd-i-1 | TST - Primary | AWS East |

✅ Step 1. Disable maintenance mode on former primary (add steps)

✅ Step 2. run cmd on **former primary site**

```
systemctl start gitlab-runsvdir.service

```

✅ Step 3. run cmd on **former primary site**

```
gitlab-ctl start

```

!**(add steps)**

✅ Step 4. Remove the secondary and the Primary Geo site from the **former primary** UI/console (add steps)

> DEV/test env link = https://gitlab-dev-east.putnam.com/admin/geo/sites
> 
> 
> > PRD env link = https://gitlab-east.putnam.com/admin/geo/sites
> > 

✅ Step 5. run cmd on **former primary site**

```
gitlab-ctl stop sidekiq

```

✅ Step 6. Check new primary and former primary if `/etc/gitlab/gitlab-cluster.json` exists, delete it. (add steps)

```
cd /etc/gitlab

```

Then run

```
rm -rf gitlab-cluster.json

```

✅ Step 7. run cmd on **former primary site**

```
gitlab-ctl stop geo-logcursor

```

✅ Step 8. run cmd on **former primary site**

```
mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories-bak

```

✅ Step 9. run cmd on **former primary site**

```
mkdir -p /var/opt/gitlab/git-data/repositories

```

✅ Step 10. run cmd on **former primary site**

```
chown git:git /var/opt/gitlab/git-data/repositories

```

✅ Step 11. Update the UI - add the secondary site in the ui(add steps)
!**(Add steps)**

✅ Step 12. run cmd on **former primary site**

```
gitlab-ctl reconfigure

```

✅ Step 13. run cmd on **former primary site**

```
gitlab-rake db:migrate:geo

```

! **You should see the following results(add image)

✅ Step 14. run cmd on **former primary site**

```
gitlab-ctl start

```

### Geo Setup Post-check cmds

ℹ️ Run on both primary and secondary

✅ Step 1. run cmd on **Primary** and **Secondary** site

```
gitlab-rake gitlab:check

```

✅ Step 2. run cmd on **Primary** and **Secondary** site

```
gitlab-rake gitlab:geo:check

```

✅ Step 3. run cmd on **Primary** and **Secondary** site

```
gitlab-rake gitlab:env:info

```

✅ Step 3. **Check** the **replication** and **health** status for the gitlab Geo sites, make sure the **primary** and **secondary** is reporting **healthy**.

ℹ️ **Add steps on what should be expected**

ℹ️ Run on secondary only

✅ Step 4. run cmd on **Secondary** site

```
gitlab-rake geo:status

```

## Setup Geo former Primary (new secondary) for replication

### Configure the secondary server

For more details on how to [[Configure the secondary server](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#configure-the-secondary-server)](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration#configure-the-secondary-server) follow the link.

> ℹ️ Run the following commands on the secondary/former primary site
:exclamation: (Add steps on how to validate what the current primary and secondary is)
> 

✅ Step 1. SSH into the former primary site that has fallen behind.

✅ Step 2. Remove /etc/gitlab/gitlab-cluster.json if it exists.

✅ Step 3. run cmd on **former primary site**

```
gitlab-ctl start

```

✅ Step 4. run cmd on **former primary site**

```
gitlab-ctl stop puma

```

✅ Step 5. run cmd on **former primary site**

```
gitlab-ctl stop sidekiq

```

✅ Step 6. Check TCP connectivity to the primary site PostgreSQL server: run cmd on **former primary site**

> ℹ️ change the IP to the corresponding primary site IP
> 
> 
> > The results should be succeeded (add pic)
> > 

```
gitlab-rake gitlab:tcp_check[10.198.2.81,5432]

```

:exclamation: (Add steps on what the expected results should be)

✅ Step 7. delete the .pgpass file

```
rm -rf /var/opt/gitlab/postgresql/.pgpass

```

✅ Step 8. Test that the `gitlab-psql` user can connect to the primary site data base

> ℹ️ Change the IP to the corresponding primary site IP
> 
> 
> > The results should be succeeded (add pic)
> > 

```
sudo    -u gitlab-psql /opt/gitlab/embedded/bin/psql    --list    -U gitlab_replicator    -d "dbname=gitlabhq_production sslmode=verify-full"    -W    -h 10.198.2.81

```

> DEV = password Ge@02022PRD = Ge0db2022Rep!
> 

✅ Step 9. run cmd on **former primary / new secondary site**

```
gitlab-ctl reconfigure

```

✅ Step 10. run cmd on **former primary / new secondary site**

```
gitlab-ctl restart postgresql

```

✅ Step 11. Execute the following command to back up and restore the database, and **begin the replication** on the former primary / new secondary.

> ℹ️ Change the host IP to the corresponding primary site IP
> 
> 
> > Change the slot name to the corresponding Secondary site name
> The results should be succeeded
> > 

:warning:**(add pic)**

```
gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force

```

> password Ge@02022PRD = Ge0db2022Rep!Type in replicate
> 

✅ Step 12. If prompted input the password for the replication

👍 A successful replication will show the results seen below

!https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg

:warning: (add steps on validating the status geo on the secondary) if tracking db error pulls up follow steps below (add image of error)

### Tracking db error complete the following steps to reset the Geo secondary replication

✅ Step 13. Stop Sidekiq. run cmd on **former primary / new secondary site**

```
gitlab-ctl stop Sidekiq

```

✅ Step 14. Stop Geo LogCursor. run cmd on **former primary / new secondary site**

```
gitlab-ctl stop Geo-LogCursor

```

> :information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:
> 
> 
> > :a: run cmd
> > 

```
gitlab-ctl tail sidekiq

```

✅ Step 15. run cmd on **former primary / new secondary site**

```
gitlab-ctl stop

```

✅ Step 16. Rename repository storage folders and create new ones. If you are not concerned about possible orphaned directories and files, you can skip this step.

```
mv /var/opt/gitlab/git-data/repositories /var/opt/gitlab/git-data/repositories.old

```

```
mkdir -p /var/opt/gitlab/git-data/repositories
chown git:git /var/opt/gitlab/git-data/repositories

```

```
mv /var/opt/gitlab/gitlab-rails/shared /var/opt/gitlab/gitlab-rails/shared.old

```

```
mkdir -p /var/opt/gitlab/gitlab-rails/shared

```

```
mv /var/opt/gitlab/gitlab-rails/uploads /var/opt/gitlab/gitlab-rails/uploads.old

```

```
mkdir -p /var/opt/gitlab/gitlab-rails/uploads

```

✅ Step 17. run cmd on **former primary / new secondary site**

```
gitlab-ctl start geo-postgresql

```

✅ Step 18. run cmd on **former primary / new secondary site**

```
gitlab-ctl start postgresql

```

✅ Step 19. run cmd on **former primary / new secondary site**

```
gitlab-ctl reconfigure

```

✅ Step 20. run cmd on **former primary / new secondary site**

```
gitlab-rake db:drop:geo DISABLE_DATABASE_ENVIRONMENT_CHECK=1

```

✅ Step 21. run cmd on **former primary / new secondary site**

```
gitlab-ctl reconfigure

```

✅ Step 22. run cmd on **former primary / new secondary site**

```
gitlab-rake db:migrate:geo

```

✅ Step 23. delete the .pgpass file

```
rm -rf /var/opt/gitlab/postgresql/.pgpass

```

✅ Step 24. run cmd on **former primary / new secondary site**

```
gitlab-rake gitlab:geo:check

```

✅ Step 25. run cmd on **former primary / new secondary site**

```
gitlab-rake geo:status

```

✅ Step 26. Execute the following command to back up and restore the database, and **begin the replication** on the former primary / new secondary.

> ℹ️ Change the host IP to the corresponding primary site IP
> 
> 
> > Change the database slot name to the corresponding Secondary site name
> The results should be succeeded
> :warning:(add pic)
> > 

```
gitlab-ctl replicate-geo-database --slot-name=ssv_w_gitd_i_1 --host=10.198.2.81 --sslmode=verify-full --force

```

> password Ge@02022PRD = Ge0db2022Rep!Type in replicate
> 

✅ Step 27. If prompted input the password for the replication

👍 A successful replication will show the results seen below

!https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/succesful_replication.jpg

> :information_source: You can watch the Sidekiq logs to know when Sidekiq jobs processing has finished:
> 
> 
> > :a: run cmd
> > 

```
gitlab-ctl tail sidekiq

```

✅ Step 28. run cmd on **former primary / new secondary site**

```
gitlab-rake geo:status

```

✅ Step 29. run cmd on **former primary / secondary site**

```
gitlab-ctl start

```

Your Secondary should now be healthy and replicating. Give the status a few minutes to update in the Geo console.