# Change Log for Tapis Meta Service

All notable changes to this project will be documented in this file.

Please find documentation here:
https://tapis.readthedocs.io/en/latest/technical/meta.html

You may also reference live-docs based on the openapi specification here:
https://tapis-project.github.io/live-docs

---------------------------------------------------------------------------
## 26Q4.0 - 2026-12-01
Increased the release version
### New features:
- None
### Bug fixes:
- None

## 26Q3.0 - 2026-10-05
Increased the release version
### New features:
- None
### Bug fixes:
- None
  
## 26Q2.0 - 2026-05-26
Increased the release version
### New features:
- None
### Bug fixes:
- None

## 26Q1.0 - 2026-03-24
Increased the release version.

## 25Q4.0 - 2025-10-19

Enhancement.

### New features:
- Add check for restricted services. Each authenticated endpoint now checks that an incoming service request is allowed.

### Bug fixes:
- None

## 1.9.0 - 2025-06-24
Increased the release version

## 1.8.2 - 2025-03-25

### New Features:
1. Updated the Dockerfile to update Tomcat image version
   
## 1.8.1 - 2025-02-07

### New Features:
1. Service has been updated  with Java 21

## 1.8.0 - 2024-12-04
Increased the release version

## 1.7.1 - 2024-09-17

### Bug fixes:
- Fixed large query POST request


## 1.7.0 - 2024-09-17
Increased the release version

## 1.6.1 - 2024-05-19

### New Features:
1. Update maven repository reference.
2. Define non-root image in Dockerfile.

## 1.6.0 - 2024-01-24
Increased the release version

## 1.5.10 - 2023-11-20

### Bug fixes:
- Rebuild with latest shared code to fix JWT validation issue.

## 1.5.0 - 2023-10-16
Increased the release version

## 1.4.0 - 2023-07-17
Increased the release version


## 1.3.0 - 2023-02-28
Increased the release version

## 1.2.1 - 2022-12-15

### Bug Fixes:
- Fixed POST method not allowed error in the submitLargeAggregation end-point
- Fixed the PUT URL for Restheart for addAggregation 
- Removed aggregation from path required parameter which was not required for RestHeart call and therefore failing.

## 1.2.0 - 2022-06-03
Bumped the Release version 

## 1.1.1 - 2022-03-18

Point release for migration to java 17

### Breaking Changes:
- Environment variables changed from lowercase with dot structure to uppercase with underscores i.e. tapis.meta.core.server to TAPIS_META_CORE_SERVER

### New features:
- None.

### Bug fixes: 
- None.

## 1.1.0 - 2022-01-10

Minor Release

### Breaking Changes:
- None.

### New features:
- Added ITestEndpoints program to test the Meta APIs
- Added Docker Compose file for local test environment

### Bug fixes:
- None.

## 1.0.0 - 2021-09-03

Initial release supporting basic CRUD operations on Tapis Meta resources.

Please find documentation here:
https://tapis.readthedocs.io/en/latest/technical/meta.html

You may also reference live-docs based on the openapi specification here:
https://tapis-project.github.io/live-docs

### Breaking Changes:
- Initial release.

### New features:
- Initial release.

### Bug fixes:
- None.
