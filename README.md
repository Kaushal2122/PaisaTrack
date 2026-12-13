# PaisaTrack V1.1 — Android source project

## Included
- Green/white personal finance dashboard
- Manual credit/debit entry for UPI, cash, or other sources
- Credit and debit totals are tappable and open filtered transaction lists
- Monthly net savings (credits minus debits)
- Six-month credit/debit bar graph
- Person-wise lending/borrowing ledger with partial repayments
- Lending and borrowing excluded from income/expense savings calculations
- Optional notification-listener parser for bank/UPI transaction notifications
- Local-only storage using Android SharedPreferences JSON

## Build
1. Install Android Studio: https://developer.android.com/studio
2. Extract this ZIP.
3. Open the `PaisaTrack` folder in Android Studio.
4. Install Android SDK Platform 35 and use JDK 17.
5. Wait for Gradle Sync.
6. Connect Android phone with USB debugging enabled, or use an emulator.
7. Press Run to install.
8. To build an APK: Build > Build Bundle(s) / APK(s) > Build APK(s).
9. Debug APK path: `app/build/outputs/apk/debug/app-debug.apk`.

For a signed release APK: Build > Generate Signed Bundle / APK > APK. Create a signing key and keep it private and backed up.

## Automatic transaction notifications
- The app does not read the SMS inbox and does not request READ_SMS/RECEIVE_SMS.
- Tap the notification bell or "Set up notification access", then explicitly enable PaisaTrack in Android Settings.
- Detection works only if a bank/UPI app posts a transaction notification and the wording matches the basic parser.
- Notification access is powerful and sensitive. The parser stores only a short title and extracted transaction metadata, not the complete notification body.
- This is best-effort, not a 100% guarantee. Check detected entries against your bank statement.
- Do not use this as an authoritative bank ledger.

## Accounting behaviour
- Credit and debit are included in monthly net savings.
- Udhar given/received-back and borrowed/repaid are tracked in a separate ledger and are excluded from income/expense totals.
- This starter does not yet reconcile bank balances, support multiple accounts, edit/delete transactions, export reports, or sync/backup to cloud.
- All records are stored locally on this device. Uninstalling the app or clearing its data can remove records.
