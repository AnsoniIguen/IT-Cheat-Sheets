# SQL & Oracle Cheat Sheet

## SQL Basics

```sql
-- Select
SELECT * FROM users WHERE active = 1;
SELECT name, email FROM users ORDER BY name ASC;
SELECT department, COUNT(*) FROM users GROUP BY department;

-- Insert
INSERT INTO users (name, email) VALUES ('Dupont', 'dupont@example.com');

-- Update
UPDATE users SET active = 0 WHERE last_login < '2024-01-01';

-- Delete
DELETE FROM users WHERE id = 42;

-- Joins
SELECT u.name, d.name AS department
FROM users u
INNER JOIN departments d ON u.dept_id = d.id;

-- Useful
SELECT DISTINCT department FROM users;
SELECT * FROM users LIMIT 10;               -- MySQL
SELECT * FROM users FETCH FIRST 10 ROWS ONLY; -- Oracle
```

## Oracle Specific

```sql
-- Session info
SELECT USER FROM dual;
SELECT * FROM v$session WHERE username IS NOT NULL;

-- Tablespaces & storage
SELECT tablespace_name, 
       ROUND(bytes/1024/1024) AS size_mb,
       ROUND(maxbytes/1024/1024) AS max_mb
FROM dba_data_files;

-- Check tablespace usage
SELECT tablespace_name,
       ROUND((used_space * 8192) / 1024 / 1024) AS used_mb,
       ROUND((tablespace_size * 8192) / 1024 / 1024) AS total_mb
FROM dba_tablespace_usage_metrics;

-- Users & roles
SELECT username, account_status FROM dba_users ORDER BY username;
ALTER USER username ACCOUNT UNLOCK;
ALTER USER username IDENTIFIED BY new_password;

-- Locks
SELECT s.sid, s.serial#, s.username, l.type, o.object_name
FROM v$lock l
JOIN v$session s ON l.sid = s.sid
LEFT JOIN dba_objects o ON l.id1 = o.object_id
WHERE s.username IS NOT NULL;

-- Kill session
ALTER SYSTEM KILL SESSION 'sid,serial#' IMMEDIATE;

-- Jobs & scheduler
SELECT job_name, state, last_start_date FROM dba_scheduler_jobs;

-- Performance
SELECT sql_text, executions, elapsed_time/1000000 AS seconds
FROM v$sql
ORDER BY elapsed_time DESC
FETCH FIRST 10 ROWS ONLY;

-- Export / Import (Data Pump)
-- expdp user/pass DIRECTORY=dump_dir DUMPFILE=export.dmp SCHEMAS=myschema
-- impdp user/pass DIRECTORY=dump_dir DUMPFILE=export.dmp SCHEMAS=myschema
```

## Maintenance Queries

```sql
-- Table sizes
SELECT segment_name, ROUND(bytes/1024/1024) AS size_mb
FROM dba_segments
WHERE segment_type = 'TABLE'
ORDER BY bytes DESC
FETCH FIRST 20 ROWS ONLY;

-- Invalid objects
SELECT object_name, object_type FROM dba_objects WHERE status = 'INVALID';

-- Recompile invalid objects
ALTER PACKAGE schema.package_name COMPILE;

-- Active long operations
SELECT sid, opname, sofar, totalwork,
       ROUND(sofar/totalwork*100, 1) AS pct_done
FROM v$session_longops
WHERE totalwork > 0 AND sofar < totalwork;
```
