# Welcome to the postgre superuser Wiki!

## Why Avoid Using the postgres Superuser?
### The **postgres role** is a superuser, meaning it can:
- Read every table
- Modify any database object
- Create and drop databases
- Create and alter roles
- Bypass permission checks
- Execute potentially dangerous administrative operations

## Principle of Least Privilege
### Poor Practice
Application

    ↓

inventory_app (LOGIN)

    ↓

inventory_rw (Read/Write)

### Recommended Practice

1. Administrative Superuser

#### Reserved for DBA tasks only.

Used for:
- Backups

- Upgrades

- **Role management**

- Maintenance

2. Database Owner Role

**A role that owns database objects but cannot log in.**

#### Purpose:
- Owns schemas
- Owns tables
- Owns views
- Owns procedures
- **Cannot be used directly by users or applications.**

3. Application Login Role

CREATE ROLE inventory_app

LOGIN

PASSWORD 'SecurePassword';

4. CREATE ROLE inventory_app

LOGIN

PASSWORD 'SecurePassword';


5. Grant Permissions:

GRANT SELECT ON ALL TABLES IN SCHEMA public

TO inventory_ro;

GRANT SELECT, INSERT, UPDATE, DELETE

ON ALL TABLES IN SCHEMA public

TO inventory_rw;






