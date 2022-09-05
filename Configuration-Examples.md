GitLab Configuration Examples
=============================

Default Configuration
---------------------

```ruby
# URL
external_url 'http://gitlab.test'
registry_external_url 'http://gitlab.test:5050'

# Outgoing emails
gitlab_rails['gitlab_email_enabled'] = false
```

URL
---

### Hostname ###

```yaml
gitlab_hostname: gitlab.example.com
```

The default URL settings are replaced with the following:

```ruby
external_url 'http://gitlab.example.com'
registry_external_url 'http://gitlab.example.com:5050'
```

### Non Default Ports ###

```yaml
gitlab_web_port: 8000
gitlab_registry_port: 5001
gitlab_ssh_port: 2222
```

The default URL settings are replaced with the following:

```ruby
external_url 'http://gitlab.test:8000'
registry_external_url 'http://gitlab.test:5001'
gitlab_rails['gitlab_shell_ssh_port'] = 2222
```

HTTPS
-----

### Manual Configuration ###

```yaml
gitlab_https_enable: yes
gitlab_https_key: path/to/gitlab.key.pem
gitlab_https_cert: path/to/gitlab.crt.pem
```

The default URL settings are replaced with the following:

```ruby
external_url 'https://gitlab.test'
registry_external_url 'https://gitlab.test:5050'
```

The following settings are added:

```ruby
letsencrypt['enable'] = false
nginx['ssl_certificate'] = '/opt/gitlab/tls/https.crt'
nginx['ssl_certificate_key'] = '/opt/gitlab/tls/https.key'
registry_nginx['ssl_certificate'] = '/opt/gitlab/tls/https.crt'
registry_nginx['ssl_certificate_key'] = '/opt/gitlab/tls/https.key'
```

The private key `path/to/gitlab.key.pem` and the certificate
`path/to/gitlab.crt.pem` are copied to the container image as
`/opt/gitlab/tls/https.key` and `/opt/gitlab/tls/https.crt` accordingly.

#### Let's Encrypt Configuration ####

```yaml
gitlab_https_enable: yes
gitlab_letsencrypt_enable: yes
```

The default configuration will be replaced with the following:

```ruby
external_url 'https://gitlab.test'
registry_external_url 'https://gitlab.test:5050'
```

The following settings are added:

```ruby
letsencrypt['enable'] = true
```

Outgoing Emails
---------------

### Enable Outgoing Emails ###

```yaml
gitlab_email_enable: yes
gitlab_email_from_mailbox: gitlab@example.com
gitlab_email_from_display_name: GitLab
gitlab_email_reply_to_mailbox: noreply@example.com
gitlab_email_smtp_server_host: smtp.example.com
gitlab_email_smtp_server_port: 587
```

The default outgoing emails settings are replaced with the following:

```ruby
gitlab_rails['gitlab_email_enabled'] = true
gitlab_rails['smtp_enable'] = true
gitlab_rails['gitlab_email_from'] = 'gitlab@example.com'
gitlab_rails['gitlab_email_display_name'] = 'GitLab'
gitlab_rails['gitlab_email_reply_to'] = 'noreply@example.com'
gitlab_rails['smtp_address'] = 'smtp.example.com'
gitlab_rails['smtp_port'] = 587
```

### Authentication ###

```yaml
gitlab_email_smtp_user_auth_method: plain
gitlab_email_smtp_user_name: gitlab
gitlab_email_smtp_user_password: Pa$$w0rD
```

The following settings are added:

```ruby
gitlab_rails['smtp_authentication'] = 'plain'
gitlab_rails['smtp_user_name'] = 'gitlab'
gitlab_rails['smtp_password'] = 'Pa$$w0rD'
```

### Transport Security ###

#### SMTPS (SMTP over TLS) ####

```yaml
gitlab_email_smtp_transport_security: tls
```

The following settings are added:

```ruby
gitlab_rails['smtp_tls'] = true
gitlab_rails['smtp_enable_starttls_auto'] = false
gitlab_rails['smtp_openssl_verify_mode'] = 'peer'
```

#### STARTTLS ####

```yaml
gitlab_email_smtp_transport_security: starttls
```

The following settings are added:

```ruby
gitlab_rails['smtp_tls'] = false
gitlab_rails['smtp_enable_starttls_auto'] = true
gitlab_rails['smtp_openssl_verify_mode'] = 'peer'
```

#### Private Certification Authority ####

```yaml
gitlab_email_smtp_ca_cert: path/to/ca.crt.pem
```

The following settings are added:

```ruby
gitlab_rails['smtp_ca_file'] = '/opt/gitlab/tls/smtp.ca.crt'
```

The certificate `path/to/ca.crt.pem` is copied to the container image as
`/opt/gitlab/tls/smtp.ca.crt`.

#### Disable Server Certificate Verification ####

```yaml
gitlab_email_smtp_verify_server_cert: no
```

The following settings are added:

```ruby
gitlab_rails['smtp_openssl_verify_mode'] = 'none'
```

#### Disable Transport Security (Use Plain SMTP) ####

```yaml
gitlab_email_smtp_transport_security: none
```

The following settings are added:

```ruby
gitlab_rails['smtp_tls'] = false
gitlab_rails['smtp_enable_starttls_auto'] = false
```

Application server (Puma)
-------------------------

```yaml
gitlab_workers: 2
gitlab_min_threads: 4
gitlab_max_threads: 4
```

The following settings are added:

```ruby
puma['worker_processes'] = 2
puma['min_threads'] = 4
puma['max_threads'] = 4
```

Monitoring
----------

```yaml
gitlab_monitoring_whitelist:
  - 192.168.10.39
  - 10.0.1.0/24
```

The following settings are added:

```ruby
gitlab_rails['monitoring_whitelist'] = ['192.168.10.39', '10.0.1.0/24']
```

Backup
------

### Upload Backups to Amazon S3 ####

```yaml
gitlab_backup_upload_enable: yes
gitlab_backup_upload_type: s3
gitlab_backup_upload_s3_region: eu-west-1
gitlab_backup_upload_s3_access_key_id: AKIAKIAKI
gitlab_backup_upload_s3_secret_access_key: secret123
gitlab_backup_upload_s3_bucket: my.s3.bucket
```

The following settings are added:

```ruby
gitlab_rails['backup_upload_connection'] = {
  'provider' => 'AWS',
  'region' => 'eu-west-1',
  'aws_access_key_id' => 'AKIAKIAKI',
  'aws_secret_access_key' => 'secret123'
}
gitlab_rails['backup_upload_remote_directory'] = 'my.s3.bucket'
```

### Upload Backups to MinIO ####

```yaml
gitlab_backup_upload_enable: yes
gitlab_backup_upload_type: s3
gitlab_backup_upload_s3_endpoint: https://minio.test
gitlab_backup_upload_s3_access_key_id: AKIAKIAKI
gitlab_backup_upload_s3_secret_access_key: secret123
gitlab_backup_upload_s3_bucket: my.s3.bucket
gitlab_backup_upload_s3_path_style_enable: yes
```

The following settings are added:

```ruby
gitlab_rails['backup_upload_connection'] = {
    'provider' => 'AWS',
    'endpoint' => 'https://minio.test',
    'path_style' => true,
    'aws_access_key_id' => 'AKIAKIAKI',
    'aws_secret_access_key' => 'secret123'
}
gitlab_rails['backup_upload_remote_directory'] = 'my.s3.bucket'
```

### Limit Lifetime of Local Backup Files ###

```yaml
gitlab_backup_keep_time: 604800
```

The following settings are added:

```ruby
gitlab_rails['backup_keep_time'] = 604800
```
