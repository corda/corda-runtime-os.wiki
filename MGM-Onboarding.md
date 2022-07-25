This page describes the MGM onboarding process, through which a membership group is created.

## Deploy Corda 5 to Kubernetes
To build and deploy Corda 5 to a Kubernetes cluster, follow the instructions for [Local development with Kubernetes](https://github.com/corda/corda-runtime-os/wiki/Local-development-with-Kubernetes).

## Build and upload a CPI
Forward the RPC worker port to enable local RPC requests.
```
kubectl port-forward --namespace corda deployment/corda-rpc-worker 8888
```

Create a directory to store your files.
```
mkdir ~/Desktop/register-mgm/
```

Create GroupPolicy.json in this directory.
```
{
  "fileFormatVersion" : 1,
  "groupId" : "CREATE_ID",
  "registrationProtocol" :"net.corda.membership.impl.registration.dynamic.mgm.MGMRegistrationService",
  "synchronisationProtocol": "net.corda.membership.impl.sync.dynamic.MemberSyncService"
}
```

Create a CPI by building the CPB and adding the group policy to it. From the [corda-runtime-os](https://github.com/corda/corda-runtime-os) repo run the following commands:
```
./gradlew testing:cpbs:flow-worker-dev:build
cp testing/cpbs/flow-worker-dev/build/libs/flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb ~/Desktop/register-mgm/
cd ~/Desktop/register-mgm/
zip flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb -j ./GroupPolicy.json
```

Upload the CPI.
```
curl --insecure -u admin:admin -F upload=@./flow-worker-dev-5.0.0.0-SNAPSHOT-package.cpb https://localhost:8888/api/v1/cpi/
```
The returned identifier (e.g. f0a0f381-e0d6-49d2-abba-6094992cef02) is the `CPI ID`, use it below to get the checksum of the CPI.
```
curl --insecure -u admin:admin https://localhost:8888/api/v1/cpi/status/<CPI ID>
```
The result contains the `CPI checksum`. Save this for the next step.

## Create a virtual node for the MGM
```
curl --insecure -u admin:admin -d '{ "request": { "cpiFileChecksum": "<CPI checksum>", "x500Name": "C=GB, L=London, O=MGM"  } }' https://localhost:8888/api/v1/virtualnode
```
The result contains the `holding identity ID` (e.g. 58B6030FABDD), save this for use in subsequent steps.

## Assign HSM and generate key pair
Replace `<holding identity ID>` with the ID from the previous step.
```
curl --insecure -u admin:admin -X POST https://localhost:8888/api/v1/hsm/soft/<holding identity ID>/SESSION_INIT

curl --insecure -u admin:admin -d '{ "alias": "<holding identity ID>", "hsmCategory": "SESSION_INIT", "scheme": "CORDA.ECDSA.SECP256R1" }' https://localhost:8888/api/v1/keys/<holding identity ID>
```
The result contains `key ID` (e.g. 3B9A266F96E2), save this for use in subsequent steps.

## Build registration context
> Note: At the moment, a separate HSM category for ECDH key is not present. Until support is added - for the purpose of completing this process - the same session initiation key may be specified in both places.  

Replace `<key ID>` with the ID from the previous step. Use this block in the next step.
```
{
  "corda.session.key.id": "<key ID>",
  "corda.ecdh.key.id": "<key ID>",
  "corda.group.protocol.registration": "net.corda.membership.impl.registration.dynamic.member.DynamicMemberRegistrationService",
  "corda.group.protocol.synchronisation": "net.corda.membership.impl.synchronisation.MemberSynchronisationServiceImpl",
  "corda.group.protocol.p2p.mode": "AUTHENTICATED_ENCRYPTION",
  "corda.group.key.session.policy": "Combined",
  "corda.group.pki.session": "Standard",
  "corda.group.pki.tls": "Standard",
  "corda.group.tls.version": "1.3",
  "corda.endpoints.0.connectionURL": "localhost:1080",
  "corda.endpoints.0.protocolVersion": "1",
  "corda.group.truststore.session.0" : "-----BEGIN CERTIFICATE-----\nMIIFHTCCBAWgAwIBAgISA3oME5BKdlKjaDetWNzchMLCMA0GCSqGSIb3DQEBCwUA\nMDIxCzAJBgNVBAYTAlVTMRYwFAYDVQQKEw1MZXQncyBFbmNyeXB0MQswCQYDVQQD\nEwJSMzAeFw0yMjAzMTIxNTA5NTBaFw0yMjA2MTAxNTA5NDlaMBExDzANBgNVBAMT\nBnIzLmNvbTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMqmvfMOna/+\nr0V3d3hpGPz5hesAAJRZjJCjsQr5ly8LodIfcPRSz+p5N8ui6ct8lyOmGLmiVzKn\n6h+On4ilNnd2inIqBRcyFlU4YFyBqq9+FZdR64gEr2CVX8xDz5bMFymLZJoCDnKg\nzq6LAvhQv/2NIkSRuLI09phKhMwQkAzFaOx0Q1kkmNnJYSf81dF1lbTVAAEHsxMK\n+4dGECQCYFsfkrpk4wVBnaIdr7JLsrOHbbdLK8Ks/TxVNw20FOvuKZzR28lFZ2ro\nWY7S3s+x6mNZk4zhmTkBFXR747q7IVqj+Un3BU2G5/2TZ6LCJ+8m3WPD+9gzMHdf\nNwDftNqTuMkCAwEAAaOCAkwwggJIMA4GA1UdDwEB/wQEAwIFoDAdBgNVHSUEFjAU\nBggrBgEFBQcDAQYIKwYBBQUHAwIwDAYDVR0TAQH/BAIwADAdBgNVHQ4EFgQUtd2w\n7gkV6EYKUVTrXLPbKNpIc1UwHwYDVR0jBBgwFoAUFC6zF7dYVsuuUAlA5h+vnYsU\nwsYwVQYIKwYBBQUHAQEESTBHMCEGCCsGAQUFBzABhhVodHRwOi8vcjMuby5sZW5j\nci5vcmcwIgYIKwYBBQUHMAKGFmh0dHA6Ly9yMy5pLmxlbmNyLm9yZy8wHQYDVR0R\nBBYwFIIGcjMuY29tggp3d3cucjMuY29tMEwGA1UdIARFMEMwCAYGZ4EMAQIBMDcG\nCysGAQQBgt8TAQEBMCgwJgYIKwYBBQUHAgEWGmh0dHA6Ly9jcHMubGV0c2VuY3J5\ncHQub3JnMIIBAwYKKwYBBAHWeQIEAgSB9ASB8QDvAHYAQcjKsd8iRkoQxqE6CUKH\nXk4xixsD6+tLx2jwkGKWBvYAAAF/fuSxLwAABAMARzBFAiAIRlYnASUhCU7HHhnL\nvHeJ3wbSaJjlKyb+XA+uN1Q/NQIhALHf5oJtIV9rR8+E609k0tR8xyGH4B9SBz7g\nzSdv+qHlAHUARqVV63X6kSAwtaKJafTzfREsQXS+/Um4havy/HD+bUcAAAF/fuSx\ncAAABAMARjBEAiAKFkMCFKOo/b4FZ1BEX5czc52yavX7S+1d7BEcGfV0DgIgCOvQ\nC2DzbQTmC16xsYuhv8X+uylxRiD1M5f8dbkcwjwwDQYJKoZIhvcNAQELBQADggEB\nAJ0Jm/xPtGGY0SbSoNKHg7rd6dq+p21rDQS06QcCI4PxpyZy1ajTLm0Cru5akm95\nKcGooxTOysMUZ8o/91chFM8yyFOdVgGoeMAEm0qZz6Mbj3FOgwdeZtP9QQZGXpDy\nf/WDuYZnZPkTFAZwDE5mvGkF0gfCfEp/TV9INJ82OsvAIR6g23wFGPn0StgUDUfC\nfvjzohb01tAp1/2ds2w4sdyl7bB2TMOyfwgllvxBfDSZloL6df4E8wi7Y9Lobca7\nwKd75N1i8bNI4OAsACrs3nB8DIi4R9PKRITFtpsfFOdqLjnFWMKFL4sbcc3M4yea\nWHG8M+mH64sx3rTHzZmF65s=\n-----END CERTIFICATE-----",
  "corda.group.truststore.tls.0" : "-----BEGIN CERTIFICATE-----\nMIIFHTCCBAWgAwIBAgISA3oME5BKdlKjaDetWNzchMLCMA0GCSqGSIb3DQEBCwUA\nMDIxCzAJBgNVBAYTAlVTMRYwFAYDVQQKEw1MZXQncyBFbmNyeXB0MQswCQYDVQQD\nEwJSMzAeFw0yMjAzMTIxNTA5NTBaFw0yMjA2MTAxNTA5NDlaMBExDzANBgNVBAMT\nBnIzLmNvbTCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMqmvfMOna/+\nr0V3d3hpGPz5hesAAJRZjJCjsQr5ly8LodIfcPRSz+p5N8ui6ct8lyOmGLmiVzKn\n6h+On4ilNnd2inIqBRcyFlU4YFyBqq9+FZdR64gEr2CVX8xDz5bMFymLZJoCDnKg\nzq6LAvhQv/2NIkSRuLI09phKhMwQkAzFaOx0Q1kkmNnJYSf81dF1lbTVAAEHsxMK\n+4dGECQCYFsfkrpk4wVBnaIdr7JLsrOHbbdLK8Ks/TxVNw20FOvuKZzR28lFZ2ro\nWY7S3s+x6mNZk4zhmTkBFXR747q7IVqj+Un3BU2G5/2TZ6LCJ+8m3WPD+9gzMHdf\nNwDftNqTuMkCAwEAAaOCAkwwggJIMA4GA1UdDwEB/wQEAwIFoDAdBgNVHSUEFjAU\nBggrBgEFBQcDAQYIKwYBBQUHAwIwDAYDVR0TAQH/BAIwADAdBgNVHQ4EFgQUtd2w\n7gkV6EYKUVTrXLPbKNpIc1UwHwYDVR0jBBgwFoAUFC6zF7dYVsuuUAlA5h+vnYsU\nwsYwVQYIKwYBBQUHAQEESTBHMCEGCCsGAQUFBzABhhVodHRwOi8vcjMuby5sZW5j\nci5vcmcwIgYIKwYBBQUHMAKGFmh0dHA6Ly9yMy5pLmxlbmNyLm9yZy8wHQYDVR0R\nBBYwFIIGcjMuY29tggp3d3cucjMuY29tMEwGA1UdIARFMEMwCAYGZ4EMAQIBMDcG\nCysGAQQBgt8TAQEBMCgwJgYIKwYBBQUHAgEWGmh0dHA6Ly9jcHMubGV0c2VuY3J5\ncHQub3JnMIIBAwYKKwYBBAHWeQIEAgSB9ASB8QDvAHYAQcjKsd8iRkoQxqE6CUKH\nXk4xixsD6+tLx2jwkGKWBvYAAAF/fuSxLwAABAMARzBFAiAIRlYnASUhCU7HHhnL\nvHeJ3wbSaJjlKyb+XA+uN1Q/NQIhALHf5oJtIV9rR8+E609k0tR8xyGH4B9SBz7g\nzSdv+qHlAHUARqVV63X6kSAwtaKJafTzfREsQXS+/Um4havy/HD+bUcAAAF/fuSx\ncAAABAMARjBEAiAKFkMCFKOo/b4FZ1BEX5czc52yavX7S+1d7BEcGfV0DgIgCOvQ\nC2DzbQTmC16xsYuhv8X+uylxRiD1M5f8dbkcwjwwDQYJKoZIhvcNAQELBQADggEB\nAJ0Jm/xPtGGY0SbSoNKHg7rd6dq+p21rDQS06QcCI4PxpyZy1ajTLm0Cru5akm95\nKcGooxTOysMUZ8o/91chFM8yyFOdVgGoeMAEm0qZz6Mbj3FOgwdeZtP9QQZGXpDy\nf/WDuYZnZPkTFAZwDE5mvGkF0gfCfEp/TV9INJ82OsvAIR6g23wFGPn0StgUDUfC\nfvjzohb01tAp1/2ds2w4sdyl7bB2TMOyfwgllvxBfDSZloL6df4E8wi7Y9Lobca7\nwKd75N1i8bNI4OAsACrs3nB8DIi4R9PKRITFtpsfFOdqLjnFWMKFL4sbcc3M4yea\nWHG8M+mH64sx3rTHzZmF65s=\n-----END CERTIFICATE-----"
}
```

## Register MGM
Replace `<registration context>` with the context block from the previous step.  
Replace `<holding identity ID>` with the ID obtained before.
```
curl --insecure -u admin:admin -d '{ "memberRegistrationRequest": { "action": "requestJoin", "context": "<registration context>" } }' https://localhost:8888/api/v1/membership/<holding identity ID>
```
This should return a successful response with status `SUBMITTED`. You can check if your MGM was onboarded successfully by performing a lookup.  
Replace `<holding identity ID>` with the ID obtained before. 
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/members/<holding identity ID>
```
This will return the MGM's member info, indicating successful registration.

## Export group policy for group
Once the MGM is onboarded by following the above steps, the MGM can export a group policy file with the connection details of the MGM. The following endpoint outputs the full contents of the `GroupPolicy.json` file that should be packaged within the CPI for members.
```
curl --insecure -u admin:admin -X GET https://localhost:8888/api/v1/mgm/{holdingidentityshorthash}/info
```





