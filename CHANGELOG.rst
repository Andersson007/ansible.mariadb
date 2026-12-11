==========================================
Community MariaDB Collection Release Notes
==========================================

.. contents:: Topics

This changelog describes changes after version 5.1.0.

v6.1.0
======

Release Summary
---------------

This is a minor release of the ``ansible.mariadb`` collection.
This changelog contains all changes to the modules and plugins in this collection
that have been made after the previous release.

Minor Changes
-------------

- mariadb_role - remove the MySQL-only ``set_default_role_all`` option, which was silently ignored for MariaDB.
- mariadb_variables - removed the MySQL-only ``persist`` and ``persist_only`` functionality, including ``mysqld-auto.cnf`` handling. Use a custom role to manage server settings to persist changes.

Deprecated Features
-------------------

- mariadb_password_policy - the module is deprecated and will be removed in collection version 8.0.0. Use ``mariadb_variables`` or ``mariadb_query`` instead.
- mariadb_user - deprecate the MySQL-only ``attributes`` option and ``attributes`` return value; they will be removed in ansible.mariadb 8.0.0. MariaDB does not support user attributes; non-empty ``attributes`` values are ignored with a warning.
- mariadb_variables - the ``mode`` parameter is ignored and deprecated; it will be removed in collection version 8.0.0.

Bugfixes
--------

- mariadb_db - dotted database identifiers failed with a syntax error. Fix now uses backtick quoting for database identifiers instead of quote_identifier (https://github.com/ansible-collections/ansible.mariadb/pull/30)
- mariadb_role - fix ``unable to parse the MySQL grant string`` error when the role has another role granted to it, for example ``GRANT `role1` TO `role2```. Such grants are now ignored when reading the role's privileges, the same way as for users (https://github.com/ansible-collections/ansible.mariadb/issues/16).
- mariadb_role - use the same corrected ``priv`` type check message.
- mariadb_user - avoid a false-positive ``unidiomatic-typecheck`` sanity error in the ``priv`` type check message.

v6.0.3
======

Release Summary
---------------

This is a patch release of the ``ansible.mariadb`` collection.
This changelog contains all changes to the modules and plugins in this collection
that have been made after the previous release.

Bugfixes
--------

- mariadb_db - mask login password in ``executed_commands`` return value to prevent credential leakage in registered variables.
- mariadb_replication - mask primary password in ``executed_queries`` return value to prevent credential leakage in registered variables.
- mariadb_user - handle updating existing users when the password_lifetime attribute is missing from mysql.global_priv.priv

v6.0.2
======

Release Summary
---------------

This is a patch release of the ansible.mariadb collection. It only contains documentation fixes.

v6.0.1
======

Release Summary
---------------

This is a patch release of the ansible.mariadb collection. It only contains fixes of broken links in README.

v6.0.0
======

Release Summary
---------------

This is the first release of the `ansible.mariadb` collection.
This collection was cloned from the `ansible.mysql` collection to allow its contributors and maintainers to focus on MariaDB-related automation development.
MySQL is NOT supported by the `ansible.mariadb` collection.

Major Changes
-------------

- The mysql_clone, mysql_resource_group, and mysql_resource_group_info have been removed from the `ansible.mariadb` collection because they do not support MariaDB.
- This `ansible.mariadb` collection only supports MariaDB. Please do NOT use this collection for MySQL automation - use the `ansible.mysql` collection instead.
