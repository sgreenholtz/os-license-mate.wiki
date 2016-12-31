```
CREATE DATABASE osmate

CREATE TABLE IF NOT EXISTS licenses 
(
    license_id INT(11) PRIMARY KEY,
    license_name VARCHAR(225),
    license_abbr VARCHAR(10)
)

CREATE TABLE IF NOT EXISTS projects
(
    project_id INT(11) PRIMARY KEY,
    project_name VARCHAR(225),
    project_url VARCHAR(225)
)

CREATE TABLE IF NOT EXISTS project_license
(
    project_license_id INT(11) PRIMARY KEY,
    project_id INT(11),
    license_id INT(11),
    version_start VARCHAR(20)
)

CREATE TABLE IF NOT EXISTS project_license_exceptions
(
    project_excluded_id INT(11) PRIMARY KEY,
    project_id INT(11),
    excluded_id INT(11)
)

CREATE TABLE IF NOT EXISTS valid_license_exceptions
(
    excluded_id INT(11) PRIMARY KEY,
    excluded_type VARCHAR(50)
)
```