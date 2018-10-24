# Open ID Connect

The clients in OpenIDConnect need to be registered in Manage in order for EB to scope the WAYF and determine the ARP.

## Create new OIDC client

Post regular MetaData to the `/manage/api/internal/metadata` endpoint with additional OIDC information

```json
{
  "type": "saml20_sp",
  "data": {
    "entityid": "http://example-client",
    "state": "testaccepted",
    "allowedall": true,
    "metaDataFields": {
      "name:en": "OpenConext Valid SP",
      "coin:oidc_client": "1"
    },
    "oidcClient": {
      "clientSecret": "3510DB82-764B-482C-917D-EA473BC5E86B",
      "redirectUris": [
        "http://redirect-url"
      ],
      "grantType": "authorization_code"
    }
  }
}
```
Note that the `"coin:oidc_client": "1"` MUST be present in the `metaDataFields`. The ACS location and binding is not required for an OIDC client. The attributes
`clientSecret`, `redirectUris` and `grantType` are required. The values for `grantType` are `authorization_code` or `implicit`.

When the OIDC is retrieved afterwards using a GET: 
```
curl -H 'Content-Type: application/json' -u sp-portal:secret 'http://localhost:8080/manage/api/internal/metadata/saml20_sp/a6c5b8e7-cb89-4e50-996f-bb45cbcb5cca'
``` 
the OIDC information is included:
```json
{
  "id": "a6c5b8e7-cb89-4e50-996f-bb45cbcb5cca",
  "version": 1,
  "type": "saml20_sp",
  "revision": {
    "number": 1,
    "created": 1539261724.023,
    "parentId": null,
    "updatedBy": "sp-portal",
    "terminated": null
  },
  "data": {
    "entityid": "http://example-client",
    "state": "testaccepted",
    "allowedall": true,
    "metaDataFields": {
      "name:en": "OpenConext Valid SP - after update",
      "AssertionConsumerService:0:Binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST",
      "AssertionConsumerService:0:Location": "https://oidc.test2.surfconext.nl/saml/SSO",
      "NameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified",
      "coin:oidc_client": "1"
    },
    "eid": 18,
    "oidcClient": {
      "clientId": "http@//example-client",
      "clientSecret": null,
      "redirectUris": [
        "http://redirect-url"
      ],
      "grantType": "authorization_code",
      "scope": [
        "openid"
      ]
    }
  }
}
```

## Update existing OIDC client

Put regular MetaData to the `/manage/api/internal/metadata` endpoint with additional OIDC information

```json
{
  "id": "a6c5b8e7-cb89-4e50-996f-bb45cbcb5cca",
  "version": 0,
  "type": "saml20_sp",
  "revision": {
    "number": 0,
    "created": 1539261580.213,
    "parentId": null,
    "updatedBy": "sp-portal",
    "terminated": null
  },
  "data": {
    "entityid": "http://manage-oidc-test-client8",
    "state": "testaccepted",
    "allowedall": true,
    "metaDataFields": {
      "name:en": "OpenConext Valid SP - after update",
      "AssertionConsumerService:0:Binding": "urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST",
      "AssertionConsumerService:0:Location": "https://oidc.test2.surfconext.nl/saml/SSO",
      "NameIDFormat": "urn:oasis:names:tc:SAML:1.1:nameid-format:unspecified",
      "coin:oidc_client": "1"
    },
    "eid": 18,
    "oidcClient": {
      "clientId": "http@//example-client",
      "clientSecret": null,
      "redirectUris": [
        "http://redirect-url-changed"
      ],
      "grantType": "authorization_code",
      "scope": [
        "openid"
      ]
    }
  }
}
```
if the `clientSecret` is null or absent then the secret will not be updated. If the `clientSecret` is present then the `clientSecret` is updated. The PUT `/manage/api/internal/metadata` endpoint can thus be used to reset secrets.
## Delete existing OIDC

To delete an existing OIDC client use the regular DELETE endpoint:

```
curl -u sp-portal:secret  -X DELETE "http://localhost:8080/manage/api/internal/saml20_sp/{id}"
```
The path variable id must be a valid GUI id fetched priorly by the search API.
