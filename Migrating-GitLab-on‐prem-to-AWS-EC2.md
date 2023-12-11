# Gitlab migration to AWS Documentation

---

## Overview

This document will include a summary of our current Gitlab on-prem footprint.
Steps involed for Gitlab to migrate from on-prem to AWS.
### Summary of Gitlab environment on-prem

> Summary
> - Prod server (linvm2346) – RHEL 6.10
> - Gitlab version = 13.6.7 -ee (db1bf74bddb)
> - Embedded PostgreSQL 
> - RAM = 12GB | CPU = 2
> - Disk size = 1.3tb 
>   - /dev/mapper/VGapps-LVgitlab ext4   1.3T /gitlab

### AWS Gitlab migration prerequisites

> EC2 Resource requirements
> - Instance type =  m6a.xlarge
> - vCpu = 4
> - Memory = 16 (GiB)
> - Disk:
>   - /dev/xvda 40gb
>   - /dev/sdf 175gb
>   - /dev/sdd 2gb
> - Gitlab version = 13.6.7 -ee (db1bf74bddb)

### Migration to AWS Options:
There are two options to migrate GitLab to AWS.
>*Option:*
>>1 - Upgrade the current on-prem version to the latest GitLab version,
Backup GitLab on-prem, and then restore Gitlab on the new server in AWS. 
>>> **2** - To install GitLab on a new EC2 instance with the same Gitlab version as the on-prem server 

> Note:
> > The second option is the safest route.

---

### Gitlab Installation
- First create a new EC2 instance to be used as the new server 
- Install the same Gitlab version that is on the On-prem server (Gitlab version 13.6.7ee) on the new AWS server
- Puppet will install Gitlab and configure version (Gitlab version 13.6.7ee)
  
> Note: Once the required version of Gitlab is installed on the AWS Gitlab instance, you can move on to restoring Gitlab on the new server.

### Gitlab Backup and Restore
  -  On-Demand Back up process of old Gitlab server
           -  Steps taken to backup Gitlab on-prem [Gitlab_backup_and_restore] 
    - [Gitlab backup process] (Gitlabs documented process)

[Gitlab_backup_and_restore]: https://gitlab.putnaminv.com/unixeng/documents/-/blob/master/AWS/Gitlab/Gitlab_backup_and_restore.md
[Gitlab backup process]: https://docs.gitlab.com/ee/administration/backup_restore/backup_gitlab.html