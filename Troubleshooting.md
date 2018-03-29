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
IF the HTTPS request has query parameters, this can be due to not separating out the RequestURI and QueryString e.g.<br>
**INCORRECT**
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
## Designer logs
```
C:\Users\<user>\.TIBCO\logs
```
## ADB
### Empty ADB_SUBJECT
- If the publishing table has an empty ADB_SUBJECT, try starting the adapter.
- This is because this is a 2 stage process with the trigger on the base table inserting a row and the adapter updating with the ADB_SUBJECT and tracking id
## Render Data
### Newlines between records missing when rendering fixed format
- This can happen when the offsets are not defined correctly
- Can be additional fields that have been added (but no offsets specified 0 - 0)
- Or the line length is not long enough e.g. if the last field ends at 111 and the line separator is Windows (carriage return/line feed) then the line length needs to be 113 (111 + 2 extra characters for the line separator)