# Nashik Kumbh Mitra — Version 1.0

ही पहिली PWA वेबसाइट आवृत्ती आहे. Android आणि iPhone वर ब्राउझरमधून उघडता येते; समर्थित ब्राउझरमध्ये Home Screen वर जोडता येते.

## महत्त्वाचे
- हे सरकारी किंवा अधिकृत कुंभमेळा अॅप नाही.
- अधिकृत स्नान तारखा, स्थानिक हेल्पलाइन, वाहतूक, पार्किंग, गर्दीची माहिती स्वतःहून भरू नका. प्रशासनाकडून पडताळूनच प्रकाशित करा.
- 112 हा भारताचा आपत्कालीन क्रमांक आहे.
- Lost & Found साठी व्यक्तींची वैयक्तिक माहिती सार्वजनिकपणे पोस्ट करण्याची सुविधा या आवृत्तीत नाही.

## वेबसाइट मोफत प्रकाशित करण्याची पद्धत (GitHub Pages)
1. संगणकावर ZIP Extract करा.
2. github.com वर खाते तयार करा / Sign in करा.
3. New repository निवडा. नाव `nashik-kumbh-mitra` ठेवा आणि Public निवडा.
4. Add file → Upload files निवडा.
5. या फोल्डरमधील सर्व फाइल्स (index.html, style.css, app.js, manifest.json, sw.js, icon.svg) अपलोड करून Commit करा.
6. Repository → Settings → Pages उघडा.
7. Build and deployment मध्ये `Deploy from a branch` निवडा.
8. Branch `main`, folder `/ (root)` निवडा आणि Save करा.
9. काही मिनिटांनी Pages मध्ये दिसणारी वेबसाइट लिंक उघडा.

## मोबाईलवर Install
- Android: Chrome मध्ये लिंक उघडा → ⋮ → Install app किंवा Add to Home screen.
- iPhone: Safari मध्ये लिंक उघडा → Share → Add to Home Screen.

## भाषा / माहिती बदलणे
`app.js` मधील `copy` या भागात मराठी, हिंदी आणि English मजकूर आहे.
`index.html` मध्ये ठिकाणे व नकाशा लिंक आहेत.
नवीन ठिकाण जोडण्यापूर्वी पत्ता व माहिती पडताळा.

## मर्यादा
ही static MVP आवृत्ती आहे. Admin login, cloud database, real-time crowd tracking, push notifications, live user-submitted lost-and-found आणि verified official data feed यात समाविष्ट नाहीत. त्यासाठी पुढील टप्प्यात सुरक्षित backend आणि प्रशासन/सेवा प्रदात्यांची परवानगी आवश्यक असेल.
