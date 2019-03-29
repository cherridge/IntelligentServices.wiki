on a server-side controllers method, we can await "Alert" (Prompt etc, to come later).
This holds the original request, uses sigr to go back to the client, do some UI data capture (in a modal dialog).
Get info back from UI and release the server thread.

![image](https://user-images.githubusercontent.com/1172165/55239518-ca72b880-522e-11e9-9dcf-d008531d0201.png)