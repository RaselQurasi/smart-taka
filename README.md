# Smart Taka

A bilingual (বাংলা / English), offline-first personal finance manager designed to open directly without registration.

## Run the app

For local development, run:

```bash
python -m http.server 8080
```

Open `http://localhost:8080` in a browser. For an installable PWA, publish the complete folder to an HTTPS static host. On Android Chrome, open the HTTPS URL and choose **Install app** or **Add to Home screen**. The app is responsive and works on desktop and mobile browsers.

## No account required

- No sign-up, login, email, phone number, or cloud account.
- No analytics, remote APIs, or cloud services are used by the app.
- Data is stored in local browser storage for this app origin/profile.
- Android and web instances do not sync automatically; use backup/restore to move data between devices.
- Clearing browser/site data or uninstalling can erase records. Export backups before changing devices or clearing data.

## Backups and security

- Normal JSON backup is readable and useful for portability.
- Encrypted backup uses AES-GCM with a PBKDF2/SHA-256 derived key. Keep the password safe; it cannot be recovered.
- The live local browser database is not encrypted by this starter. Protect the device with a screen lock.

## Reminders

The app checks due dates while open and can show browser notifications after permission is granted. It checks 7, 3, and 1 day before, on the due date, and once after a payment becomes overdue. Web browsers do not guarantee precise background notifications while the app/browser is fully closed or the device is offline. Dependable scheduled Android background notifications require a native Android build with a local-notifications plugin; this PWA starter does not claim that capability.

## Accounting behavior

- Opening account balances are not counted as income.
- Transfers change account balances but are not counted as income or expenses.
- Borrowed/lent principal changes account balances but is not counted as income/expense.
- Loan repayments and collections update loan balances separately from regular expense/income categories.
- Bill payments are recorded as expenses; partial bill payments are supported and do not advance the due date until the full amount is paid.
- For interest-bearing loans, enter the total amount expected to be repaid or collected. The app tracks payments against that total; it does not independently calculate compound interest.

## Release checklist

Before a public release, add automated tests, encrypted live database storage, edit/delete workflows for all record types, local account reconciliation, native Android scheduled notifications, and a signed Android package. This delivery is an installable PWA project, not a signed APK.
