# Version Model

## Fields

### Base

* id
  * Unique identifier for the competition
* uuid
  * Unique identifier for the competition that is safe to display to the end user.
* system_id
  * The reference back to the operating system as stored in the System table.

* version (string)
  * The version number as provided by the supported operating system.
* code_name (string)
  * The operating system code name as provided by the operating system maintainer.
* supported (boolean)
  * A true of false value that denotes if the version is supported.

### Calculated

* major_version
  * The major version as pulled out of the version string.

* minor_version
  * The minor version as pulled out of the version string.

* patch
  * The patch as pulled out of the version string.

* full_name
  * The full version name using the operating system name, version and code_name.

### Keys

* PK - id
* IDX - code_name,version

## Notes

