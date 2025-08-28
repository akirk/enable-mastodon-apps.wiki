If a feature of Enable Mastodon Apps doesn't work, it could be that on your specific WordPress setup a server-side error occurs. If you would be so kind to [report as much detail about the error as you could](https://github.com/akirk/enable-mastodon-apps/issues/new), Thank you!

### 500 Errors

These might be PHP fatal errors. In that case, the Server Error log that your hosting service might provide would be useful. This is because an error occurred that stopped PHP which prevents the in-plugin error logging from working.

### 400 Errors

This is either an API that hasn't yet been implemented, or an unexpected parameter is received for an implemented endpoint.

### Please help identify the problem and report it!

Please turn on debugging like this (start at the Mastodon Apps settings page) and try to reproduce the error in the app.

![Image](https://github.com/user-attachments/assets/9a6bb01a-3954-40a7-9318-1b2663742d4c)

![Image](https://github.com/user-attachments/assets/cff4ec9d-a9bd-430b-bb65-7256fec6eb9a)

Then you will see the requests like this (reload the page in your browser while you do things in your Mastodon app):

![Image](https://github.com/user-attachments/assets/cf8e74c9-135a-4b00-8f0e-36d22055825c)

Highlighted in orange are the HTTP status codes. Numbers in the 400 or 500 ranges indicate errors. Could you then [create a new issue](https://github.com/akirk/enable-mastodon-apps/issues/new) the expanded version by clicking on the arrow? It should show the parameters the app sent.

![Image](https://github.com/user-attachments/assets/97c559c4-085f-4c6b-ac52-4a944b75c3f8)

Thanks!
