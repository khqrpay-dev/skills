# Going live

1. In the ABA Merchant app, create a *Payment Link* in KHR or USD with an open amount, then connect it in *Store settings*. You can create live keys only after that. Once KHQRPay knows which ABA account the link pays into, *Store settings* shows the last 4 digits of its merchant ID.
2. Create a `kp_live_` key and a *Live* webhook endpoint, and give your server the new endpoint’s signing secret.
3. Make a real $0.01 payment from end to end before you open to customers. On Free, this first real payment also lifts a new account’s lower daily limit of unpaid live QRs.

The optional *Try a real payment* button on Overview creates a real QR for $0.10 or 100 KHR when your ABA link allows it. Scan it, confirm the recipient in your banking app and choose *Back to dashboard*. If KHQRPay recorded a scan without confirmation, check the deposit in ABA before collecting again. A dashboard payment only checks your ABA connection. Test your own website checkout separately.

The setup checklist follows your store, ABA connection, first live QR and first payment. Open any pending payment and wait for bank confirmation. If a check was interrupted, verify the deposit in ABA before collecting again. After your first payment, *Next customer* opens a fresh amount form when the store is ready. Opening the form creates no QR.

- **Pausing.** Pausing the store in *Store settings* stops live payments only: live creates return `400 payment_link_disabled` (“The store’s payments are paused. Turn them back on in Store settings.”). Test payments keep working.
- **Checking the ABA recipient.** Every new live QR must identify the receiving account. If it is unreadable or differs from the saved account, KHQRPay refuses the QR with `400 payment_link_disabled`. A matching QR clears the warning. If you intentionally changed accounts, check the recipient in ABA, then sign in again and reconnect the link in *Store settings*. The warning stays if the account still can’t be verified. Test payments keep working.
- **The ABA rail.** KHQRPay drives your ABA payment link through ABA’s own web checkout, not an official API, and ABA can change it at any time. On 22 Oct 2026 ABA moved that checkout API from pwapp.ababank.com to link.payway.com.kh/api and renamed variables in the link page; KHQRPay was updated the same night. If live creates fail with `payment_provider_error`, retry with the same Idempotency-Key, and contact support if it continues.

From the account menu, open *Security* to review the last 90 days of security activity. End an unfamiliar session or sign out all other sessions. Sign in again if asked before copying a live webhook signing secret or changing the ABA recipient.

In *Store settings → Store access*, invite someone to one store. A *Client* can view live payments and manage payment links. *Finance* can view live payments and export up to 20,000 of the newest payments for a selected month in Phnom Penh time. Neither role can access owner secrets, billing or *Payment health*.

For live issues, owners can check *Payments → Payment health*. The [status page](https://khqrpay.dev/status) shows shared service issues. Check your ABA records to confirm an individual transfer.

For AI tools: every docs page is listed in [llms.txt](https://khqrpay.dev/llms.txt).
