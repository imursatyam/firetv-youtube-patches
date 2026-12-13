# Fire TV YouTube Patches

Experimental, unofficial Morphe patch that removes ads in Amazon's YouTube app for Fire TV.

- App: com.amazon.firetv.youtube, tested on 25.50.r1.v197.0 only
- Add to Morphe Manager: https://github.com/imursatyam/firetv-youtube-patches
- [**Add to Morphe**](https://morphe.software/add-source?github=imursatyam/firetv-youtube-patches)

## How it works
A small filter inside the app decrypts www.youtube.com traffic on the TV, including your signed-in requests,
removes ad data and adds a script to the TV page. A new certificate is created on your device each time you patch.

## Notes
- Patch again about once a year, when the certificate expires.
- Never share your patched APK. It contains your private key.
- Blocking ads goes against YouTube's terms. Use at your own risk.
