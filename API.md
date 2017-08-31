# Metadata-Registry (MR) API's

MR has three API's:

* Client API for the MR JavaScript GUI application which is secured using federative authentication (using shibboleth)
* Internal READ API for other applications secured by basic authentication and scopes (using ansible)
* Internal WRITE API for other applications secured by basic authentication and scopes (using ansible)

## Client API

The first API is self-explaining and only interesting for MR developers.

## READ API

The read API is very simple. It has one endpoint and you can specify which fields you want to fetch with the REQUESTED_ATTRIBUTES key and optionally which fields to search. Example:

```
curl -H 'Content-Type: application/json' -u pdp:secret  -X POST -d '{"metaDataFields.AssertionConsumerService:0:Location":".*","metaDataFields.coin:policy_enforcement_decision_required":"1","REQUESTED_ATTRIBUTES":["metaDataFields.AssertionConsumerService:0:Location","metaDataFields.coin:policy_enforcement_decision_required"]}'  'http://localhost:3000/mr/api/internal/search/saml20_sp'
```
The query will AND the different inputs. Wildcards like .*surf.* are translated to a regular expression search. Specify booleans with 0 or 1 and leave the value empty for a does not exists query. The result will always - depending on the type of Metadata specified as a path variable - return some defaults fields. For SP / IdP Metadata the default fields are:

* entityid
* state
* metaDataFields.name:en
* metaDataFields.name:nl

The following example will return the default fields and the ARP for the SP with the specified entityid:

```
curl -H 'Content-Type: application/json' -u pdp:secret  -X POST -d '{"entityid":"https://dmsonline.uvt.nl/nl/home","REQUESTED_ATTRIBUTES":["arp"]}' 'http://localhost:3000/mr/api/internal/search/saml20_sp'
```
And will return the following JSON:
```
[{
	"_id": "362c928f-e80c-4318-a04e-c7dc072c131c",
	"data": {
		"entityid": "https://dmsonline.uvt.nl/nl/home",
		"state": "testaccepted",
		"arp": {
			"attributes": {
				"urn:mace:dir:attribute-def:displayName": [{
					"source": "idp",
					"value": "*"
				}],
				"urn:mace:dir:attribute-def:eduPersonAffiliation": [{
					"source": "idp",
					"value": "*"
				}],
				"urn:mace:dir:attribute-def:cn": [{
					"source": "idp",
					"value": "*"
				}],
				"urn:mace:dir:attribute-def:eduPersonPrincipalName": [{
					"source": "idp",
					"value": "*"
				}],
				"urn:mace:dir:attribute-def:mail": [{
					"source": "idp",
					"value": "*"
				}],
				"urn:mace:terena.org:attribute-def:schacHomeOrganization": [{
					"source": "idp",
					"value": "*"
				}]
			},
			"enabled": true
		},
		"metaDataFields": {
			"name:en": "DMS | Delcomkje",
			"name:nl": "DMS | Delcomkje"
		}
	}
}]
```