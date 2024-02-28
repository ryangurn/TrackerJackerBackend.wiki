# Image Model

## Fields

### Base

* id
  * Unique identifier for the competition
* uuid
  * Unique identifier for the competition that is safe to display to the end user.
* round_id
* system_id
* version_id
* name
  * Name of the image as it should be displayed to the competitors.

* description
  * Description to share with competitors.
* disk
  * Disk configured in laravel `filesystem.php` config where the image will be located.

* path
  * Path within the disk that the image is stored. **Only allow zips to be uploaded.**
* password
  * Password to extract the image artifact.


### Calculated

### Keys

* PK - id

## Notes

In the future we should add a generate_password boolean that will handle on the fly zipping of the image. The behavior for this should be to leave password null if generate_password is true, so that the password can be handled on its own.