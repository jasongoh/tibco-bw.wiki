## SSL
### Setup
- Download certificate chain from https://whatsmychaincert.com (this just uses the OpenSSL API to download the full cert chain)
- May need to split out the individual certs into separate files
- Or can use Designer > Tools > Trusted Certificates < Import into PEM format tool
- Copy files
```
AddTrust External CA Root.cert
COMODO RSA Certification Authority.cert
COMODO RSA Domain Validation Secure Server CA.cert
```
to
```
/<PROJECT_HOME>/SSL (for Designer - design time)
BW_GLOBAL_TRUSTED_CA_STORE=<PATH> (runtime)
```
**NOTE: The BW_GLOBAL_TRUSTED_CA_STORE is used when running in Designer**
- Change crypto provider in BW (designer and engine.tra) using:
```
java.property.TIBCO_SECURITY_VENDOR=j2se
```
- Use Accept-Encoding="" to parse gzip response correctly
### Failing request
IF the HTTPS request has query parameters, this can be due to not separating out the RequestURI and QueryString
<br>e.g. **INCORRECT**
```
RequestURI=/v3/mail/send?v=1.0&user=default
```
**CORRECT**
```
RequestURI=/v3/mail/send
QueryData=v=1.0&user=default
```

## Proxy
Proxy details expired
```
Authentication state already initialized
java.lang.IllegalStateException: Authentication state already initialized at
org.apache.commons.httpclient.auth.AuthState.setPreemptive(AuthState.java:119) at
org.apache.commons.httpclient.HttpMethodDirector.executeConnect(HttpMethodDirector.java:486) at
org.apache.commons.httpclient.HttpMethodDirector.executeWithRetry(HttpMethodDirector.java:390) at
...
```
Check that proxy details have not expired e.g. password
