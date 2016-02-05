# OSX Signing

Since OSX 10.7.3 a feature called [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(OS_X)) restrict running or installing applications in OSX. Applications should be signed by a valid Apple Developer Certificate to exist on the Mac App Store and for applications freely distributed, signing is recommended since the user gets a warning otherwise. In same cases corporate policy may completely forbid the installation of unsigned applications in OSX

## OCS Applications

On the OCS we have 3 applications that are released for OSX in the form of a DMG: PIT, OT and QPT. The PIT case is particularly important as it is released externally where there is no control of the security policy. We want these dmgs to contain signed applications

## Obtaining the certificate

Apple doesn't make it very easy to get a certificate, especially for applications not written with XCode, however after some digging a Developer ID certificate was obtained. To do this, Gemini ITS has a developer account and they can request a certificate. Note that certificates are valid for 5 years so this procedure may change by the time the current certificate expires:

* Login as the Team Agent onto [Apple Developer](https://developer.apple.com/), then go to MacApps -> Certificates -> Production

[[images/developer_cert1.png]]

* Select **Developer ID**

[[images/developer_cert2.png]]

* You must create now a CSR using the instructions

[[images/developer_cert3.png]]

* Now upload the CSR and submit

[[images/developer_cert4.png]]

* The certificate is ready and can be imported into the keychain (Note, at this stage only the Team Agent can import the key

[[images/developer_cert5.png]]

* From the **Keychain Access** the Team Agent can export the key in p12 format where you should set it a password

[[images/export_certificate.png]]