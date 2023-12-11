___
# Gitlab Geo Prerequisites:
---

## Overview
This document will provide concise instructions on how to deploy GitLab Geo for a two single-node installation using S3 for storage.

ℹ️ Geo is the solution for widely distributed development teams and for providing a warm-standby as part of a disaster recovery strategy.
Fetching large repositories can take a long time for teams located far from a single GitLab instance.

Geo provides local, read-only sites of your GitLab instances. This can reduce the time it takes to clone and fetch large repositories, speeding up development.

---

### Prerequisites

GitLab Geo requires two (or more) independently working GitLab sites:
> If you already have a working GitLab instance that is in-use, it can be used as a primary site. 

>The second GitLab site serves as the Geo secondary site. Use the GitLab reference architectures documentation to set this up. It’s a good idea to sign in and test it. 

___
ℹ️ Geo supports multiple secondaries. You can follow the same steps and make any changes accordingly.

> When Geo is enabled, the:

>> Original instance is known as the primary site.
>>> Replicated read-only sites are known as secondary sites.
---
Keep in mind that:

> 🔹 The secondary sites talk to the primary site to:
>> 🔹 Gets user data for logins (API).
>>> 🔹 Replicates repositories,
>>>> 🔹 LFS Objects,
>>>>> 🔹 and Attachments (HTTPS + JWT).

> 🔹 The primary site doesn’t talk to secondary sites to notify for changes (API).
>> 🔹 You can push directly to a secondary site (for both HTTP and SSH, including Git LFS).

___
:warning: Be aware that all of the data on the secondary site are lost as part of the process of replicating from the primary site.
___

### Prerequisites checklist:
>✅ Ensure the primary site has a GitLab Premium or Ultimate subscription to unlock Geo. You only need one license for all the sites.

>✅ Confirm the [requirements for running](https://docs.gitlab.com/ee/administration/geo/#requirements-for-running-geo) Geo are met by all sites. 
>> For example, sites must use the same GitLab version, 
>>> and sites must be able to communicate with each other over certain ports.

> ✅ Confirm the primary and secondary site storage configurations match. If the primary Geo site uses object storage, the secondary Geo site must use it too. For more information, see Geo with Object storage.

> ✅ Ensure clocks are synchronized between the primary site and the secondary site. Synchronized clocks are required for Geo to function correctly.
>> For example, if the clock drift between the primary and secondary sites exceeds 1 minute, replication fails.

### Configuring the primary site

>:one:. SSH into your GitLab primary site and sign in as root, use the commands below:

```nginx
    sudo -i
```
or
```nginx
    sudo -s
```
or
```nginx
    dzdu su - root
```

___
ℹ️ The gitlab.rb config file is managed by Puppet, below is the syntax for the Puppet Hiera file.

>**:two:** In Hiera, edit the (Gitlab server).yaml
>> - auto_migrate: false
>> - geo_node_name: ssv_e_gtmp_i_2
>> - db_password: (encrypted password)
>> - gitlab::roles 
>>> - geo_primary_role
>> - Uncomment gitlab::postgresql top level key and:
>> - internal_certificate: <encrypted gitlab.???.com cert content>
>> - internal_key: <encrypted gitlab.???.com cert content>
>> - listen_address: '%{::ipaddress}'
> - md5_auth_cidr_addresses:
>    - '%{::ipaddress}'
>    - (ip of secondary1)
>    - (ip of secondary2)
>> - sql_replication_password: (encrypted md5 hash)
>> - sql_user_password: (encrypted md5 hash)
>> - ssl_cert_file: /var/opt/gitlab/postgresql/data/gitlab-prod.crt
>> - ssl_cert_key: /var/opt/gitlab/postgresql/data/gitlab-prod.crt


Example:
![Geo Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_hiera_syntax.jpg)

```yaml
gitlab::gitlab_rails:
  auto_migrate: false
  db_password: ENC[PKCS7,
  geo_node_name: ssv_e_gitp_i_1
gitlab::roles:
- geo_primary_role
#- geo_secondary_role
gitlab::postgresql:
  internal_certificate: ENC[PKCS7
  internal_key: ENC[PKCS7,
  listen_address: '%{::ipaddress}'
  md5_auth_cidr_addresses:
  - '%{::ipaddress}/32'
  - 10.198.3.206/32
  - 10.69.1.117/32
  max_replication_slots: 1
  max_wal_senders: 10
  wal_keep_segments: 10
  sql_user_password: ENC[PKCS7
  sql_replication_password: ENC[PKCS7
  ssl_cert_file: /var/opt/gitlab/postgresql/data/gitlab-prod.crt
  ssl_key_file: /var/opt/gitlab/postgresql/data/gitlab-prod.key
```
Below is the syntax to add the Geo site name in the GitLab.rb config file (non Puppet version).
```
##
## The unique identifier for the Geo site. See
## https://docs.gitlab.com/ee/user/admin_area/geo_nodes.html#common-settings
##
gitlab_rails['geo_node_name'] = '<site_name_here>'
```
**:three:** To apply the change, reconfigure the primary site:

> ℹ️ When you run Puppet on the GitLab server, a gitlab-ctl reconfigure is executed. Run 'gitlab-ctl reconfigure' again to ensure changes are applied.

```nginx
gitlab-ctl reconfigure
```

**:four:** Define the site as your primary Geo site:

> ℹ️ This command uses the external_url defined in /etc/gitlab/gitlab.rb.
```nginx
gitlab-ctl set-geo-primary-node
```

**:five:** Create a password for the **gitlab** database user.
> 🅰 Generate a MD5 hash of the desired password:
```nginx
gitlab-ctl pg-password-md5 gitlab
# Enter password: <your_password_here>
# Confirm password: <your_password_here>
# fca0b89a972d69f00eb3ec98a5838484
```
> 🅱️ Generate a MD5 hash of the desired password:
```nginx
# Fill with the hash generated by `gitlab-ctl pg-password-md5 gitlab`
postgresql['sql_user_password'] = '<md5_hash_of_your_password>'

# Every node that runs Puma or Sidekiq needs to have the database
# password specified as below. If you have a high-availability setup, this
# must be present in all application nodes.
gitlab_rails['db_password'] = '<your_password_here>'
```
Puppet Hiera example:
![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/sql_user_hiers_syntax.jpg)

**:six:** Define a password for the database replication user. Use the username defined in /etc/gitlab/gitlab.rb under ```the postgresql['sql_replication_user']``` setting. The default value is ```gitlab_replicator```.
> 🅰 Generate a MD5 hash of the desired password:
```nginx
gitlab-ctl pg-password-md5 gitlab_replicator

# Enter password: <your_password_here>
# Confirm password: <your_password_here>
# 950233c0dfc2f39c64cf30457c3b7f1e
```
> 🅱️ Edit /etc/gitlab/gitlab.rb:g
```nginx
# Fill with the hash generated by `gitlab-ctl pg-password-md5 gitlab_replicator`
postgresql['sql_replication_password'] = '<md5_hash_of_your_password>'
```

**:seven:** In /etc/gitlab/gitlab.rb, set the role to geo_primary_role:

>> ℹ️ For puppet refer to the example:
![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_roles.jpg)


```nginx
## Geo Primary role
roles(['geo_primary_role'])
```

**:eight:** Configure PostgreSQL to listen on network interfaces:
>:a: To look up the address of a Geo site, SSH into the Geo site and execute:
```nginx
##
## Private address
##
ip route get 255.255.255.255 | awk '{print "Private address:", $NF; exit}'
```
> ℹ️ For puppet refer to the example:
![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_hiera_md5.jpg)

>:b: Add the following lines to /etc/gitlab/gitlab.rb. Be sure to replace the IP addresses with addresses appropriate to your network configuration:
```nginx
##
## Primary address
## - replace '<primary_node_ip>' with the public or VPC address of your Geo primary node
##
postgresql['listen_address'] = '<primary_site_ip>'

##
# Allow PostgreSQL client authentication from the primary and secondary IPs. These IPs may be
# public or VPC addresses in CIDR format, for example ['198.51.100.1/32', '198.51.100.2/32']
##
postgresql['md5_auth_cidr_addresses'] = ['<primary_site_ip>/32', '<secondary_site_ip>/32']
```

**:nine:** Configure PostgreSQL to listen on network interfaces:
Disable automatic database migrations temporarily until PostgreSQL is restarted and listening on the private address. In /etc/gitlab/gitlab.rb, set gitlab_rails['auto_migrate'] to false:

```nginx
## Disable automatic database migrations
gitlab_rails['auto_migrate'] = false
```
>> ℹ️ For puppet refer to the example:
![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlabmigrations_false.jpg)

🔟 To apply these changes, reconfigure GitLab and restart PostgreSQL:
```nginx
gitlab-ctl reconfigure
gitlab-ctl restart postgresql
```

**1️⃣1️⃣** To re-enable migrations, edit /etc/gitlab/gitlab.rb and change gitlab_rails['auto_migrate'] to true:

```nginx
gitlab_rails['auto_migrate'] = true
```
**:a:** Save the file and reconfigure GitLab:
> `gitlab-ctl reconfigure`
> 
ℹ️ The PostgreSQL server is set up to accept remote connections

**1️⃣2️⃣** Run `netstat -plnt | grep 5432` to ensure that PostgreSQL is listening on port 5432 to the primary site private address

**1️⃣3️⃣** A certificate was automatically generated when GitLab was reconfigured. The certificate is used automatically to protect your PostgreSQL traffic from eavesdroppers. To protect against active (“man-in-the-middle”) attackers, copy the certificate to the secondary site:

**:a:** Make a copy of server.crt on the primary site:
>> `cat ~gitlab-psql/data/server.crt`

**:b:** Save the output for when you configure the secondary site. The certificate is not sensitive data.
The certificate is created with a generic `PostgreSQL` common name. To prevent hostname mismatch errors, you must use the `verify-ca` mode when replicating the database.

# Configure the secondary server

**:one:** SSH into your GitLab secondary site and sign in as root:

```nginx
    sudo -i
```
or
```nginx
    sudo -s
```
or
```nginx
    dzdu su - root
```

**:two:** :warning:To prevent any commands from running before the site is configured, stop the application server and Sidekiq:
```nginx
gitlab-ctl stop puma
gitlab-ctl stop sidekiq
```

**:three:** Check TCP connectivity to the primary site PostgreSQL server:

```nginx
gitlab-rake gitlab:tcp_check[<primary_site_ip>,5432]
```

ℹ️ If this step fails, you might be using the wrong IP address, or a firewall might be preventing access to the site. Check the IP address, paying close attention to the difference between public and private addresses. If a firewall is present, ensure the secondary site is allowed to connect to the primary site on port 5432.

**:four:** In the secondary site, create a file called `server.crt` and add the copy of the certificate you made when you configured the primary site.
```nginx
editor server.crt
```

**:five:** To set up PostgreSQL TLS verification on the secondary site, install server.crt:

```nginx
install \
   -D \
   -o gitlab-psql \
   -g gitlab-psql \
   -m 0400 \
   -T server.crt ~gitlab-psql/.postgresql/root.crt
```
ℹ️ PostgreSQL now recognizes only this exact certificate when verifying TLS connections. The certificate can be replicated by someone with access to the private key, which is present on only the primary site.

**:six:** Test that the `gitlab-psql` user can connect to the primary site database. The default Linux package name is `gitlabhq_production`:

```nginx
sudo \
   -u gitlab-psql /opt/gitlab/embedded/bin/psql \
   --list \
   -U gitlab_replicator \
   -d "dbname=gitlabhq_production sslmode=verify-ca" \
   -W \
   -h <primary_site_ip>
```

❗ When prompted, enter the plaintext password you set for the gitlab_replicator user. If all worked correctly, you should see the list of the primary site databases.

**:seven:** Edit `/etc/gitlab/gitlab.rb` and set the role to `geo_secondary_role`:

```nginx
##
## Geo Secondary role
## - configure dependent flags automatically to enable Geo
##
roles(['geo_secondary_role'])
```

Puppet example
___
ℹ️ The gitlab.rb config file is managed by Puppet, below is the syntax for the Puppet Hiera file.

>> ℹ️ For puppet refer to the example:
```nginx
gitlab::roles:
- geo_secondary_role
#- geo_primary_role`
```

![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_puppet_secondary_role.jpg)


**:eight:** To configure PostgreSQL, edit /etc/gitlab/gitlab.rb and add the following:
```nginx
##
## Secondary address
## - replace '<secondary_site_ip>' with the public or VPC address of your Geo secondary site
##
postgresql['listen_address'] = '<secondary_site_ip>'
postgresql['md5_auth_cidr_addresses'] = ['<secondary_site_ip>/32']

##
## Database credentials password (defined previously in primary site)
## - replicate same values here as defined in primary site
##
postgresql['sql_replication_password'] = '<md5_hash_of_your_password>'
postgresql['sql_user_password'] = '<md5_hash_of_your_password>'
gitlab_rails['db_password'] = '<your_password_here>'
```

> ℹ️ For puppet refer to the example, if necessary uncomment the secondary role and comment out the primary role
![Puppet Hiera file example](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_hiera_syntax.jpg)

 :warning: Be sure to replace the IP addresses with addresses appropriate to your network configuration.

**:nine:** To apply the changes, reconfigure GitLab:
```nginx
gitlab-ctl reconfigure
```

**:ten:** To apply the IP address change, restart PostgreSQL:
```nginx
gitlab-ctl restart postgresql
```

## Replicate the database
Connect the database on the secondary site to the database on the primary site. You can use the script below to replicate the database and create the needed files for streaming replication.

The script uses the default Linux package directories. If you changed the defaults, replace the directory and path names in the script below with your own names.

>:warning: Run the replication script on only the secondary site. The script removes all PostgreSQL data before it runs `pg_basebackup`, which can lead to data loss.

### To replicate the database:

**:one:** SSH into your GitLab secondary site and sign in as root:

```nginx
    sudo -i
```
or
```nginx
    sudo -s
```
or
```nginx
    dzdu su - root
```

**:two:** Choose a database-friendly name for your secondary site to use as the replication slot name. For example, if your domain is `secondary.geo.example.com`, use `secondary_example` as the slot name. Replication slot names must only contain lowercase letters, numbers, and the underscore character.

> ℹ️ For puppet refer to the example, modify the field `geo_node_name` to your needs

![Puppet Hiera replication slot name](https://gitlab.putnaminv.com/unixeng/documents/-/raw/master/AWS/Gitlab/docs/img/gitlab_hiera_syntax.jpg)

**:three:** Execute the following command to back up and restore the database, and begin the replication.

>:warning: Each Geo secondary site must have its own unique replication slot name. Using the same slot name between two secondaries breaks PostgreSQL replication.
```nginx
gitlab-ctl replicate-geo-database \
   --slot-name=<secondary_site_name> \
   --host=<primary_site_ip> \
   --sslmode=verify-ca
```

❗ When prompted, enter the plaintext password you set up for the gitlab_replicator.

The replication process is complete.
The secondary server is configured.