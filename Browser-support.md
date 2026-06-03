# Browser support
In this page, I'll cover the browser support for the browsers that I've tested

## Note
Versions from 0.1.0 to 0.2.2 will not be tested on many browsers because it was only available locally.

I'll test the latest version only for most browsers.

Support tag:

✅: Fully supported

🟨: Partially supported

❌: Not supported

Any version between the two fully supported versions should be fully supported too.
***
## Simplified list

Neuro-sama Soundboard should work on every browser from 2016 and newer.
- Chrome 49+
- Firefox 52+
- Safari 10+ (not tested yet)
- Safari for iOS 10+

Neuro-sama Soundboard Legacy works on older browsers, as long as it supports TLS 1.2.
- Chrome 29+
- Firefox 24-26*, 27+
- Safari 7+ (not tested yet)
- Safari for iOS 5+
- Internet Explorer 9-10*, 11

\* TLS 1.2 is off by default.

***
## Chrome (and all chromium based browsers)
### ✅ Version 147 (latest)
Fully supported

### ✅ Version 49 (Windows XP)
Fully supported (Version 0.1.0 - 0.1.9; Version 1.3.3 and above)

Subtitles and Background Switcher doesn't work, audio plays fine (Version 1.3.2)

Not supported (Version 0.2.0 - 1.3.1)

### ❌ Version 29 - 48
Not supported, page loads

**Note:**

- Any version below Chrome 29 will not load because it lacks TLS 1.2 support

***
## Firefox
### ✅ Version 52.9.0 ESR (Windows XP)
Fully supported (Version 1.3.2 and above)

### ❌ Version 48.0 (Windows XP)
Fully supported, but page refuses to load

### ❌ Version 40.0 (Windows XP)
Not supported, page refuses to load

**Note:**

- '-webkit-text-stroke' is incompatible with Firefox 47 and below, and is turned off by default in Firefox 48

- Any version below Firefox 24 will not load because it lacks TLS 1.2 support

- Versions below 52 requires the root certificate to be updated for the website to load

***
## Internet Explorer
### ❌ IE 11 (Windows Phone 8.1)
Not supported, page loads

### ❌ IE 9 (Windows Phone 7.8)
Not supported, page refuses to load

**Note:**

- TLS 1.2 on IE 8 to 10 is not enabled by default. You need to enable it for it to load

- Any version below IE 8 will not load because it lacks TLS 1.2 support

***
## Safari
### ✅ Version 17.6
Fully supported, but text is too bold

### ❌ Version 5.1.7 (Windows XP)
Not supported, page refuses to load

**Note:**

- I currently don't have any Macs running old MacOS, so I cannot determine which version is supported or not yet

- Any version below Safari 7.0 will not load because it lacks TLS 1.2 support

***
## Safari for iOS
### ✅ iOS 18.7.7
Fully supported (Version 1.2.3 and above)

### ✅ iOS 14.6
Fully supported (Version 1.3.4 and above)

### ✅ iOS 12.5.7
Fully supported (still laggy), but there is a bug in the iframe part, which overflows the page (Version 1.3.3 and above)

Fully supported, but laggy (Version 1.2.x - 1.3.2)

### ✅ iOS 10.3.3
Fully supported (still laggy), but there is a bug in the iframe part, which overflows the page (Version 1.3.3 and above)

Fully supported, but laggy (Version 1.2.x - 1.3.2)

Quicksand font defaults to slim because `font-weight: 600;` is not supported

### ❌ iOS 9.3.2
Not supported, page loads

Quicksand font defaults to slim because `font-weight: 600;` is not supported

### ❌ iOS 8.4.1
Not supported, page loads

Quicksand font defaults to slim because `font-weight: 600;` is not supported

### ❌ iOS 6.1.3
Not supported, page loads

There is a massive gap between the title and the buttons

Quicksand font defaults to slim because `font-weight: 600;` is not supported

### ❌ iOS 5.1.1
Not supported, page loads

There is a massive gap between the title and the buttons

Quicksand font defaults to slim because `font-weight: 600;` is not supported



**Note:**

- Any version below iOS 5.0 will not load because it lacks TLS 1.2 support