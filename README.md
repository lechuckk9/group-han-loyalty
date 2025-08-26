# release

<!-- Consider adding the --obfuscate and --split-debug-info flags to obfuscate your Dart code to make it more difficult to reverse engineer. -->

<!-- Run flutter build ipa to produce an Xcode build archive (.xcarchive file) in your project's build/ios/archive/ directory and an App Store app bundle (.ipa file) in build/ios/ipa.  -->

> flutter build ipa

Then:
To upload to the App Store either:

1. Drag and drop the "build/ios/ipa/\_.ipa" bundle into the Apple Transporter macOS app
   https://apps.apple.com/us/app/transporter/id1450874784
2. Run "xcrun altool --upload-app --type ios -f build/ios/ipa/\_.ipa --apiKey your_api_key --apiIssuer your_issuer_id".
   See "man altool" for details about how to authenticate with the App Store Connect API key.
