BD Diamond Top Up — Starter App

এই ZIP-এ একটি responsive installable web-app/PWA UI starter আছে।
চালাতে:
1) ZIP extract করুন।
2) index.html ব্রাউজারে খুলুন অথবা static hosting-এ deploy করুন।
3) Android-এ HTTPS hosting থেকে Chrome menu > Install app / Add to Home Screen ব্যবহার করুন।

গুরুত্বপূর্ণ সীমাবদ্ধতা:
- এটি frontend starter/demo; production-ready commerce system নয়।
- bKash payment চালু নেই। bKash Merchant API approval, backend server, credentials, callback verification এবং production testing প্রয়োজন।
- Admin screen preview-only; কোনো আসল authentication বা database নেই।
- Customer login, wallet credit, order fulfilment, admin approval, audit logs এবং diamond delivery API এখনো backend-এ implement করতে হবে।
- কোনো API secret, merchant password, OTP বা bKash PIN frontend-এ রাখবেন না।
- আগে চ্যাটে প্রকাশিত admin password আর ব্যবহার করবেন না; নতুন শক্তিশালী password ব্যবহার করুন।

Production backend-এ বাধ্যতামূলক:
* server-side admin authentication + password hashing + MFA
* bKash create/execute/verify flow; server-side payment status verification
* idempotency, webhook/callback validation, transaction logs
* database-backed orders/wallet ledger; client-side balance কখনো বিশ্বাস করবেন না
* authorized Free Fire diamond supplier integration
