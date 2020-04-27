## Migrate SP's to OIDC-NG entities
```
curl -u sysadmin:secret -H "Content-type: application/json" -X PUT -d '["http://mock-sp"]' 'http://localhost:8080/manage/api/internal/oidc/merge'
```