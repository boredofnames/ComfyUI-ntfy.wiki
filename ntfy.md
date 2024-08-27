![ntfy node](https://github.com/boredofnames/ComfyUI-ntfy/blob/master/images/ntfy.png)

### Usage

Used to send a notification as an image passes through it. Place after a VAE decode node.

### Inputs

- Print to screen
  - Log data out to server
  - "Sending notification to \<URL\>"
- Send Image
  - If enabled, send the image as attachment via PUT
  - If disabled, send MSG instead
- URL
  - The url to post/put request to
- MSG
  - The message used when send image is disabled

### Note

By default, it's set to send the image to the topic "comfyui_share". Anyone subscribed to this topic will see the generated image if they choose to download it. Therefore, be sure to change the input URL to a preferred subscribed topic if you don't want this! This may change in the future, but I think seeing a working example is the best way to understand.