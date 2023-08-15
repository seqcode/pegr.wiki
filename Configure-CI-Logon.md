The CILogon provides a standards-compliant OpenID Connect (OAuth 2.0) interface [https://www.cilogon.org/oidc](https://www.cilogon.org/oidc)

# Client Registration

Register your app at [https://cilogon.org/oauth2/register](https://cilogon.org/oauth2/register)

Check "org.cilogon.userinfo" in the scopes section/.

Take a note of the callback url that you submitted (e.g. https://thanos.vmhost.psu.edu/valid/redirect_uri). 

Record the client identifier and client Secret. 

You will receive an email from CILogon once your app is approved.


# Update pegr configuration

Go to the pegr configuration file, e.g. /usr/local/pegr/pegr-config.properties, and set

sso.principle=OIDC_CLAIM_eppn

# Install mod_auth_openidc on Apache HTTPD 2.x 

1. Download cjose from https://github.com/OpenIDC/mod_auth_openidc/releases/download/v2.4.0/cjose-0.6.1.5-2.el7.x86_64.rpm and install

   `$ sudo rpm -ivh cjose-0.6.1.5-2.el8.x86_64.rpm`

2. Download hiredis from http://rpmfind.net/linux/remi/enterprise/8/remi/x86_64/hiredis-0.13.3-9.el8.remi.x86_64.rpm and install

   `$ sudo rpm -ivh hiredis-0.13.3-9.el8.remi.x86_64.rpm`

3. Download openidc mod from https://github.com/OpenIDC/mod_auth_openidc/releases/download/v2.4.14.2/mod_auth_openidc-2.4.14.2-1.el8.x86_64.rpm and install

   `$ sudo rpm -ivh mod_auth_openidc-2.4.14.2-1.el8.x86_64.rpm`

# Update https configurations

Create file /etc/httpd/openidc.d/openidc.conf

```
#LoadModule auth_openidc_module modules/mod_auth_openidc.so
OIDCProviderMetadataURL https://cilogon.org/.well-known/openid-configuration
OIDCScope "openid email profile org.cilogon.userinfo"


OIDCClientID "cilogon:/client_id/24a027a612ffedd50689d7d573f7167d"
OIDCClientSecret "p3iYyCRQKOc_LvkwR4jmgH1knNTEKc6r6rYs6lposCiPEIOz7xGQSTJcqQRwihqhVmSwxpRBnpBrggk3rzeucA"
OIDCCryptoPassphrase "rnGmXu37/LpAJD+65cuIUkawrNtyfnwS"

# For debugging/seeing session info. Can be removed for production:
OIDCInfoHook iat access_token access_token_expires id_token userinfo refresh_token session

OIDCRedirectURI https://thanos.vmhost.psu.edu/valid/redirect_uri

<Location /oidc/>
  AuthType openid-connect
  Require valid-user
</Location>

<Location />
  AuthType openid-connect
  Require valid-user
  OIDCUnAuthAction pass
</Location>

<Location /sso>
  AuthType openid-connect
  Require valid-user
  OIDCUnAuthAction auth
</Location>
```