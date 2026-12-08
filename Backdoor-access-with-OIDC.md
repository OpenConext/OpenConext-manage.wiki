## Emergency login (backdoor)

When federated login is broken and the fix requires access to the Manage you are in a catch-22 situation. You can temporarily enable a basic
authentication login.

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
