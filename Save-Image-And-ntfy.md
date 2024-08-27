![SaveImageAndNtfy node](https://github.com/boredofnames/ComfyUI-ntfy/blob/master/images/saveimageandntfy.png)

### Usage

Replaces standard Save Image node and adds ntfy. Place where you'd normally put Save Image.

### Inputs
- Filename Prefix
  - Prefix used in the filename
- ntfy
  - If enabled, send notification
  - If disabled, don't send
- Send Image
  - If enabled, send the image as attachment via PUT
  - If disabled, send MSG instead
- Print to screen
  - Log data out to server
  - "Sending notification to \<URL\>"
- URL
  - The url to post/put request to
- MSG
  - The message used when send image is disabled

### Note

By default, it's set to send the image to the topic "comfyui_share". Anyone subscribed to this topic will see the generated image if they choose to download it. Therefore, be sure to change the input URL to a preferred subscribed topic if you don't want this! This may change in the future, but I think seeing a working example is the best way to understand.