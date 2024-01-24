
## Overview
(This Wiki is a work in progress, and is actively being updated)
>ℹ This documentation Wiki will provide concise instructions on how to deploy GitLab, upgrade GitLab, setup GitLab Geo, recover GitLab in a DR event and provide troubleshooting steps in the event there is an issue.

## 📚Guides & Processes

---

🗺️[Migrating GitLab on-prem to AWS EC2](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/Migrating-GitLab-onprem-to-AWS-EC2)

⬆️[GitLab Upgrade Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Upgrade-Process)

🔙🆙[GitLab Backup Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Backup-Process)

⛑️[GitLab Restore Process](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/%EF%B8%8FGitLab-Restore-Process)

🛠️[GitLab Geo Install & Configuration](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Geo-Install-&-Configurat)

# GitLab DR

🏗️[Configure a new secondary site]()

<details>
  <summary>🆘GitLab Geo Failover & Failback Process</summary>

> [GitLab Geo Emergency DR & Planned Failover runbook](https://github.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/wiki/GitLab-Geo-DR-Emergency-&-Planned-Failover-runbook)
> - Description: Commands to Failover GitLab Primary to secondary in a planned failover.

> [(WIP link broken)GitLab Geo DR Failover runbook]()
> - Description: Commands to Failover GitLab Primary to secondary in a DR failover.

> [(WIP link broken)GitLab Geo Failover overview]()
> - Description: Describes all process for failover in more detail.

</details>

<details> 
  <summary>⚒️GitLab Tools</summary>

> **:one:** Description: Program `S3cmd` can transfer files to and from Amazon S3.       
> - [s3cmd sync](https://s3tools.org/s3cmd-sync)
    
> **:two:** Description: The `gsutil rsync` command makes the contents under dst_url the same as the contents under src_url.  
> - [gsutil rsync](https://cloud.google.com/storage/docs/gsutil/commands/rsync)

</details>


🚒[(WIP link broken)GitLab Geo Failback Process ]()

# GitLab Troubleshooting 

## GitLab tools and command reference links:

🛠️💻[(WIP link broken)Gitlab Troubleshooting Documentation]()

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

💯[(WIP link broken)Verify the integrity of replicated data]()

[GitLab Geo reference documentation](https://docs.gitlab.com/ee/administration/geo/)

:wrench: [GitLab Architecture](https://raw.githubusercontent.com/jp3407/AWS-GitLab-Geo-High-Availability-Install-and-Dr-POC/main/images/Gitlab%20red%20HA_dr%20architecture%20diagram.jpg)



---