# CarePal - Medicine Reminder

CarePal - Medicine Reminder is a mobile-first app for managing medication and supplement routines, recording daily responses, and reviewing progress. It is designed for users in Malaysia and India, with an English interface and timezone-aware scheduling.

## Links

- **Live app:** [carepal-medicine-reminder.lovable.app](https://carepal-medicine-reminder.lovable.app)

## Features

### Accounts and sign-in

- Login-first entry, with a visible username after signing in.
- Email and password account creation, with email confirmation disabled for new accounts.
- Password criteria shown during sign-up, including a live minimum-length indicator.
- Clearly visible bold red messages for incorrect passwords and rejected account requests.
- Show/hide password controls on login, sign-up, and password reset fields.
- Password reset by email (account emails remain available; recurring report emails have been removed).
- Return to login after account creation or logout, with cached account data cleared on logout.
- Account deletion from Settings.

### Today

- View medication and supplement items scheduled for the current day in your timezone.
- Mark items **Taken** or **Skipped**.
- See daily progress and pending, taken, skipped, or missed responses.
- Weekly items appear only on their selected days.
- An empty-state button takes new users to Routine to add their first item.

### Routine

- Add and edit time slots, including their labels and reminder times.
- Add and edit medication or supplement items with a name, dose note, and time slot.
- Choose **Daily** or **Weekly** frequency, with selected weekdays for weekly routines.
- Delete individual items or entire time slots through an in-app confirmation dialog.
- Deleting a time slot also removes its active items from the routine while preserving historical reports.

### Prescription scanning

- Use **Scan prescription** to take a prescription photo on a supported phone.
- Extract medication and supplement names, dose notes, timing, and available schedule details using AI.
- Review the results, edit names, dose notes, and time slots, and select which items to add.
- Nothing is saved to the routine until the user confirms.
- Photos are downscaled for processing and are never stored.

Scanning can misread printed or handwritten information. Always compare results with the original prescription. CarePal - Medicine Reminder does not verify doses or provide medical advice. Scanning requires a signed-in account and an available AI service.

### Reminders and phone notifications

- Timezone-aware reminder scheduling for daily and selected-weekday routines.
- Configure **1–5 reminders per slot** and an interval of **1–120 minutes**.
- Notification permission is requested during signup or login when the browser permits it.
- A manual notification setup option remains available if permission is denied or the preview blocks the request.
- Firebase Cloud Messaging supports registered-device push notifications and authenticated response actions.
- Unanswered scheduled items are processed into missed responses after the reminder window.

Push notifications require browser permission, a supported device, and completed Firebase configuration. Real-phone delivery still needs validation outside the embedded preview; automatic permission approval is not possible.

### Reports

- View **Daily**, **Weekly**, and **Monthly** routine summaries.
- Compare taken, skipped, missed, and pending totals and the percentage taken.
- Reports use the account timezone and the same scheduled days as reminders.

### Settings and installation

- Manage timezone, reminder count, reminder interval, and phone notification setup.
- Log out or delete the account.
- Add CarePal - Medicine Reminder to a phone’s home screen through the browser’s installation options.
- Mobile-first, single-column layout with Today, Routine, Reports, and Settings navigation.
- White, teal, and dark-gray styling, system fonts, and touch-friendly controls.

Home-screen installation does not provide offline operation. The dedicated Firebase messaging worker handles notifications; it does not cache the app for offline use.

## Privacy and scope

- Account routines and responses are private and owner-scoped.
- Only the account information and data needed for timezone, routines, reminders, response logs, and push registration are collected.
- Sample views, where available, are illustrative only and never save data to an account.
- Prescription photos are used only for extraction and are not retained.
- No ads or third-party trackers.
- Version 1 does not include caregiver sharing, drug-interaction checking, location tracking, PDF exports, symptom tracking, voice-note conversion, recurring email reports, or WhatsApp reminders.

CarePal - Medicine Reminder supports routine tracking; it is not a substitute for advice from a doctor or pharmacist.

## Technology

- React 19 and TypeScript.
- TanStack Start and TanStack Router for application pages and authenticated server functions.
- TanStack Query for account data and cache management.
- Vite for development and builds.
- Tailwind CSS v4, shared UI controls, and Lucide icons.
- Lovable Cloud for authentication and private database storage.
- PostgreSQL routines for timezone-aware scheduling, response logs, and reports.
- Firebase Cloud Messaging for phone notifications.
- Lovable AI Gateway for prescription extraction.

Automated tests cover account flows, scheduling rules, reminder behavior, deletion, and prescription-to-routine conversion. Device-specific push delivery must also be tested on a real phone.

## Configuration and publishing

- Manage authentication, private data, secrets, and connected services through Lovable.
- Firebase push setup requires its web configuration, public VAPID key, and private messaging credentials in the managed connection—not in source code.
- Keep private keys, service credentials, and account session tokens out of the repository.
- Publish from the Lovable editor to make development changes available at the live link above.

Built with [Lovable](https://lovable.dev).
