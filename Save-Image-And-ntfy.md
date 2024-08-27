## Save Image and ntfy

### Usage

![SaveImageAndNtfy node](images/saveimageandntfy.png)

Replaces standard Save Image node and adds ntfy. Place where you'd normally put Save Image.

### Params
- Filename Prefix
  - Prefix used in the filename
- ntfy
  - If enabled, send notification
  - If disabled, don't send
- URL
  - The url to post/put request to
- MSG
  - The message used when send image is disabled
- Send Image
  - If enabled, send the image as attachment via PUT
  - If disabled, send MSG instead
- Print to screen
  - Log data out to server
  - "Sending notification to \<URL\>"

