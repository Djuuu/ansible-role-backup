Ansible Role: Backup
====================

Simple(-ish) backup script generator.

Based on https://github.com/geerlingguy/ansible-role-backup

Requirements
------------

Requires the following to be installed:
- rsync
- cron

PostgreSQL database (native or dockerized) needs to be installed if you'd like to enable PostgreSQL database backups.

It's also assumed you have a server running somewhere that can accept backup data via Rsync, and on this backup server, you need to install rsync, and configure accounts with SSH authentication that allows this role to deliver backups to a specific directory via SSH.

Role Variables
--------------

Available role variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
# User under which backup jobs will run.
backup_user: "{{ ansible_facts['env']['SUDO_USER'] | default(ansible_facts['env']['USER'], true) | default(ansible_facts['user_id'], true) }}"
backup_group: "{{ ansible_facts['env']['SUDO_GROUP'] | default(ansible_facts['env']['GROUP'], true) | default(ansible_facts['user_gid'], true) }}"

# Should backup use sudo?
backup_privileged: false

# Path to where backups configuration will be stored.
backup_conf_path: /home/{{ backup_user }}/backup
backup_conf_name: backup

# Backup mode
# - rsync: uploads to remote server
# - archive: archive locally
backup_mode: rsync

# rsync options
backup_rsync_path:    /usr/bin/rsync
backup_rsync_options:
  - --archive  # -a
  - --stats
  - --human-readable # -h
backup_rsync_additional_options: []
backup_rsync_compress: true
backup_rsync_delete: true
backup_rsync_umask: ""  # e.g. "000" (empty: keep the user's umask)

# archive options
backup_archive_name: ""  # empty: "backup-" + backup_conf_name

# Directory for backup logs
backup_log_base_path: "{{ backup_conf_path }}/log"

# Directories to back up. {{ backup_user }} must have read access to these dirs.
backup_directories: []

# Items to exclude from backups. (Use rsync 'excludes' file syntax.)
backup_exclude_items:
  - '.DS_Store'
  - 'Thumbs.db'
  - 'lost+found'

backup_exclude_name: .backup                    # common exclude file: .backup-{{ backup_mode }}-exclude.txt
#backup_exclude_name: ".{{ backup_conf_name }}" # specific exclude file

# Options to control where the backup is delivered.
backup_remote_connection: user@backup.example.com
backup_remote_connection_ssh_options: ''
backup_remote_base_path: "~/backups"
backup_identifier: # optional subdirectory

# Add your server's host key to ensure seamless backup functionality.
backup_remote_host_name: ''
backup_remote_host_key: ''

# Cron options
backup_cron_minute: '0'
backup_cron_hour:   '3'
backup_cron_day:    '*'
backup_cron_month:  '*'
backup_cron_dow:    '7'
backup_cron_use_file: true
backup_cron_state: absent
# Cron state for wrapper script (see wrapper-script.yml task)
backup_cron_wrapper_state: absent
```

A PostgreSQL database backup script can be generated using the `postgres.yml` task and `backup_postgres_` variables.
```yaml
# PostgreSQL backup options
backup_postgres_databases: []
backup_postgres_base_path: "{{ backup_conf_path }}/db"
backup_postgres_options:
  - --no-password # -w
  - --format=p    # -F c|d|t|p (custom, directory, tar, plain text (default))

# Dockerized PostgreSQL options
backup_postgres_dockerized:       false
backup_postgres_docker_container: postgres
```

### Multiple backup configurations

Multiple backup configurations can be defined, using the `multi.yml` task and the `backup_items` variable.

Any variable can be used in a backup item (except for the `backup_postgres_` ones).
Each item requires a unique `backup_conf_name`, used (with a `backup-` prefix) for its script, archive, log and cron job names.

```yaml
backup_items:

  - backup_conf_name: main
    backup_directories: [ '/some/directory', '/other/directory' ]
    backup_remote_base_path: /var/backup/main

  - backup_conf_name: other
    backup_directories: [ '/another/directory' ]
    backup_remote_base_path: /var/backup/other
```

Dependencies
------------

None.

Example Playbook
----------------

### Simple backup with single configuration:

```yaml
- hosts: myhost
  gather_facts: true
  gather_subset:
    - "!all"
    - "!min"
    - user

  roles:
    - djuuu.backup
```

This will create a single `backup.sh` script.


### Multiple backup scripts configuration:

```yaml
- hosts: myhost
  gather_facts: true
  gather_subset:
    - "!all"
    - "!min"
    - env
    - user

  vars:

    # PorstgreSQL databases backup configuration
    backup_postgres_base_path: /var/backup/databases
    backup_postgres_databases: [ my-db, other-db ]
    
    backup_items:
 
      # Local archive backup #1
      - backup_conf_name: backup-system
        backup_directories:
          - '/etc'
          - '/usr/local/etc'
        backup_remote_base_path: /var/backup/system
        backup_mode: archive
        backup_privileged: true
        
      # Local archive backup #2
      - backup_conf_name: backup-user
        backup_directories:
          - '/home/me'
          - '/home/other'
        backup_remote_base_path: /var/backup/user
        backup_mode: archive
        backup_privileged: true        

      # Remote backup
      - backup_conf_name: backup-sync
        backup_directories:
          - '/var/backup/system'
          - '/var/backup/user'
        backup_remote_base_path: /var/backup/my-server

  tasks:

    - name: Init individual backup scripts
      ansible.builtin.include_role: { name: djuuu.backup, tasks_from: multi }
      loop: "{{ backup_items | default([]) }}"
      loop_control:
        loop_var: backup_item

    - name: Init database backup script
      ansible.builtin.include_role: { name: djuuu.backup, tasks_from: postgres }

    - name: Init backup script wrapper
      ansible.builtin.include_role: { name: djuuu.backup, tasks_from: wrapper-script }
```

This will create:
- individual backup scripts:
  - `backup-system.sh`
  - `backup-user.sh`
  - `backup-sync.sh`
- a PostgreSQL database backup script:
  - `backup-postgres.sh`
- and a wrapper script running all aforementioned scripts sequentially:
  - `backup.sh`

### Running backups

The `run.yml` task runs the wrapper script,
optionally restricted to some items with `backup_run_items`.
It is skipped on hosts without any backup item.

```yaml
# Run options
backup_run_items: []      # item names, with or without "backup-" prefix (empty: all)
backup_run_async: 86400   # max duration (seconds)
backup_run_poll: 30       # status check interval (seconds)
backup_run_dry_run: false # run scripts with --dry-run (always the case in Ansible check mode)
```

```yaml
- hosts: myhost
  gather_facts: true
  gather_subset:
    - "!all"
    - "!min"
    - env
    - user

  tasks:

    - name: Override backup items from extra vars  # -e backups=system,sync
      ansible.builtin.set_fact:
        backup_run_items: "{{ backups.split(',') | select | list }}"
      when: backups is defined

    - name: Override dry run mode from extra vars  # -e dry_run=true (implied by --check)
      ansible.builtin.set_fact:
        backup_run_dry_run: "{{ dry_run | bool }}"
      when: dry_run is defined

    - name: Run backup scripts
      ansible.builtin.include_role: { name: djuuu.backup, tasks_from: run }
```

Backups run asynchronously, and output is shown once all scripts are done.

### Dry run

All generated scripts accept a `--dry-run` (`-n`) option:

```bash
./backup.sh --dry-run             # all items
./backup.sh --dry-run system sync # some items
./backup-sync.sh --dry-run        # single script
```

- `rsync`: lists what would be transferred or deleted
- `archive`: checks source directories and shows the total (uncompressed) size, without creating the archive
- `postgres`: lists databases and dump files, without connecting to the database

With the `run.yml` task, scripts are run with `--dry-run` when `backup_run_dry_run` is true,
and always in Ansible check mode (`--check`), regardless of `backup_run_dry_run`.

License
-------

MIT / BSD
