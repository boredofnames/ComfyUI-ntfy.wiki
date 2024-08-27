## ntfy

### About/Usage

![ntfy node](../images/ntfy.png)
Used to send a notification as an image passes through it. Place after a VAE decode node.

### Params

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