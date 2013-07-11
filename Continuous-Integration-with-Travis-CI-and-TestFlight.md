This page describes the process for configuring Travis CI to build the OneBusAway iPhone app with an Ad Hoc Distribution Certificate and private key then deploy the binary to beta testers via TestFlight.

## Integrate Travis CI with Github

1. Visit [travis-ci.org](https://travis-ci.org)
1. Select the 'Sign in with Github' link in the top-right of the page
1. Sign in to your Github account
1. Grant permission for Travis CI to access your Github repositories
1. View [your profile](https://travis-ci.org/profile)
1. Locate the onebusaway-iphone repository in the list of repositories
	If you don't see the repository in the list, select the 'Sync now' button
1. Select the On/Off switch next to onebusaway-iphone to enable CI for the repository

Travis CI will monitor enabled repositories for a filed named .travis.yml at the root of the repository. This file describes the build configuration and scripts to run for a project.

## Security Concerns

When [distributing beta apps](https://developer.apple.com/library/ios/documentation/IDEs/Conceptual/AppDistributionGuide/TestingYouriOSApp/TestingYouriOSApp.html) to testers, Apple recommends creating a new distribution certificate and new provisioning profile. If the certificate is comprimised then it can be revoked without affecting other apps.

Travis CI needs an Apple issued developer identity (which consists of a certificate and private key) to codesign an iOS app and expects the identity to be stored in the Github repository. To protect sensative data, Travis CI provides a tool with a pair of private and public RSA keys which can be used to encrypt environment variables in the .travis.yml config file. Encrypted enviroment variables will be decrypted by Travis CI when building the project. The developers of Travis CI would like to allow its users to upload certs and sensative info via the web UI instead of storing them in a public Github repro, but they haven't had time to develop the feature. If anyone is interested in helping the Travis CI project, please refer to [this comment](https://gist.github.com/johanneswuerbach/5559514#comment-859267).

According to Apple's [Best Practices for Maintaining Certificates and Provisioning Profiles](http://developer.apple.com/library/ios/#documentation/IDEs/Conceptual/AppDistributionGuide/MaintainingCertificatesandProvisioningAssets/MaintainingCertificatesandProvisioningAssets.html), "you should protect your private key as you would an account password. If someone else has your private key, they may be able to impersonate you or might attempt to distribute an app that contains malicious code. Not only could that cause the app to be rejected, it could also mean your developer credentials could be revoked by Apple."

When exporting your developer identity in the steps below, choose a [randomly generated complex password](http://arstechnica.com/security/2013/07/how-elite-security-ninjas-choose-and-safeguard-their-passwords/) using lower and upper letters, numbers, and symbols with a high character count (~24) for better protection against brute-force attacks. Don't try to remember this password since it will only be used by Travis CI to decrypt the private key in the repository when building. In the steps below, the password will be encrypted and stored in .travis.yml. When Travis CI builds your app, [add-key.sh](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/add-key.sh) will import your developer identity (using the encrypted password in .travis.yml) into a temporary keychain on the OS X VM running on Travis CI. After building is complete, [remove-key.sh](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/remove-key.sh) will remove and delete the keychain from the OS X VM.

If your certificate is comprimised or suspected to be comprimised, you can revoke it and request a new one in Xcode 5 or via your Apple [developer account certificate list](https://developer.apple.com/account/ios/certificate/certificateList.action).

## Configure build for Travis CI

Travis CI needs to know the Common Name of the distribution certificate and the provisioning profile UUID. These will be added to .travis.yml while exporting the certificate and provisioning profile, so keep the file handy.

Basic .travis.yml config:

	---
	language: objective-c
	before_script:
	- ./scripts/travis/add-key.sh
	after_script:
	- ./scripts/travis/remove-key.sh
	after_success:
	- ./scripts/travis/testflight.sh
	env:
	  global:
	  - APPNAME="OneBusAway"
	  - 'CERT_NAME="CERT_COMMON_NAME"'
	  - PROFILE_UUID=PROVISIONING_PROFILE_UUID

1. Copy .travis.yml to the root of the repository
1. Create subfolders in root of repository: scripts/travis/profile
1. Copy scripts to scripts/travis: [add-key.sh](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/add-key.sh), [remove-key.sh](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/remove-key.sh), and [testflight.sh](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/testflight.sh).
1. Copy certificate to scripts/travis: [Apple Worldwide Developer Relations Certification Authority](https://github.com/neophit/onebusaway-iphone/blob/master/scripts/travis/apple.cer)

### Export Developer Identity

Your Developer Identity is stored in a Keychain on your Mac.

1. Open Keychain Access
1. In the Category pane, select All Items
1. In the search field type, 'Distribution'
1. Select the iPhone Distribution certificate for your developer account
1. Hold ⌘ and select the iOS Distribution private key for your developer account
1. With both items selected, select File>Export items...
1. In the Save As sheet,
    1. Save As: dist
    1. Where: {local repository}/scripts/travis/
    1. File Format: Personal Information Exchange (.p12)
    1. Select Save
    1. Password: Type a strong password
    1. Verify: Type password again
    1. Select OK
1. Before closing Keychain Access, open the Distribution certificate and copy the Common Name under Details.
1. Modify .travis.yml
    1. Replace CERT_COMMON_NAME with the Distribution certificate's Common Name

### Export Provisioning Profile

1. Open Xcode
1. Select Window>Organizer
1. Under Library in the left navigation pane, select Provisioning Profiles.
1. Select the provisioning profile for the OneBusAway app
1. Select Export at the bottom of the window
1. In the Save As sheet,
    1. Save As: Keep default UUID as name. Copy the UUID so you can paste it in a step below.
    2. Where: {local repository}/scripts/travis/profile/
    3. Select Save
1. Modify .travis.yml
    1. Replace PROVISIONING_PROFILE_UUID with the copied UUID

### Add encrypted environment variables to .travis.yml

The TestFlight Upload API requires two tokens: team and app. The team token can be found on the [Edit Team Info](https://testflightapp.com/dashboard/team/edit/) page. The app token can be found on the [App Token Settings](https://testflightapp.com/dashboard/applications/695584/token/) page. Please keep these tokens private. If KEY_PASSWORD contains specials characters, you can enclose it in single quotes or escape the special characters with a single \ character.

1. Open Terminal
1. Execute: gem install travis
1. cd to local repository
1. Execute: travis encrypt "KEY_PASSWORD=YOUR_KEY_PASSWORD" --add
1. Execute: travis encrypt "TEAM_TOKEN=TESTFLIGHT_TEAM_TOKEN" --add
1. Execute: travis encrypt "APP_TOKEN=TESTFLIGHT_APP_TOKEN" --add
1. cd scripts/travis
1. Make the scripts executable so they can run on Travis CI, execute: chmod a+x *.sh

## Commit

1. Add .travis.yml to your repo
1. Add ./scripts/travis/* to your repo
1. Commit