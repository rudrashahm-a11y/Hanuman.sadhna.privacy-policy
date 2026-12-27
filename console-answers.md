# Play Console answers: App content

In the Console, open **Monitor and improve**, then **App content**. The answers below describe version 1.0.1 as it was built. The person who submits them is responsible for them, so read each one first. The wording on screen may differ a little from the wording here.

## Short answers

| Declaration | Answer |
| --- | --- |
| Privacy policy | The `github.io` address of `index.html` |
| Ads | No, the app does not contain ads |
| App access (sign-in details) | All functionality is available without special access |
| Content rating | See [below](#content-rating) |
| Target audience and content | Ages 6 and up, see [below](#target-audience) |
| Data safety | No data collected, no data shared, see [below](#data-safety) |
| Advertising ID | No, the app does not use an advertising ID |
| Government apps | No |
| News | No, this is not a news app |
| Financial features | My app doesn't provide any financial features |
| Health | My app doesn't provide any health features |
| Foreground service | Media playback, see [below](#foreground-service) |
| Exact alarm | Nothing to declare, see [below](#permissions) |

Google asks every developer to complete the health and financial forms, even when the app has no such features.

## Data safety

| Question | Answer |
| --- | --- |
| Does your app collect or share any of the required user data types? | **No** |

The form then goes to the preview, because the questions about encryption and deletion are asked only after a "Yes". The store page will say that no data is collected and none is shared.

Why this is correct:

- Google counts data as collected when it leaves the phone. Settings, chant counts, vows and saved verses are kept only in the app's own storage.
- The release contains no advertising, analytics or crash-reporting library, and no Firebase.
- The two online features, the shared counter and the darshan list update, are switched off in this build because no address is set for them.
- A greeting card leaves the app only when the user picks another app to send it to. Google does not count a transfer the user starts, and expects, as sharing.
- Live darshan and temple directions open YouTube and Google Maps. Maps receives the name of the temple, not the user's location.

One point Google's page does not cover: Android's own backup may copy the app's data to the user's Google account, if the user has backup turned on. The developer cannot see that copy. The nearest rule on the page says that data a user stores in their own cloud account, which the developer never receives, need not be declared. The privacy policy mentions the backup openly.

Accounts: the app has none, so no account deletion address is needed.

## Target audience

Complete the privacy policy, ads and app access first. Google asks for those before this section.

| Question | Answer |
| --- | --- |
| Target age groups | Tick **6–8, 9–12, 13–15, 16–17, 18 and over**. Leave "5 and under" empty |
| Does the app contain ads? | No |
| Could the store listing appeal to children? If asked | Yes. The app has picture stories for children |
| Teacher Approved programme, if offered | Optional. It is an extra review and is not needed to publish |

The app is mainly for adults and teenagers who pray daily, and it also has five stories that its home screen describes as "Picture stories for children, to hear or read". These age groups match version 1.0.1 as it was built, so the app needs no change.

Because children are included, Google's Families policy applies and Google may check the app more closely. This is how 1.0.1 stands against its main points:

| Point in the policy | In this app |
| --- | --- |
| Ads shown to children must come from approved ad networks | There are no ads |
| Do not send advertising or device identifiers from children | It sends none, and has no advertising ID permission |
| Say what information is collected from children, including by libraries | None is collected. The privacy policy says so under "Children" |
| Libraries must be suitable for children | There is no advertising, analytics or social library |
| Protect children who chat or share inside the app | There is no chat, account or social feature. Cards go through the phone's own share menu |
| Content must be suitable for children | Mild battles from mythology, with no blood in the pictures. See Content rating |

Two buttons lead out of the app, to YouTube for live darshan and to Google Maps. The pages read for this document do not mention such links. If a reviewer objects to them, that is the first thing to change.

Google also expects apps for children to follow the children's privacy laws of each country where they are offered. If you are unsure about a country, ask someone qualified there.

## Content rating

Enter an email address that you read, since the rating body (IARC) writes to it. Choose the category for apps that are not games and not social or communication apps. Google's page does not list the questions, so this table goes by topic.

| Topic | Answer | Reason |
| --- | --- | --- |
| Violence | Yes, mild and mythological, if the form asks about any violence or fantasy violence | The prayers and stories tell of battles with demons, an arrow that wounds Lakshman, and the burning of Lanka. The pictures are drawn and show no blood or injury |
| Frightening content | Mild, if asked | A giant demoness opens her mouth in one story. Some prayers mention ghosts and demons |
| Sexual content or nudity | No | |
| Bad language | No | |
| Drugs, alcohol, tobacco | No | |
| Gambling, real or simulated | No | |
| Users can talk to each other or share content inside the app | No | Cards are sent through other apps |
| Shares the user's location with others | No | The app never asks for location |
| Digital purchases | No | |
| Web browser or search engine | No | |

Do not answer "no violence at all" to get a lower rating. Google can remove an app for describing its content wrongly.

## Foreground service

The release declares one type, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`. Google asks for a use, a description, the effect on the user, and a video.

**Use:** Media playback

**Description:**

```
The app plays audio for reciting prayers such as the Hanuman Chalisa. The user starts it by pressing Recite, the play button on a prayer, or the notification of a morning alarm they turned on. The service keeps the audio going when the screen is off or the user opens another app, and shows play and pause controls in the notification and on the lock screen. Playback never starts by itself when the app is opened.
```

**If the task is delayed by the system:**

```
The user presses Recite and expects the audio at once, because they recite aloud in time with it. A delay would leave them waiting in silence at the start of prayer.
```

**If the task is interrupted by the system:**

```
The audio would stop in the middle of a prayer when the screen turns off. Users often put the phone down and recite with closed eyes, or repeat a prayer 11 or 108 times, so an interruption breaks the recitation and they lose their place.
```

**Video:** you need to record this on a phone. About 30 seconds is enough:

1. Open the app and press **Recite** on the home screen, so that the audio starts.
2. Go to the phone's home screen. The audio goes on. Pull down the notifications to show the controls.
3. Lock the phone, wake the screen, and show the controls on the lock screen while the audio goes on.
4. Press pause.

Many phones stop screen recording when they lock, so film step 3 with a second phone. Upload the video to YouTube as **Unlisted**, or to Google Drive with viewing open to anyone who has the link, and paste the link.

## Permissions

These are all the permissions in the 1.0.1 release. The privacy policy explains the same ones in plain words.

| Permission | Why the app has it | Console form |
| --- | --- | --- |
| `INTERNET` | Android's web view needs it to show the app's pages | None |
| `VIBRATE` | A small vibration for each bead | None |
| `POST_NOTIFICATIONS` | Reminders. Asked for only when the user turns one on | None found |
| `RECEIVE_BOOT_COMPLETED` | Sets the reminders again after a restart | None found |
| `WAKE_LOCK` | Reminders and audio while the screen is off | None found |
| `SCHEDULE_EXACT_ALARM` | The morning alarm at the chosen minute. The user must allow it in Android's settings, and without it the alarm may come a little late | None |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Audio while the screen is off | Yes, above |

Google restricts a different permission, `USE_EXACT_ALARM`, to alarm and calendar apps. This app does not have it. If the Console asks about exact alarms all the same, use this text:

```
The user can turn on a daily morning alarm for prayer and choose the minute at which it rings. The app asks for the permission only when the user turns the alarm on. If it is refused, the alarm still works but may be a little late.
```

## Google's pages

- [User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311)
- [Data safety form](https://support.google.com/googleplay/android-developer/answer/10787469)
- [App content](https://support.google.com/googleplay/android-developer/answer/9859455)
- [Target audience](https://support.google.com/googleplay/android-developer/answer/9867159) and [Families policy](https://support.google.com/googleplay/android-developer/answer/9893335)
- [Content ratings](https://support.google.com/googleplay/android-developer/answer/9859655)
- [Foreground services](https://support.google.com/googleplay/android-developer/answer/13392821)
- [Sensitive permissions, including exact alarms](https://support.google.com/googleplay/android-developer/answer/16558241)
- [Health](https://support.google.com/googleplay/android-developer/answer/14738291) and [financial](https://support.google.com/googleplay/android-developer/answer/13849271) declarations
