English Spur Institute - Final Production Package
================================================

Included inside this ZIP:
- index.html                (Main responsive bilingual website)
- logo.png                  (Official logo)
- sk.png                    (Founder portrait)
- audio/sec_*_bn.wav        (10 Bengali section-wise auto audio guides)
- audio/sec_*_en.wav        (10 English section-wise auto audio guides)

Before uploading to GitHub Pages, place these 3 existing files in the same folder:
1. live-class.mp4           (Your final compressed hero live class video)
2. SOVAN KAPRI GOOGLE PAY.jpg (Your Google Pay QR image for the Donation section)
3. certificate.html         (Your existing Certificate portal page)

Firebase Live Visitor Counter Rule (Firestore -> Rules):
  match /site_stats/{docId} {
    allow read, write: if true;
  }

Linking back from external web apps without showing Splash Screen:
  Use: index.html?skipSplash=1  (or index.html#home)
