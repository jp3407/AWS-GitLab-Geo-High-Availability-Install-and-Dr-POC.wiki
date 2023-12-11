
## Overview

>ℹ This documentation Wiki will provide concise instructions on how to deploy GitLab, upgrade GitLab, setup GitLab Geo, recover GitLab in a DR event and provide troubleshooting steps in the event there is an issue.

## 📚Guides & Processes

---

🗺️[Migrating GitLab on-prem to AWS EC2](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/Migrating-GitLab-onprem-to-AWS-EC2)

⬆️[GitLab Upgrade Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Upgrade-Process)

🔙🆙[GitLab Backup Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Backup-Process)

⛑️[GitLab Restore Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/%EF%B8%8FGitLab-Restore-Process)

🛠️[GitLab Geo Install & Configuration](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-install-and-configuration)

# GitLab DR

🏗️[Configure a new secondary site](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/Configure-a-new-secondary-site)

<details>
  <summary>🆘GitLab Geo Failover Process</summary>

> [GitLab Geo Planned Failover runbook](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-Planned-Failover-Runbook)
> - Description: Commands to Failover GitLab Primary to secondary in a planned failover.

> [GitLab Geo DR Failover runbook](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-DR-Failover-Runbook)
> - Description: Commands to Failover GitLab Primary to secondary in a DR failover.

> [GitLab Geo Failover overview](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Geo-Failover)
> - Description: Describes all process for failover in more detail.

</details>

<details> 
  <summary>⚒️GitLab Tools</summary>

> **:one:** Description: Program `S3cmd` can transfer files to and from Amazon S3.       
> - [s3cmd sync](https://s3tools.org/s3cmd-sync)
    
> **:two:** Description: The `gsutil rsync` command makes the contents under dst_url the same as the contents under src_url.  
> - [gsutil rsync](https://cloud.google.com/storage/docs/gsutil/commands/rsync)

</details>


🚒[GitLab Geo Failback Process ](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Failback-Process)

# GitLab Troubleshooting 

## GitLab tools and command reference links:

🛠️💻[Gitlab Troubleshooting Documentation](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/GitLab-Troubleshooting-documentation)

<details>
  <summary>🔣GitLab Raketask Commands</summary>

> Description: GitLab `Rake tasks` for general maintenance.
> - [GitLab Raketask Commands](https://docs.gitlab.com/ee/administration/raketasks/maintenance.html)
</details>

<details> 
  <summary>⚒️GitLab Tools</summary>

> **:one:** Description: Program `S3cmd` can transfer files to and from Amazon S3.       
> - [s3cmd sync](https://s3tools.org/s3cmd-sync)
    
> **:two:** Description: The `gsutil rsync` command makes the contents under dst_url the same as the contents under src_url.  
> - [gsutil rsync](https://cloud.google.com/storage/docs/gsutil/commands/rsync)

</details>

<details>
  <summary>🔣GitLab Geo API</summary>

> Description: Geo Nodes API (PREMIUM ONLY) allows you to:
> - Retrieve configuration about all Geo nodes
> - Retrieve configuration about a specific Geo node
> - Edit a Geo node
> - Delete a Geo node
>> [GitLab Geo Nodes API](https://docs.gitlab.com/ee/api/geo_nodes.html#retrieve-project-sync-or-verification-failures-that-occurred-on-the-current-node)

</details>

💯[Verify the integrity of replicated data](https://gitlab.putnaminv.com/unixeng/documents/-/wikis/AWS/Gitlab-Documentation-Wiki/Verify-the-integrity-of-replicated-data)

[GitLab Geo reference documentation](https://docs.gitlab.com/ee/administration/geo/)

[GitLab Architecture](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/Gitlab_HA_dr_architecture_diagram.jpg)



---