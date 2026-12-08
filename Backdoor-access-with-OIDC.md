## Emergency login (backdoor)

If OpenID Connect login is broken and you need Manage to repair it, you can temporarily enable a basic
authentication login. It is disabled by default.

### Enable

In `application.yml`:

    feature_toggles:
      backdoor_login: true

    security:
      backdoor_user_name: <username>
      backdoor_password: <strong password>

Restart the server.

### Use

Browse to `https://<manage-host>/manage/api/backdoor` and enter the credentials in the browser popup.
You are redirected to the application.

### Disable

Set `backdoor_login` back to `false` and restart the server. The URL then returns 404.
