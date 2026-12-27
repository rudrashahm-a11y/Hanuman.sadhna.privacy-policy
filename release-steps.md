# From upload to production

## Before you start

You need a Google Play developer account, the privacy policy address from [README.md](README.md), and an email address that may be shown to the public. Google requires a contact email and prints it on the store page. The privacy policy sends people to that same address, so use one that you read.

Version 1.0.1 has not yet been tried on a real phone. Install it on at least one before inviting testers: `release/hanuman-sadhana-1.0.1.apk`. Try the recitation with the screen off, the morning alarm, a reminder, a greeting card, and a story read aloud.

## 1. Create the app

| Field | Value |
| --- | --- |
| App name | Hanuman Sadhana: Bhakti |
| Default language | English (India), or Hindi |
| App or game | App |
| Free or paid | Free. A free app cannot be made a paid one later |

Google also asks you to accept its declarations and Play App Signing. Read those yourself before accepting.

## 2. Fill in the app's details

Use [console-answers.md](console-answers.md) for **App content** and [store-listing.md](store-listing.md) for the store page.

## 3. Upload the app

Upload `release/hanuman-sadhana-1.0.1.aab`. Do not upload 1.0.0, which has no privacy policy inside the app. The APK is only for installing by hand.

| | |
| --- | --- |
| Version | 1.0.1, version code 2 |
| Android versions | 8.0 (API 26) and newer |
| Target | Android 16 (API 36), the level Google has required since 31 August 2026 |

Every later upload needs a higher `versionCode` in `android/app/build.gradle`.

**Release notes:**

```
<en-IN>
First version. Hanuman Chalisa with meaning, more prayers, jaap mala, vows, puja, stories, temples and a festival calendar. Works without internet.
</en-IN>
<hi-IN>
पहला संस्करण। अर्थ सहित हनुमान चालीसा, अन्य पाठ, जाप माला, संकल्प, पूजा, कथाएँ, मंदिर और पर्वों का कैलेंडर। बिना इंटरनेट भी चलता है।
</hi-IN>
```

The Console rejects notes in a language that your store page does not have. Remove the part you do not use.

## 4. Run the closed test

This applies to **personal** developer accounts created after 13 November 2023. At least 12 testers must stay opted in for 14 days in a row before you can apply for production. Someone who leaves early does not count, so invite 15 to 20.

1. Under **Testing**, **Closed testing**, create a track and add the testers' Google email addresses as a list. Keep that list in the Console, not on GitHub.
2. Send testers the opt-in link. Each must open it, accept, and install the app from Google Play.
3. Ask them to use the app during the two weeks: recite with the screen off, set a reminder, count a mala, share a card.
4. Write down what they tell you and what you change. Google asks about both.

## 5. Apply for production

On the **Dashboard**, choose **Apply for production**. Google usually answers within seven days.

These answers about the app can be prepared now:

| Question | Answer |
| --- | --- |
| Who is it for? | Hindi and English readers who recite the Hanuman Chalisa and other prayers to Hanuman, many of them older people who want large letters and few buttons. It also has five picture stories for children aged 6 and up, to hear or read with their family |
| How does it help them? | It puts nine texts, their meanings, a recitation track, a counting mala and reminders in one app that works without internet, advertisements or an account |
| Expected installs in the first year | Your own honest estimate |

These can only be answered from the real test, so fill them in afterwards. Do not write them in advance.

| Question | Your notes |
| --- | --- |
| How easy was it to find testers? | |
| How did testers use the app, and did they use all its features? | |
| Did they use it the way you expect real users to? What was different? | |
| What feedback did you get, and how did you collect it? | |
| What did you change because of the test? | |
| How did you decide that the app is ready? | |

## Checklist

- [ ] App tried on a real phone
- [ ] Privacy policy address opens in a private window
- [ ] Target audience set to ages 6 and up
- [ ] Every item under App content completed
- [ ] Foreground service video recorded and linked
- [ ] Store listing, icon, banner and pictures uploaded
- [ ] Public contact email added
- [ ] 1.0.1 bundle uploaded to the closed test
- [ ] 12 or more testers opted in for 14 days in a row
- [ ] Applied for production

Google's pages: [testing requirement](https://support.google.com/googleplay/android-developer/answer/14151465), [setting up an app](https://support.google.com/googleplay/android-developer/answer/9859152), [target API level](https://developer.android.com/google/play/requirements/target-sdk).
