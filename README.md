# Vibe coding security checklist

Imagine you’ve just added a “Remind everyone” button to a booking app. You open a preview, click it, and get a little green message that says **42 reminders sent.**

Who got those emails?

The preview had its own URL. It also had a copy of last week’s bookings and the same email account as the live app.

That’s the kind of mix-up this checklist is for. Pick the feature you’re about to ship. Follow one ordinary action, like sending a reminder, all the way from the button to the person who feels the consequences.

## Eight launch essentials

Copy these into a private issue or use the [release record](RELEASE-RECORD.md). Tick a box when you can say how you know it’s done. If you’re guessing, leave it open.

- [ ] **I know which build is going live.** Match the production domain to the deployment you reviewed. Write down the last working build. If this release changes the database, check whether the old build can still use it.
- [ ] **Private keys stay on the server.** A browser can ask your server to send a reminder. It doesn’t need the email provider’s secret key. If you shipped a private key, revoke it, replace it and redeploy.
- [ ] **Everything in the public build belongs there.** A CSV you used to populate a demo can ship alongside the logo. Keep spreadsheets, local settings and database exports out of the folders your host publishes.
- [ ] **The server knows whose data this is.** Say a photographer works for two studios. When they export bookings for Studio A, the server should include only that studio’s bookings, even though the photographer belongs to both.
- [ ] **Permissions match people’s current jobs.** A seasonal helper can check guests in. Should they also be able to refund a booking or download the guest list? Decide that on the server and remove access when the job ends.
- [ ] **Private files have a plan.** A venue photo belongs on the public site. A signed contract belongs in private storage. Decide who can download it, how large it can be and when you’ll delete it.
- [ ] **An error won’t leave personal details in the logs.** For a failed reminder, a booking ID and an error code usually tell you enough. Leave out the message body, sign-in links, credentials and payment details.
- [ ] **I can explain why we’re ready to ship.** Record the build, who reviewed it and what’s still uncertain. If you can’t tell where those 42 emails would go, keep the reminder feature off.

## Choose your stack

Skip the tools you don’t use. If you use several, pay attention to what passes between them.

### Where you build and deploy

- **Lovable** · You removed a demo page in the editor. Make sure the published version on your custom domain includes that change before you share the link.
- **Bolt** · Your demo starts with a workspace full of sample bookings. Keep the script that creates them out of the production setup.
- **v0** · A prototype often needs a pretend signed-in user to make the screens look right. Replace that sample profile with the current user’s account before connecting real data.
- **Replit** · If you switched the workspace to a test inbox, check the deployed app’s email settings separately. Write down which inbox each environment uses.
- **Vercel** · Give previews their own data and route outgoing mail to a test inbox. If someone forwards a preview link, who else can open it?

### Data and payments

- **Supabase** · A booking calendar needs to show that 3 pm is taken. It doesn’t need to show who booked it. Keep public availability separate from guest details and reflect that split in your row-level policies.
- **Firebase** · Your app stores a contract in Cloud Storage and its title in Firestore. Review the rules for both in the project you’re deploying. Realtime Database has its own rules too.
- **Stripe** · A customer buys 100 credits. If the same payment notification arrives twice, their balance should still go up by 100. Have the server verify payment and record which purchase it already credited.

### If you’ve added an AI feature

A “summarize this booking” button probably needs the trip notes. Does it need the guest’s phone number or the door code? Send only the fields the feature needs. Set a spending limit and decide what the user sees when you hit it.

## What a useful release note looks like

> **Hold the reminder button.** Preview build 184 still uses the live mail account. Sam will switch previews to the test inbox before Friday’s demo. The calendar changes can ship with reminders disabled.

> **Ready on build 186.** Sam sent two fictional bookings through the preview. Both messages landed in the test inbox. The production mail settings stayed the same.

These are illustrative examples. Keep your own notes private, especially if they link to logs or customer records. A completed checklist covers the decisions you wrote down. It can’t guarantee the whole app is secure.

---

Maintained by MischiefStack, the team behind Sigil. [Suggest a correction](CONTRIBUTING.md).
