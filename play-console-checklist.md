# Google Play Console Notes

These notes are a practical checklist for IELTS Vocabulary Coach store setup.
They are not legal advice. Keep the Play Console answers consistent with the
current app binary and the public Privacy Policy.

## URLs

- Privacy Policy:
  `https://burakbayar95.github.io/ielts-vocabulary-coach-legal/privacy/`
- Support:
  `https://burakbayar95.github.io/ielts-vocabulary-coach-legal/support/`
- Account deletion:
  `https://burakbayar95.github.io/ielts-vocabulary-coach-legal/account-deletion/`

## Ads

Recommended answer: No, the app does not contain ads.

Reason: the current app does not include AdMob or another third-party
advertising SDK and does not show third-party ads.

If ads are added later, update the app binary, Privacy Policy, and Data safety
answers before release.

## App access

The app requires login for the main learning experience. Provide reviewer
access using the reusable QA/test account in Play Console App access. Do not
commit test credentials to any repository.

## Content rating

Suggested category: Education.

Current app characteristics:

- No violence, gambling, dating, sexual content, or location sharing.
- No public user-generated content feed.
- Optional typed sentence feedback is private to the signed-in user.
- Not designed for children.

Answer the questionnaire based on the exact prompts shown by Play Console.

## Target audience

Recommended positioning: IELTS learners, not children.

If Play Console asks for age groups, avoid selecting child-directed groups
unless the product, privacy policy, content, and compliance process are changed
for children.

## Data safety

Current app data categories to review in Play Console:

- Personal info: email address, name if provided by social sign-in, user IDs.
- App activity: app interactions, learning progress, quiz results, review
  activity, daily study statistics.
- User-generated content: typed sentences submitted to optional AI sentence
  feedback features.
- Diagnostics/technical processing: only if the final build adds crash or
  analytics SDKs. The current codebase does not include Crashlytics or an
  advertising analytics SDK.

Current app practices:

- Data is encrypted in transit.
- Users can request account and data deletion in app and on the public
  account-deletion page.
- Data is not sold.
- Data is not used for third-party advertising.
- Service providers include Firebase/Google Cloud and DeepSeek for optional
  server-side AI sentence feedback.

## Sensitive categories

Recommended answers for the current build:

- Government apps: No.
- Financial features: No.
- Health: No.
- COVID-19/contact tracing: No.
- News: No, unless Play Console classifies educational content differently in a
  later prompt.

## Package name

Android package name:

`com.ielts_vocabulary_coach`

Use this exact package name when creating the Android Google OAuth client with
the EAS/Play signing SHA-1.
