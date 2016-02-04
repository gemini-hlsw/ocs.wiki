# OSX Signing

Since OSX 10.7.3 a feature called [Gatekeeper](https://en.wikipedia.org/wiki/Gatekeeper_(OS_X)) restrict running or installing applications in OSX. Applications should be signed by a valid Apple Developer Certificate to exist on the Mac App Store and for applications freely distributed, signing is recommended since the user gets a warning otherwise. In same cases corporate policy may completely forbid the installation of unsigned applications in OSX

## OCS Applications

On the OCS we have 3 applications that are released for OSX in the form of a DMG: PIT, OT and QPT. The PIT case is particularly important as it is released externally where there is no control of the security policy. We want these dmgs to contain signed applications

## Obtaining the certificate

