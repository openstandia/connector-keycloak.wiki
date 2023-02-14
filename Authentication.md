Authentication is required to call keycloak's REST API from this connector. This Connector supports the following authentication methods:

* Authentication by User login ID/password
* Authentication by Client Credentials Flow

The first method is characterized by its simplicity. When keycloak is set up, a client named `admin-cli` is registered by default, and an initial administrator account should also exist, so the connector can be used immediately by simply using them.

The second method is better security, although it requires registering a client specifically for this connector to use the Client Credentials Flow and setting up permissions.

# Authentication by User login ID/password

In the resource settings of the connector, set `username`, `password`, and `clientId` as follows:

```
        <icfc:configurationProperties xmlns:gen255="http://midpoint.evolveum.com/xml/ns/public/connector/icf-1/bundle/jp.openstandia.connector.connector-keycloak/jp.openstandia.connector.keycloak.KeycloakConnector">
            <gen255:serverUrl>http://keycloak:8080/auth</gen255:serverUrl>
            <gen255:username>admin</gen255:username>
            <gen255:password>admin</gen255:password>
            <gen255:clientId>admin-cli</gen255:clientId>
            <gen255:realmName>master</gen255:realmName>
            <gen255:targetRealmName>test</gen255:targetRealmName>
        </icfc:configurationProperties>
```

# Authentication by Client Credentials Flow

From the Keycloak Admin Console, create a client and turn on `Service Accounts Enabled` to enable Client Credentials Flow (
Reference: https://www.keycloak.org/docs/latest/server_admin/index.html#_service_accounts ).

Then assign the necessary client roles to the Service Account Role.
For example, in the following screen capture, the following two are set.

* view-realm
* manage-users

![image](https://user-images.githubusercontent.com/28739/218629909-2c13dbcc-98f8-4535-b74e-26336bba6a2b.png)

In the resource settings of the connector, set `clientId` and `clientSecret` as follows:

```
        <icfc:configurationProperties xmlns:gen255="http://midpoint.evolveum.com/xml/ns/public/connector/icf-1/bundle/jp.openstandia.connector.connector-keycloak/jp.openstandia.connector.keycloak.KeycloakConnector">
            <gen255:serverUrl>http://keycloak:8080/auth</gen255:serverUrl>
            <gen255:clientId>midpoint-connector</gen255:clientId>
            <gen255:clientSecret>*************************</gen255:clientSecret>
            <gen255:realmName>master</gen255:realmName>
            <gen255:targetRealmName>test</gen255:targetRealmName>
        </icfc:configurationProperties>
```

