# My Modern Life Planner 2027

A glass-style planner that brings together the DSA year plan, the 2027 backend growth plan and the code reading practice, from 22 Dec 2026 to 31 Dec 2027.

Open it at https://richakhatod.github.io/life-planner-2027/

- Everything you tick or type is saved in your browser.
- To keep your Mac, iPad and iPhone in step, press **Set up sync** at the top of the page and paste a GitHub classic token that has only the `gist` permission. The planner then saves to a secret gist on your account.

## Live sync with Firebase (optional)

For changes to show on your other devices within a second or two, paste your Firebase web app settings into `firebase-config.js` (instructions are inside the file). Once that file has settings, the sync button asks you to sign in with the email and password of the user you added in Firebase Authentication, once on each device. Your Firestore rules should only let a signed-in user read and write `planners/{their uid}`.
