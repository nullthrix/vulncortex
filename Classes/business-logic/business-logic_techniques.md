# Business Logic — Techniques

92 step-by-step write-ups.

## Broken Access Control via Direct URL Navigation: Bypassing Premium Feature Restrictions

**Target:** Unnamed web-based AI video creation platform (SaaS)

1. Logged in with a free-tier account and hit the upgrade prompt shown when opening the Personal Avatars feature.
2. Used Burp Suite Match and Replace on the response body to change the subscription value from freemium to creator_v2_annual, which made Pro features including Personal Avatars render in the UI.
3. Noted the feature still failed when used, confirming the change only affected the frontend interface.
4. Searched Burp HTTP history and found the dedicated creation route /#/avatars/record/.
5. Navigated directly to /#/avatars/record/ in the address bar, which loaded the Personal Avatar creation workflow despite the free plan.
6. Completed the creation workflow and found more than the advertised limit of five Personal Avatars could be created.
7. Repeated the same direct navigation on a second free-tier account in a clean browser with no Match and Replace rules, and created more than five avatars again.
Root cause: Subscription tier, feature entitlement and usage limits are enforced only in the frontend; the backend never re-validates plan or quota.

> Source: https://medium.com/@aytha324568/broken-access-control-via-direct-url-navigation-bypassing-premium-feature-restrictions-6a190457ddfe

---

## From Shodan to an Unpaid Delivery: How a Chain of Weaknesses Led to Real-World Impact

**Target:** Unnamed e-commerce/retail company (Shodan-exposed IP leading to a retail UAT store)

1. Enumerated the target's external attack surface on Shodan and opened the IP address tied to its domain directly in a browser, reaching a fully functional application identical to the domain-hosted site.
2. At the OTP login prompt entered the predictable value 1234 and were granted access to the application on that IP.
3. Followed the e-commerce section, which redirected to a separate retail UAT environment, and logged in there with the same OTP 1234.
4. Started an order and chose the company's own payment option, which opened a page branded as a Razorpay Private Limited bank interface that described itself as a demo bank.
5. Marked the transaction successful on that demo bank page, then observed the store treat the order as paid.
6. Tracked the order through the store and Delhivery; a real physical product was delivered despite no genuine payment being collected.
Root cause: The store trusted a client-controlled payment result from a demo bank page instead of verifying the transaction server-side, on an internet-exposed UAT environment gated only by a static OTP.

> Source: https://medium.com/@gjethva10/from-shodan-to-an-unpaid-delivery-how-a-chain-of-weaknesses-led-to-real-world-impact-266a4ef00b1e

---

## A Webhook With No Memory: Replay and Forgery in a Payment Notification Endpoint

**Target:** Ferrier Commerce (online marketplace, name changed per program terms)

1. Captured a legitimate payment-status webhook from a real test transaction, including its X-Signature header.
2. Modified the body to {"orderId":"ORD-88213","status":"paid","amount":499.00} while leaving the original now-mismatched X-Signature attached, and POSTed it to /webhooks/payment-status.
3. The endpoint accepted it, marked the referenced order paid and released the digital goods, proving the signature was never cryptographically validated against the body.
4. Resubmitted an unmodified, genuinely signed payload ({"orderId":"ORD-88190","status":"paid","amount":29.99}) several minutes after it had already been processed once.
5. The endpoint processed it again as a new independent payment event, re-running fulfilment for the same order.
6. Replayed the identical captured payload multiple times, each replay triggering fulfilment logic again with no deduplication or idempotency check.
Root cause: The webhook endpoint accepted a signature header without verifying it against the payload and kept no record of previously processed events, so forged and replayed confirmations were both honoured.

> Source: https://medium.com/@t4nv1/a-webhook-with-no-memory-replay-and-forgery-in-a-payment-notification-endpoint-e4a4d1a11bdc

---

## How I Earned 252.60 USDC from an ENS Bug

**Target:** ENS Explorer (Ethereum Name Service)

**Severity/Bounty:** Medium / 252.60 USDC

1. Initiated a name transfer workflow in ENS Explorer for a domain where the owner had address update permissions but lacked resolver detachment permissions.
2. The UI disabled the ETH address update field with an incorrect explanation that it was not needed during resolver detachment, while the transaction planner still scheduled the ETH address update transaction.
3. Executed the transaction batch; the initial transaction updated the name's ETH payment address to the recipient, after which the subsequent ownership transfer failed.
4. Confirmed that the domain remained with the original owner while all incoming ETH payments to the name resolved to the recipient.
Root cause: Non-atomic multi-transaction execution sequence where payment destination records were modified prior to ownership transfer without rolling back or synchronizing state upon transfer failure.

> Source: https://medium.com/@anandvashishtha/how-i-earned-252-60-usdc-from-an-ens-bug-a31c8a253f5f

---

## Write-Up: How I Found a Business Logic Flaw That Permanently Orphaned Teams on a Developer Platform

**Target:** Private Developer Portal (HackerOne)

**Severity/Bounty:** High (CVSS 8.3)

1. Created a team where the authenticated user was the sole Owner and captured the user's membership ID via GET /api/v1/teams/{teamId}/members.
2. Observed that the web UI disabled the option for an Owner to change their own role or downgrade to Member when no other Owner existed.
3. Intercepted the role update request and sent a direct PUT request: PUT /api/v1/teams/{teamId}/members/{membershipId} with body {"role":"MEMBER"}.
4. The backend processed the downgrade with HTTP 200 OK, reducing the sole Owner to Member and leaving the team with zero Owners, irreversibly locking administrative management and billing settings.
Root cause: The backend API failed to enforce the business rule requiring at least one active Owner before processing membership role downgrades.

> Source: https://medium.com/@atefm5667/write-up-how-i-found-a-business-logic-flaw-that-permanently-orphaned-teams-on-a-developer-platform-6be675083192

---

## Apple HOF (July 2026): A Logic Flaw in iCloud Family Sharing

**Target:** Apple iCloud Family Sharing

**Severity/Bounty:** Apple Hall of Fame (July 2026)

1. Set up Account A as the sole Organizer and only member of an active iCloud Family Group.
2. From Account A, sent a Family Sharing invitation to Account B (a secondary email address managed by the same person).
3. On the iPhone currently signed into Account A, opened the Mail app and tapped 'Accept Invitation' from the email sent to Account B.
4. Accepted the system prompt asking to leave the current group and join; the system treated the secondary email as a distinct user joining, triggering a group dissolution workflow.
5. The Family Group permanently corrupted, revoking Organizer privileges, removing the Family Sharing UI, and causing infinite loading loops across devices.
Root cause: The invitation acceptance handler failed to correlate the device's primary signed-in Apple ID with group ownership when processing acceptance links from secondary email addresses.

> Source: https://medium.com/@anas-nady/apple-hof-july-2026-a-logic-flaw-in-icloud-family-sharing-b2400549fe2c

---

## Bypassing Payment Processes — When Checkout Logic Fails

**Target:** Generic (real-world payment bypass techniques with concrete patterns)

1. Map the full payment flow: Cart → checkout session → payment provider redirect → webhook/callback → order fulfillment → refund → cancellation.
2. Identify state-controlling parameters: success boolean, referrer header, callback URL — test if any decide order paid status.
3. Stale pricing attack: Start checkout (create pricing context for cart state A), go back and change cart to state B, return to checkout with same session — check if old price survives to final payment step.
4. Test success parameter manipulation: intercept payment callback, set success=true / paid=1 before the server processes it.
5. Verify the stale amount persists through the full order creation, not just the preview — many apps recalculate at the last step.
Root cause: Server reuses a pricing context (quote/checkout session) that was calculated against a previous cart state without recalculating at the final payment step; client-controlled state transitions are trusted.

> Source: https://medium.com/@raksharoot/bypassing-payment-processes-when-checkout-logic-fails-7eedc8c72c01

---

## How I Got Unlimited Office 365 Premium Memberships & Unlimited LinkedIn Premium Vouchers

**Target:** Microsoft 365 Education signup flow (reported to Microsoft, fixed after ~5 months)

1. Navigate to the Microsoft 365 Education offer page and sign up with test@redacted.edu — 12-month free trial activates.
2. Repeat signup using test+1@redacted.edu — verification email lands in the same inbox (test@redacted.edu), trial activates again.
3. Repeat with test+2@redacted.edu, test+3@redacted.edu, etc. — each sub-address triggers a new trial, all arriving in the same inbox.
4. Each activated trial also came with a LinkedIn Premium voucher, multiplying the impact.
5. Automate to generate unlimited trial accounts from a single .edu inbox.
Root cause: Microsoft's signup flow compared email strings without canonicalizing the local part (stripping the + tag) before enforcing the one-trial-per-user rate limit; RFC 5233 sub-addressing allows infinite unique string identities from a single inbox.

> Source: https://medium.com/@iamsecure1920/how-i-got-unlimited-office-365-premium-memberships-unlimited-linkedin-premium-vouchers-42ca4231e2af

---

## Critical Business Logic Vulnerability in E-commerce Checkout

**Target:** Undisclosed e-commerce platform (security assessment)

**Severity/Bounty:** Critical

1. Add a product to the cart normally.
2. Intercept the request and modify the quantity parameter to an excessively large value (e.g., quantity=1000000).
3. Backend accepts the value, recalculates order total without rejecting it, and allows the transaction to proceed to the payment gateway.
4. Observe inventory inconsistencies, oversized orders, and potentially incorrect financial calculations.
Root cause: No server-side maximum quantity validation, no stock availability check against quantity, no per-user order limits, and no final price recalculation sanity check before payment gateway handoff.

> Source: https://medium.com/@mehrankiya272/critical-business-logic-vulnerability-in-e-commerce-checkout-06c83f2ed0dc

---

## How I Identified a Potential Subscription Payment Enforcement Issue Despite Insufficient Funds

**Target:** Undisclosed SaaS application (bug bounty)

1. Trigger a payment attempt that fails due to insufficient funds — premium access remains active despite the failure.
2. Update the payment method with invalid bank account details — application accepts the update without immediate verification.
3. Observe that premium access persists through subsequent failed payment retry cycles.
4. Application only sends an email to update payment method but never enforces access revocation.
Root cause: Application granted premium access on intent to pay (payment method on file) rather than verified successful payment; subscription state was not synchronized with payment provider events; failed/pending payments were not distinguished from successful ones.

> Source: https://medium.com/@molapomanuel709/how-i-identified-a-potential-subscription-payment-enforcement-issue-despite-insufficient-funds-f4bb0a9dc46c

---

## Easy Logic Bugs — How I Bypassed Two "Unbypassable" Checks in Production Systems

**Target:** Major online retailer (e-commerce) + hotel booking platform (undisclosed, both real production systems)

**Severity/Bounty:** Medium (both)

Bug #1 — Discount That Wouldn't Die (E-commerce):
1. Add a qualifying item (€99.99) to cart and opt into a "20% extra deals" campaign — discount activates (min 2 items / €69 required).
2. Remove all but one item from the cart — a dialog appears warning the discount will be deactivated if you continue.
3. Instead of clicking Checkout from the cart (which triggers the dialog), type the checkout URL directly into the browser address bar.
4. No dialog fires, no eligibility check runs — checkout loads with the 20% discount still applied to a single €99.99 item.
5. Discount is baked into the server-side checkout session and survives full page reloads; proceed to payment.

Bug #2 — Cancelling the Non-Cancelable Booking (Hotel Booking Platform):
1. Create two bookings: Booking A (cancellable) and Booking B (explicitly non-cancelable, deadline passed).
2. Start a legitimate cancellation for Booking A — intercept the POST /api/.../cancelBooking?url=.../bookings/cancellation/[BOOKING_A] request.
3. Replace BOOKING_A with BOOKING_B in the intercepted request — same session, same auth.
4. Server responds: {"status":"Cancelled Booking"} — the non-cancelable booking is now cancelled.
Root cause (both): Eligibility/validity checks were enforced reactively at the UI interaction point (dialog click / normal flow), not structurally at the server endpoint that commits the state change; alternate paths to the same endpoint bypassed all validation.

> Source: https://medium.com/@ziad22mohammad/easy-logic-bugs-how-i-bypassed-two-unbypassable-checks-in-production-systems-2cdea7d56232

---

## How a Simple Business Logic Flaw Allowed Arbitrary Price Manipulation

**Target:** Undisclosed e-commerce / server hosting platform (authorized security assessment)

**Severity/Bounty:** Critical

1. Select a service and initiate checkout — intercept the POST /gateway/process request in Burp Suite.
2. Observe the request body: invoiceid=REDACTED&amount=4606800000&email=user@example.com&pay=Submit — the amount is sent directly by the client.
3. Modify the amount parameter to an arbitrary lower value: amount=50000.
4. Forward the modified request — server accepts it without validating whether the amount matches the actual balance due.
5. Payment gateway processes the manipulated amount; service is provisioned at the attacker-controlled price.
Root cause: Backend used the client-supplied amount parameter directly instead of retrieving the verified price server-side using the invoiceid; no server-side price validation or cross-check against the database record.

> Source: https://medium.com/@elahefahimi2004/how-a-simple-business-logic-flaw-allowed-arbitrary-price-manipulation-c40d554cdca0

---

## $5,800 for a Negative Number — Manipulating Checkout Totals Through Business Logic Alone

**Target:** "Cobalt Mercantile" (anonymized per program terms — real production e-commerce platform)

**Severity/Bounty:** $5,800

1. Add a product to cart — intercept POST /api/cart/items, change "quantity": 1 to "quantity": -3.
2. Server accepts negative quantity; cart page displays line-item total as -$146.97 (unitPrice × negative quantity).
3. Add a genuinely desired expensive item (e.g., $340) at normal quantity +1.
4. Add a cheap item (e.g., $9.99) at a large negative quantity (e.g., -35) to produce a -$349.65 line total — more negative than the $340 item.
5. Cart grand total becomes -$9.65 — proceed through checkout with a real payment method; server honors the net-negative total, confirming it does not recalculate at payment.
Root cause: Server calculated cart total by summing all line-item totals (unitPrice × quantity) without validating that quantity must be a positive integer; negative quantities produced negative line totals that offset positive ones; the net-negative total was trusted at the final payment step rather than being recalculated from a trusted price source.

> Source: https://medium.com/@t4nv1/5-800-for-a-negative-number-manipulating-checkout-totals-through-business-logic-alone-8d95bc737287

---

## I Verified One Email and Claimed Another's Invitation

**Target:** Undisclosed platform with circle/community invite system (bug bounty)

1. As circle owner, send an invitation to scriptjacker+pentester@gmail.com with Contributor role.
2. Open the invitation link — authentication service pre-fills the invited email but the field is editable.
3. Change the email field to scriptjacker+anotheremail@gmail.com (a different email the attacker controls) and proceed.
4. Verification code is sent to the alternate address, not the invited one — enter it and create a password.
5. Redirected back to the application — joined the circle as Contributor under the new alternate email, not the original invited email. Original invitation consumed. No warning or mismatch error.
Root cause: Invitation flow validated that a verification code was correct for the supplied email, but did not verify that the supplied email matched the email the invitation was sent to; the mapping between invitation token and expected recipient email was not enforced at the email-change step.

> Source: https://scriptjacker.medium.com/i-verified-one-email-and-claimed-anothers-invitation-5c372c83ba77

---

## Bypassing AI Quotas — How a Null Value Led to Infinite AI Generation on RebelMouse

**Target:** RebelMouse (content platform — authorized security assessment)

**Severity/Bounty:** Critical

1. Exhaust daily AI generation credits — server responds: HTTP 402 {"error":"Daily credit limit reached","dailyRemaining":-208}.
2. Intercept the POST /dashboard/api/properties/[ID]/pages/codex/runs request in Burp Suite.
3. Modify the orgId field to null or empty string: "orgId": null (or remove the field entirely).
4. Forward the request — server cannot resolve the orgId, skips billing deduction, and processes the AI prompt anyway.
5. HTTP 200 response — AI generation completes with no credit deduction; repeatable indefinitely.
Root cause: Fail-open design: billing deduction logic parsed the orgId to look up the organization's credit balance; when orgId was null/empty and parsing failed, the system skipped the billing check rather than blocking the request (should be fail-closed).

> Source: https://medium.com/@ziadabdo1255/bypassing-ai-quotas-how-a-null-value-led-to-infinite-ai-generation-on-rebelmouse-ebc56c386328

---

## Cart/Wishlist Exploitation

**Target:** N/A (reference: PATT)

1. Test the system by adding products in negative quantities, along with other products, to balance the total.
2. Try to add more of a product than is available.
3. Check if a product in your wishlist or cart can be moved to another user's cart or removed from it.
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Discount Code Feature Testing

**Target:** N/A (reference: PATT)

1. Try to apply the same discount code multiple times to assess if it's reusable.
2. If the discount code is unique, evaluate for race conditions by applying the same code for two accounts simultaneously.
3. Test for Mass Assignment or HTTP Parameter Pollution to see if you can apply multiple discount codes when the application is designed to accept only one.
4. Test for vulnerabilities from missing input sanitization such as XSS, SQL Injection on this feature.
5. Attempt to apply discount codes to non-discounted items by manipulating the server-side request.
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Methodology — Discount Code Feature Testing

**Target:** N/A (reference: personal KB)

1. Try to apply the same discount code multiple times to assess if it's reusable.
2. If the discount code is unique, evaluate for race conditions by applying the same code for two accounts simultaneously.
3. Test for Mass Assignment or HTTP Parameter Pollution to see if you can apply multiple discount codes when the application is designed to accept only one.
4. Test for vulnerabilities from missing input sanitization such as XSS, SQL Injection on this feature.
5. Attempt to apply discount codes to non-discounted items by manipulating the server-side request.

Root cause: N/A (reference technique, no target context)

---

## Methodology — Refund Feature Exploitation

**Target:** N/A (reference: personal KB)

1. Purchase a product, ask for a refund, and see if the product remains accessible.
2. Look for opportunities for currency arbitrage.
3. Submit multiple cancellation requests for a subscription to check the possibility of multiple refunds.

Root cause: N/A (reference technique, no target context)

---

## Methodology — Cart/Wishlist Exploitation

**Target:** N/A (reference: personal KB)

1. Test the system by adding products in negative quantities, along with other products, to balance the total.
2. Try to add more of a product than is available.
3. Check if a product in your wishlist or cart can be moved to another user's cart or removed from it.

Root cause: N/A (reference technique, no target context)

---

## Payment Bypass Techniques — URL Analysis

**Target:** N/A (reference: personal KB)

1. *Copy the URL**: Extract the URL from the parameter value.
2. *Independent inspection**: Open the copied URL in a separate browser profile and determine whether possession of the URL alone authorizes access, whether it expires, and whether it is bound to the correct user and order.

Root cause: N/A (reference technique, no target context)

---

## Payment Bypass Techniques — Parameter Manipulation

**Target:** N/A (reference: personal KB)

1. *Change parameter values**: Alter values such as _Success_, _Referrer_, or _Callback_, and also test amount, currency, quantity, product/order ID, discount, and shipping fields. A client-side `false` to `true` change must never mark an order paid.
2. *Remove Parameters**: Try removing certain parameters altogether to see how the system reacts. Some systems might have fallbacks or default behaviors when expected parameters are missing.

Root cause: N/A (reference technique, no target context)

---

## Payment Bypass Techniques — Cookie Tampering

**Target:** N/A (reference: personal KB)

1. *Examine Cookies**: Many websites store crucial information in cookies. Inspect these cookies for any data related to payment status or user authentication.
2. *Modify Cookie Values**: Alter the values stored in the cookies and observe how the website's response or behavior changes.

Root cause: N/A (reference technique, no target context)

---

## Payment Bypass Techniques — Response Tampering

**Target:** N/A (reference: personal KB)

1. *Intercept Responses**: Use tools to intercept and analyze the responses from the server. Look for any data that might indicate a successful transaction or reveal the next steps in the payment process.
2. *Modify responses**: Change the browser-visible response to simulate success. This should affect only presentation; fulfillment must wait for a verified server-to-server result. Also replay, reorder, duplicate, and omit callbacks/webhooks to test idempotency and state transitions.

Root cause: N/A (reference technique, no target context)

---

## Web3 Game Score Manipulation and Leaderboard Takeover via Client-Supplied Score

**Target:** Web3 browser game (bug bounty)

1. Play the web game with Burp capturing traffic; ignore the profile-update IDOR surface and watch the game API instead.
2. Map the flow: POST /matches with a gameId returns a matchId, and POST /finish ends the match.
3. Replay POST /matches with the gameId of a game and take the returned matchId.
4. POST /finish with that matchId and an arbitrary score - the server accepts the client-supplied score.
5. Repeat to place first on the global leaderboard.
Root cause: The game server trusted the score submitted by the client at the /finish endpoint instead of computing or validating it server-side from the match state.

> Source: https://aminudin.medium.com/breaking-the-game-score-manipulation-and-leaderboard-takeover-b3ab16d02060

---

## Account Deletion Without Password Verification (P4)

**Target:** Web application (redacted)

**Severity/Bounty:** P4

1. Go to account management and start the account-deletion flow.
2. Complete the prompts to the final step; no password or identity confirmation is requested.
3. Confirm deletion - the account is removed instantly, including from a hijacked or unattended session.
Root cause: The destructive account-deletion action was authorised only by the existing session, with no re-authentication.

> Source: https://medium.com/@cybershree/p4-bug-2-account-deletion-lacks-password-verification-a8633a00c9fc

---

## Permanent Comment Lock via Unvalidated reactions Parameter (Business Logic)

**Target:** Public bug bounty program (redacted)

1. Create a team, a board and an item; open the item's comment section.
2. React to a comment with Burp intercepting; the request carries a "reactions" parameter.
3. Replace the value with a random or unsupported value and forward.
4. Refresh the page - the comment section is permanently locked for every member, including the owner.
Root cause: The reactions endpoint wrote an arbitrary value into the comment state without validating it against an allowed set, leaving the thread in an unrecoverable state.

> Source: https://sayedv2.medium.com/business-logic-vulnerability-permanent-comments-lock-f118087967ba

---

## Business Logic Flaw — Unlimited Account Linking to a Single CEH Certification

**Target:** EC-Council iClass platform

1. Create an iClass account and link a CEHv12 certification to it.
2. Capture the certification-link request, then register additional accounts with new email addresses.
3. Link the same certification to each new account — the platform allows unlimited re-linking.
4. Result: unlimited accounts share one paid certification, bypassing licensing and access restrictions.
Root cause: The certification-linking flow never checked whether the certification was already bound to another account, so one certification could be linked to unlimited accounts.

> Source: https://medium.com/@salaheddine_kalada/breaking-down-my-bug-bounty-find-exploiting-ec-councils-iclass-platform-68bd9a6c8460

---

## Client-Supplied Plan Tier in Project Creation Grants Paid Plans for Free

**Target:** redacted.com (HackerOne / self-hosted programs)

1. Create a project and intercept the request in Burp.
2. Note the plan parameter: `"tier":"tier_free"`.
3. Change it to `"tier":"tier_pro"` (or `"tier":"tier_team"`, the $600/month plan) and send.
4. Confirm the project is created with the paid plan's features without payment.
Root cause: The project-creation request carried the plan in a client-controlled `tier` parameter and the server trusted it, granting paid plans for free.

> Source: https://aboalezz1.medium.com/my-first-and-easiest-bug-i-have-found-3b7daee5d2f9

---

## Promo-Code Validation Bypass via Response Manipulation During Business Signup

**Target:** business SaaS signup (bug bounty)

1. Start a business-account signup; the second step asks for company name, headcount and a promo code.
2. Submit any promo code and capture the request/response: `{"code":56801,"message":"BUSINESS_SIGNUP_COMPANY_DATA_INVALID_REQUEST", ... "Invalid promo code"}`.
3. In Burp, enable response interception for that request and rewrite the body to `{"code":0,"message":"OK"}`.
4. Forward the modified response — the client accepts it and signup completes without a valid promo code.
Root cause: The business-signup promo-code validation result was delivered in a JSON body the client trusted, so rewriting the error response to `{"code":0,"message":"OK"}` completed signup without a valid code.

> Source: https://anas0x1.medium.com/bypassing-promo-code-validation-via-response-manipulation-enabled-the-creation-of-a-business-3f926b19c0bb

---

## Username Policy Bypass by Adding an Undocumented Parameter to the Profile Update

**Target:** bug bounty program (profile settings)

1. Note the registration rules: special characters and numeric-only usernames are rejected, and the username-change option is disabled after signup.
2. Open the profile, change the bio, and intercept the profile-update request in Burp.
3. Add an undocumented `username` parameter with a value that violates the policy (e.g. `@@@` or `123`).
4. Forward the request — the server accepts it and the username changes, bypassing both the disabled UI and the policy.
Root cause: The profile-update handler bound an undocumented `username` parameter (mass assignment) without re-applying the registration-time username policy or the UI's disabled state.

> Source: https://medium.com/@mrcix/bypass-of-username-policy-breaking-the-rules-with-a-simple-trick-fcf7ce97925c

---

## Unsubscribe Token Not Bound to the Email Address — Anyone Can Unsubscribe Anyone

**Target:** newsletter platform (internship/job-alert emails)

1. Open a newsletter email and click its unsubscribe link with Burp capturing traffic.
2. The request carries two parameters: `email` and `token`.
3. Send it to Repeater and change only `email` to a second address you control, keeping the original token.
4. Forward — the second address is unsubscribed, proving the token is not tied to the email.
5. Repeat with an arbitrary address to show mass unsubscription (privacy/availability impact).
Root cause: The unsubscribe handler validated the token's existence but never checked that it belonged to the `email` parameter, so a token issued for one address could unsubscribe any address.

> Source: https://expl0it32.medium.com/how-i-uncovered-an-unsubscribe-exploit-while-checking-my-internship-applications-9661aacad8f9

---

## Account Deletion Resets the Cancellation-Charge Ledger ($250)

**Target:** HackerOne program (service-booking platform)

**Severity/Bounty:** $250

1. Make COD bookings and cancel them inside the 3-hour window — a INR 200 cancellation charge is attached to your next booking (INR 600 total after three).
2. Confirm the next booking requires pre-payment including the charges.
3. Delete your account from the profile settings: all previous bookings are removed and you are issued a NEW user id.
4. Create a new COD booking — no cancellation charges are applied.
5. Repeat the delete/re-register cycle to keep dodging charges (direct monetary loss to the platform).
Root cause: Cancellation charges were stored against the user id, and account deletion removed the bookings and the charge ledger while re-registration produced a fresh id, so the debt could be erased on demand.

> Source: https://vijetareigns.medium.com/delete-account-functionality-helped-me-earn-250-21baa23c4034

---

## Client-controlled verification flags bypassed email and study verification (EUR 300)

**Target:** Redacted education platform

**Severity/Bounty:** EUR 300

1. Add a second email / change the primary email and capture the request.
2. Notice the boolean parameters `activated` and `forStudentVerification` sent back as `false`.
3. Set both to `true` and resend; the extra address is immediately treated as verified and primary.
4. Same pattern on the study-information form: flip the hidden verification parameter to skip the manual management approval step.
Root cause: Verification state is accepted from the client as request parameters instead of being derived server-side from a completed verification workflow.

> Source: https://canmustdie.medium.com/break-the-logic-insecure-parameters-300-e655cc4fcc42

---

## Gift-card balance checker: Luhn card numbers plus unthrottled PIN brute force

**Target:** Retail gift-card balance website (redacted)

**Severity/Bounty:** Not stated

1. Gift cards can be checked online with card number + PIN; find a store whose checker has no CAPTCHA.
2. Buy two cards online so the numbers are generated consecutively, and compare: the numbers are card-length and differ in the last digits.
3. Test the numbers against Luhn's algorithm - they validate, so candidate numbers can be generated from any known number by incrementing and keeping only Luhn-valid ones.
4. Replay the balance request in Burp Repeater; send several wrong PINs and confirm there is no lockout or rate limit.
5. Script it: generate Luhn-valid card numbers from a known seed, brute-force the PIN space, and flag cards with a non-zero balance.
6. Report the missing throttling plus the predictable card-number space; note that CAPTCHA is the practical mitigation.
Root cause: The balance endpoint has no rate limit or lockout and the card numbers are Luhn-generated, so both the number space and the PIN space are brute-forceable.

> Source: https://medium.com/@claudio_moranb/gift-card-hacking-821d63a0b248

---

## Winning a corporate quiz by reading revealed answers and replaying the last question

**Target:** Telenet Business cybersecurity quiz

**Severity/Bounty:** Not stated

1. Play the quiz once and note that after each submission the correct answer is shown, and that multiple attempts are allowed with the same email.
2. Register with a second (fake) address, harvest all correct answers, then play the real attempt with the answers known.
3. Also note that the score is based on correctness plus reaction time - fast clicking with known answers wins.
4. Later, a colleague found that revisiting the page of the last question (via browser history/search) and clicking Next again incremented the score past the 2370 maximum.
5. Report both: answer disclosure + unlimited attempts, and the replayable final-answer step that lets a client re-submit score events.
Root cause: The quiz reveals the correct answer before the attempt is final, allows unlimited attempts, and accepts repeated score-submission requests for the final question, so the score is entirely client-driven.

> Source: https://mickeydebaets.medium.com/how-we-hacked-telenet-s-cybersecurity-quiz-958c1d3ee2ba

---

## Five plan-limit and broken-access-control bugs on a VDP (subscriptions, comments, maps)

**Target:** Private VDP (redacted)

**Severity/Bounty:** VDP (points, no cash)

1. Subscription tier: only the team owner/admin may change the plan - replay the plan-change request as a regular member and as a non-member; the server accepts it.
2. Comments: the UI hides edit/delete on other users' comments, but the endpoints accept any comment id - edit and delete another user's comment directly.
3. Pro-plan limits: the UI blocks creating a second map on the free plan, but the create-map API does not enforce the limit - create unlimited maps.
4. Duplicate maps: the duplicate action is admin-only in the UI; call it as a normal member and the map is duplicated.
5. Customisation: rename/edit/delete customisation is admin-only in the UI; the underlying requests succeed for any member.
6. Report each as a separate logic/BAC issue (or one chained report), with the UI restriction and the bypassing request side by side.
Root cause: Every one of these rules is enforced only by hiding UI controls; the corresponding endpoints trust the client's role and plan, so hidden actions are still callable.

> Source: https://0xm5awy.medium.com/how-to-find-business-logics-and-broken-access-control-bugs-a31c1a03ced4

---

## Invite link carried base64 user data, so the invite could be replayed to create unlimited accounts

**Target:** Private program (redacted) - invite-only registration

**Severity/Bounty:** Not stated

1. The app does not allow self-registration; request an account and receive an invite link: `https://redacted.com/invite=eyJmaXJzdE5hbWUiOi...`.
2. Base64-decode the `invite` value: it is JSON with your own registration data - `{"firstName":"...","lastName":"...","loginId":"you@example.com","inviteEmailTemplate":false}`.
3. Change `loginId` (and name) to another address, re-encode to base64 and open the link - the app accepts it and lets you set a password for that new identity.
4. Repeat to mint as many accounts as you want without a subscription or a fresh invite.
5. Report: the invite is a self-contained, unsigned token carrying the identity it creates.
Root cause: The invite token embeds the account details as plain base64 with no server-side record or signature, so the recipient can rewrite the identity and replay the invite arbitrarily.

> Source: https://medium.com/@sathvika03/interesting-find-on-the-invite-link-17cf5a46d747

---

## Price tampering through the amount parameter the server put in the payment response (₹3999 -> ₹3)

**Target:** Ed-tech company (redacted) - subscription checkout

**Severity/Bounty:** Not stated (reported, unfixed)

1. Pick the three-month subscription, click pay, and intercept the checkout request in Burp.
2. The request carries no amount - but the *response* contains an `Amount=` field that the client then uses to build the payment request.
3. Change `Amount=3999` to `Amount=3` in the intercepted response and forward it.
4. Choose card/banking on the payment page and pay: the payment succeeds for ₹3.
5. The account is upgraded to premium with three months of course access - the price is taken from client-controlled data.
Root cause: The server round-trips the price through the client (it is issued in the response and accepted back on the payment call) instead of recomputing it server-side from the chosen plan.

> Source: https://kumaragurubaran.medium.com/parameter-tampering-bug-3999-3-1c1e2c270fd2

---

## Any member could downgrade the workspace plan, deleting the whole team, their APIs and their accounts ($400)

**Target:** Private program (redacted) - /account/subscription

**Severity/Bounty:** USD 400

1. Set up three accounts: Owner, normal user A and normal user B, all in one workspace.
2. Manually walk every feature (Nuclei/aquatone found nothing) and visit `/account/subscription` as a normal user.
3. The Change plan / Downgrade controls are exposed to non-owners; the confirmation warns that work and teammates will be permanently deleted.
4. Click downgrade as the normal user: the entire workspace is wiped - all APIs (including payment APIs) deleted, and both A and B permanently deleted, not just removed from the workspace.
5. The Owner's dashboard shows the same deletion and their plan is downgraded, ending the paid trial.
6. Note the missing notification: admins get no email when workspace settings change, so the destruction goes unnoticed. Report the missing role check on the downgrade action plus the notification gap.
Root cause: The plan-downgrade action enforces no role check, and downgrading performs irreversible deletion of workspace data and member accounts rather than a reversible plan change.

> Source: https://medium.com/@h4ck3rp4tik/privilege-escalation-leads-to-deleting-other-users-account-and-company-workspace-access-control-7b709eb88ef

---

## Payment amount tampering on a government challan portal plus IDOR on the receipt download

**Target:** Ahmedabad Traffic Police online challan portal (India)

**Severity/Bounty:** Not stated (name credited in NCIIPC newsletter)

1. Look up a vehicle registered under the target RTO, open its pending challans and select them for payment.
2. Intercept the payment request and note the amount field being submitted.
3. Lower the amount to an arbitrary small value and forward: the server accepts it.
4. The SBI payment gateway then shows the manipulated amount (₹0 in the write-up) - the challan is cleared for free.
5. On the receipt page, intercept the download request: it carries a sequential receipt id.
6. Change `...9242` to `...9241` and the receipt of another citizen is returned - an IDOR on the receipt object.
7. Report both to NCIIPC/CERT-In with the tampered request and the neighbouring receipt as proof.
Root cause: The challan amount is accepted from the client request and passed to the gateway without server-side recomputation, and the receipt download trusts a sequential client-supplied id.

> Source: https://medium.com/@pavansaxena/payment-gateway-bypass-on-government-domain-8e0135c34185

---

## BigBasket cart tampering: fractional quantities accepted with a 400 and rounded up at checkout

**Target:** BigBasket (bigbasket.com) - cart increment API

**Severity/Bounty:** Not stated (Hall of Fame)

1. Add an item to the cart and intercept the quantity-change call: `POST https://www.bigbasket.com/xredactedx/c-incr-i/` with `{"prod_id":9999999999, "quantity": 1, ...}`.
2. Send a fractional quantity, `quantity: 0.01`. The API answers `400 Bad Request`, but refresh the cart - the quantity is 0.01 and the subtotal is recalculated as `item_price x item_quantity` (Rs 93 x 0.01 = Rs 0.93).
3. Push it further: `quantity: 0.0001` yields a value the backend treats as zero/free.
4. The client never re-validates, so the cart shows the tiny subtotal.
5. Continue to checkout: the reserve step converts the decimal quantity to the nearest whole number but keeps the slashed per-unit price, so the order is placed at the tampered total.
6. Report the logic flaw: the 400 response is cosmetic, the state change already happened, and the checkout rounding preserves the discount.
Root cause: The quantity endpoint rejects fractional values only in the response while still persisting them, and the checkout path rounds the quantity without recomputing the line total from the item price.

> Source: https://monish-basaniwal.medium.com/hacking-bigbasket-ethically-for-free-groceries-76a56cc905bd

---

## GetPocket premium for free: X-Forwarded-For 127.0.0.1 bypassed Stripe Radar on a zero-funds gift card

**Target:** GetPocket (Mozilla) - premium subscription checkout

**Severity/Bounty:** Not stated (free premium)

1. Register a normal free account (OAuth signup is fine) and open the premium checkout.
2. Use a payment card with no funds - Stripe Radar normally declines it as high-risk/abuse.
3. Intercept the checkout request in Burp, send it to Repeater, and add `X-Forwarded-For: 127.0.0.1` before forwarding.
4. The payment processor sees the request as coming from the application server itself (localhost), so its risk checks pass: `200 OK`, order confirmation email, account upgraded to premium.
5. Confirm the entitlement from the account page (premium features unlocked) and report the header-trust flaw.
Root cause: The payment integration trusts the client-supplied X-Forwarded-For header, so spoofing localhost makes the processor treat the charge as server-originated and skip its fraud checks.

> Source: https://medium.com/@querylab/bypass-premium-account-payment-getpocket-d813b249687c

---

## TransUnion identity verification skipped the SSN check when the input element was removed from the form

**Target:** TransUnion TrueIdentity (membership.trueidentity.com) - credit-report order flow

**Severity/Bounty:** Not stated (no program; reported via KrebsOnSecurity)

1. Walk the credit-report order flow: step 1 collects identity data (name, address, DOB), the next step asks for the last 4 digits of the SSN.
2. Open the SSN step and delete the SSN input element from the DOM (right-click -> Inspect -> Delete element), then press Submit.
3. The request that reaches the server no longer carries the SSN field - and the server accepts it, moving the user to step 2 (username/password creation) without any SSN verification.
4. Complete registration; step 3 offers identity verification by SMS/phone to the number entered on page 1, or knowledge-based questions (3 questions -> 1 correct, 4 -> 2 correct).
5. With name + address + DOB (widely available from data brokers) and the SMS option pointed at a controlled number, the flow yields the victim's full credit report.
6. Impact: the SSN factor - the main defence against identity theft - is optional, so anyone with basic PII can pull another person's credit file.
7. Report the missing server-side requirement (the field must be mandatory and validated, not just present in the rendered form).
Root cause: The SSN step is enforced only by the client-side form; the server accepts the next-step request without the SSN field, so identity verification degrades to name/address/DOB.

> Source: https://infosecwriteups.com/another-day-another-major-flaw-this-time-in-the-transunion-that-allows-bypassing-security-5c46ea82eae2

---

## Blocked user could still message: the block was enforced in the UI, not on the send endpoint

**Target:** HackerOne program (redacted) - gaming site DG chat

**Severity/Bounty:** Not stated (still open)

1. Register two accounts, A and B, and exchange one test message so you capture `POST` to the chat send endpoint (body contains the message text).
2. Block A from B's account - the UI now hides the conversation and refuses to send.
3. Replay the captured send request from A in Repeater with a new message text.
4. The response is `200 OK` and the message is delivered to B's inbox - the block is a client-side/UI state only.
5. Verify from B's account that the message arrived despite the block, and test the other direction plus other block-like features (mute, report, restrict) for the same gap.
6. Report the missing server-side block check on the send endpoint.
Root cause: The block relationship is enforced only in the client UI; the message-send endpoint never checks the block table, so a blocked user can keep messaging the victim.

> Source: https://medium.com/@rynex797/blocked-user-can-sent-messege-business-logic-flaw-hackerone-9f9d605b7b2f

---

## Premium API plan bypassed by replaying the web dashboard's own X-Api-Token and session token

**Target:** Redacted SaaS product - REST API with paid tiers

**Severity/Bounty:** Not stated

1. The product's API enforces a paid plan: calling the premium endpoints with your free API key returns a 401/403 telling you to upgrade.
2. Instead of attacking the API key, look at the app's own dashboard traffic - it calls the same endpoints, so it must pass the same check somehow.
3. Two extra headers appear in the dashboard requests: `X-Api-Token: <token>` and `X-Cookie: token=<session token>`, alongside the normal `Referer` and `Sec-Fetch-*` headers.
4. The `X-Api-Token` value is static per installation - copy it once and it keeps working.
5. For the session token, walk the login flow: `POST /session` with `{"username":..,"password":..}` returns `{"token":"..."}`. Log in with your own account and take that token.
6. Replay the premium endpoint with the free API key replaced by this header pair - the plan check is not applied to the dashboard's auth scheme.
7. Confirm the operation actually ran server-side (the action was performed), then report the dual authentication path: the entitlement check must be tied to the account, not to the token type used to reach the endpoint.
Root cause: The API applies its subscription/plan check only to the API-key authentication path, while the dashboard's alternative token pair (X-Api-Token + session token) reaches the same handlers unchecked.

> Source: https://arnavtripathy98.medium.com/bypassing-api-restrictions-for-fun-and-profit-c9ab746b67be

---

## Reversing a mobile-banking money transfer by swapping referenceNumber with destinationReferenceNumber

**Target:** Mobile banking app (redacted) - send money feature

**Severity/Bounty:** Not stated

1. Proxy the mobile app through Burp (install the CA, handle pinning if present) and log in with a valid account.
2. Walk the payment section and initiate a Send Money transfer to a second account you control, then intercept the confirmation request.
3. Read the fields: `referenceNumber` (the sender's account reference) and `destinationReferenceNumber` (the receiver's). The server uses these to decide direction and destination.
4. Swap the two values - put the destination reference into `referenceNumber` and vice versa - and forward.
5. The server answers `200 OK` with "Request Successful": the transaction direction is now inverted, i.e. money is pulled *from* the destination account *to* the sender.
6. Verify server-side: check both accounts' statements, then restore any state you changed.
7. Report the missing server-side binding of the direction to the authenticated session; both references must be validated against the caller's own accounts.
Root cause: The transfer direction and destination are derived from client-supplied reference fields instead of the authenticated session, so swapping them inverts the transaction and pulls funds from the target account.

> Source: https://medium.com/@rajauzairabdullah/the-inside-story-of-finding-a-reverse-transaction-vulnerability-in-a-financial-application-d73f9cd40f6f

---

## P1 paywall bypass: setting currentStep=BANKING_DASHBOARD in the onboarding API skipped the membership payment

**Target:** Private program (redacted) - my.example.com / api.example.com

**Severity/Bounty:** P1 (bounty not stated)

1. Register at `my.example.com`, submit the contact-details form and stop at the membership payment page (third-party checkout).
2. In Burp filter to `*.example.com` and study `api.example.com` traffic: the contact-details PATCH request and its response expose fields you never set.
3. Test whether you can write verification/entitlement fields directly (email verified, subscription active, SSN) - the API accepts them.
4. Find `PATCH api.example.com/history/update`, which tracks the onboarding step (`currentStep`). Send it to Repeater and submit a made-up step value.
5. The API replies with a verbose error listing the valid step sequence - `BANKING_DASHBOARD` is the post-payment state.
6. Set `newStep=BANKING_DASHBOARD`: the server accepts it, so the account is now past the paywall even though the UI still redirects to the membership page.
7. Report the client-trusted workflow state (plus the writable verification fields); it was triaged P1.
Root cause: Onboarding progress and account-verification flags are client-supplied values that the API writes without server-side validation, so setting the step to the post-payment state grants paid access for free.

> Source: https://medium.com/@mares.viktor/p1-vulnerability-by-bypassing-the-membership-payment-page-3289e09262c1

---

## Double-base64 price tampering: the server decoded the client's price and never re-read the product record

**Target:** Private bug bounty program - computer-parts shop

**Severity/Bounty:** Not stated

1. Buy a product and capture every checkout request.
2. The checkout body carries the price as a base64 value; decoding it once yields another base64 string, decoding again yields a plain number.
3. The server double-decodes that value and uses it as the price - it never looks the product up again.
4. Encode a new amount twice: `0` -> `MA==` -> `TUE9PQ==`, and substitute it in the request.
5. The order is accepted at the manipulated price.
6. Report the missing server-side price lookup and ownership check: encoding is obfuscation, not validation.
Root cause: The product price is taken from a client-supplied double-base64 value that the server decodes and trusts instead of re-reading the price from the product record.

> Source: https://amirbyte.medium.com/logical-flaw-lead-to-changing-price-of-any-product-2cdd6edf8aef

---

## PayU callback replay: a genuine successful payment response marked any pending order as paid

**Target:** Government utility payment portal (xyz.gov.in)

**Severity/Bounty:** Critical payment bypass (bounty not stated)

1. Make a small genuine payment (5 INR) and capture the success callback: `POST /PayCallBack.aspx` with `mihpayid`, `txnid`, `status=success`, `unmappedstatus=captured`, `net_amount_debit=5.06`, `mode=UPI`, `additionalCharges`, `hash=...` and the `field*` values.
2. Start a second order and cancel at the gateway; the browser posts to `/PayFail.aspx` with `status=failure`, `unmappedstatus=userCancelled`, hash still present.
3. Editing only the status fields on the fail request returns "Your Payment is failure" - the hash is validated over the parameter set, so a partial edit fails.
4. Replay the whole captured success callback instead: keep `mihpayid`, `txnid`, `addedon` and `hash` from the real payment, change the order-specific fields to the new unpaid order, and POST it to `/PayCallBack.aspx`.
5. The portal marks the second order as paid with no money moving. Repeat once more to prove it is not a one-off, and confirm the receipt/order state owner-side.
6. Report the missing binding between `txnid` and the order plus the absence of replay/idempotency protection, noting the gateway hash covers amount/status so the captured set had to be replayed intact.
Root cause: The portal trusted the payment-gateway callback parameters without verifying that the transaction belonged to the order being paid and without rejecting an already-consumed transaction ID.

> Source: https://amjadali110.medium.com/a-high-impact-payment-bypass-on-government-website-a-tale-of-business-logic-flaw-exploitation-b158feb7826a

---

## Chennai Metro: replaying a cheap encrypted fare response paid INR 8 for a INR 32 ticket, and ticket QR codes were IDOR

**Target:** Chennai Metro Rail online ticketing

**Severity/Bounty:** Critical (fare bypass + other passengers' tickets; reward not stated)

1. Book a metro ticket online and proxy the flow: every request and response body is encrypted, including the call that returns the fare for an origin/destination pair.
2. Book the cheapest journey (Thousand Lights -> Ag-DMS, INR 8) and keep that full encrypted fare response.
3. Start a booking for the expensive journey (Thousand Lights -> Ashok Nagar, INR 32) and replace the fare response with the saved cheap one just before the payment page loads.
4. The page accepts the lower fare and takes the payment; the ticket is then issued for the expensive route. Confirm at the gate by scanning and travelling - the discount is real server-side state, not just a UI effect.
5. Second bug in the same app: ticket history calls `GET /tickethistory/<ticketid>/qr`; increment/decrement the numeric `ticketid` to fetch other passengers' tickets and QR images.
6. Download a victim's freshest ticket for the same route and scan it before they do - the gate accepts the first scan, invalidating the original holder's QR. Report both issues; keep the IDOR proof to your own accounts where possible.
Root cause: The payment step trusted the encrypted fare blob without binding it to the selected route or order (a stale-response replay), and the ticket-history endpoint fetched QR codes by sequential ticket ID with no ownership check.

> Source: https://infosecwriteups.com/the-ticket-hack-free-travel-by-hacking-the-chennai-metro-rail-6ddaf5457ecf

---

## JioNews premium content was served to anyone through a base64-encoded id parameter, no Jio SIM and no login

**Target:** JioNews (India, news and live-TV application)

**Severity/Bounty:** High (premium content bypass)

1. During recon (Google dorking plus app recon) collect the share URLs of the app, e.g. `https://<tenant>.jio.com/s/1/apis?d=MSZpZD0yNDkwNw==`.
2. Decode the `d` parameter: base64 of `MSZpZD0yNDkwNw==` is `1&id=24907`, so the request really is `?d=1&id=24907` - the section id and the content id are plain integers behind an encoded wrapper.
3. Request the decoded form and the content is returned in full (live news channels, magazines, newspapers) although the app normally requires a Jio SIM or a login for premium sections.
4. Map the section ids: 1 = home, 2 = magazines, 3 = newspapers, 4 = videos, 5 = live TV; the live-TV form is `https://<tenant>.jio.com/s/1/5/<base64 id>`.
5. Enumerate the ids per section to pull premium content without any entitlement, and keep a copy of the raw responses as proof.
6. Report: the entitlement check is missing on the share/content API, and the base64 wrapper is obfuscation rather than access control.
Root cause: The content API served premium sections without verifying any Jio SIM, login or entitlement, and the only protection was a base64-encoded section/id pair.

> Source: https://vaghelaviral.medium.com/how-i-hacked-jionews-53cec31234a7

---

## Four payment flaws in one marketplace: a negative tip, a penny-drop that never transferred, a guessable gateway order id and a wallet-credit race

**Target:** Service marketplace (bug bounty)

**Severity/Bounty:** High (four separate financial-impact bugs)

1. Negative tip: the checkout call `POST /api/v3/checkout/update-details` takes `{"action":{"operation":"updateDetails","payload":{"adjustedTip":-250}}}` and the backend adds `adjustedTip` to `finalPrice` - a negative tip reduces the price of the booking. Never validate money inputs only for an upper bound; reject negative values and recompute the total server-side.
2. Penny drop: adding a bank account triggers a 1 INR IMPS verification transfer, but for an account that was already verified the app only re-verifies it and transfers nothing. Adding a trailing space to the account number made the application treat the account as new while the gateway still matched the previously verified account - so the verification transfer fires again, to the attacker's own verified account, at scale. Normalise and canonicalise identifiers before comparing them.
3. Information leak through the payment gateway: the app generated sequential `order_id` values (`POST /txns` with `order_id=29037301&merchant_id=...`), and the gateway returns the whole session - including tokenised cards - for any order id. Enumerable ids in a gateway API leak other people's payment sessions.
4. Race condition on wallet money: applying the same wallet credit to two orders simultaneously let one order be created and the other fail - and the failed one was refunded into the wallet, so the credit came back while the order survived. Wallet debits and refunds must be atomic and idempotent, and the refund must not depend on a stale read.
5. Report the four separately but with the same message: the payment flow was treated as a set of steps rather than as one invariant, and each step trusted the client or the gateway.
Root cause: The payment flow validated money inputs only partially (a negative tip), compared identifiers without normalisation (the penny drop), used enumerable ids against the gateway, and debited/refunded wallet balances non-atomically.

> Source: https://medium.com/@sivakrishnasamireddi/how-to-not-implement-payment-features-insights-from-bugbounty-e3d375566ad0

---

## One browser-farm programme, five pricing and entitlement flaws, $2,300

**Target:** Browser/cloud-scraping SaaS (bug bounty)

**Severity/Bounty:** $2,300 across five reports (plus an appreciation from the COO)

1. Read the pricing rules first: a solo plan is ~$80, a three-seat team plan ~$170, every extra member costs $32, and without a plan most of the application is unusable. Those numbers are the spec you can attack.
2. Invitation counting bug: the member counter only increased when the invitee ACCEPTED, so send ten invitation e-mails, then click all ten accept links - every member appears at once, none of them billed ($500). The counter must be incremented when the invitation is sent.
3. Plan enforcement bug: a user without any plan cannot invite members in the UI, but the invite API does not check the plan. Capture the invite POST as a paying user, swap the bearer token for a no-plan user and change the workspace id - the invitation is accepted ($500).
4. Race on resource creation: a solo plan may create 300 browser profiles. Create 298, capture the create-profile request, then fire it concurrently (Turbo Intruder with many threads, or a small Python script) - the counter ended at 306 ($500). The limit check and the counter update must be atomic.
5. API-level authorization gap: the "User" role may not see the workspace members, their roles, the invitations, the balance or the plan, but the API does not care. With the user's own cookies, call `https://api.target.com/workspace/users?limit=100&offset=0`, `/workspace/invitations?limit=1000&offset=0`, `/workspace/user_balance` and `/workspace/restrictions` - the restricted data comes back ($500).
6. Bonus: the origin IP was exposed, so the whole application was reachable directly on the IP, bypassing the Cloudflare firewall and exposing endpoints that the domain did not ($300).
7. Report them separately but send one summary: the money lost is the argument, and the pattern (usage counters, plan entitlements, role checks in the API) repeats across the product.
Root cause: Usage counters, plan entitlements and role checks were not enforced atomically or at the API layer, so invitations, profiles and workspace data could all be obtained beyond what the paid plan allowed.

> Source: https://infosecwriteups.com/1-program-4-business-logic-bugs-and-cashing-in-2300-299b42236993

---

## The university fee was quoted in INR - until the request said Laotian Kip

**Target:** University application portal (bug bounty, INR 80,000 fee)

**Severity/Bounty:** Critical (fee reduced from INR 80,000 to about INR 10)

1. While filling the application form, notice a request carrying the country code and the currency - the university accepts international applications, so those parameters are expected to exist.
2. Change the currency to USD and the payment page shows the fee converted: INR 80,000 becomes USD 80,000. The server accepts the currency from the request, and the payment gateway (Razorpay, which supports ~100 currencies) charges in whatever currency it is told.
3. Pick a currency with a tiny value against the INR - the Laotian Kip (10 INR is roughly 1,000 kip) or the Indonesian Rupiah - and the fee becomes almost nothing.
4. Do not pay 80,000 to prove it: find a smaller fee that uses the same mechanism. The 1,000 INR admission fee goes through the identical request, so the tester registered a new account, switched the currency and country there, and paid about INR 10.
5. Report the mechanism (the amount is a client-supplied currency multiplied by a server-side price) with the cheap proof, and let the university decide about the notifications.
6. The general rule: whenever a price is rendered, look at the request that produced it - currency, unit, locale, and quantity are all inputs, and none of them may be trusted to be server-side.
Root cause: The fee amount was computed from a client-supplied currency and country, so a request in a near-worthless currency reduced an INR 80,000 payment to about ten rupees.

> Source: https://infosecwriteups.com/a-pen-worth-80k-bbp-2-dceb0db18366

---

## MRS #2 - premium feature bypass via the premium:false -> premium:true parameter

**Target:** redacted.com

**Severity/Bounty:** ->

1. As a free user, create an asset at /MyAssets - the Additional Information (Notes) field is premium-only and disabled.
2. Edit the created item with Burp intercepting; the edit request body carries premium:false.
3. Change premium:false to premium:true in the request body and submit.
4. Reopen the edit page - the Notes field is now editable; saving persists the note permanently on the free account.

Root cause: The server trusts the client-supplied premium flag in the edit request instead of checking the account's entitlement server-side.

> Source: https://infosecwriteups.com/mrs-2-bypassing-premium-features-by-checking-premium-validation-parameters-f2e211fad160

---

## Medium Friend Links counted as author-shared links (stats misattribution)

**Target:** Medium

**Severity/Bounty:** -> (90-day no-response disclosure, then patched)

1. Writer account (Partner Program) creates a member-only story; a Reader account buys a Friend of Medium subscription.
2. The Reader opens the paywalled article and uses Share -> Friend Link (link form ...?sk=v2%2FUUID).
3. Visit the link from a third, logged-out device - the banner reads 'You're reading for free via XYZ Friend Link'.
4. The Writer's Post Stats page increments 'Shared by you (the author) or a publication editor' instead of 'Shared by a member with a Friend membership' - member-generated Friend links are misattributed to the author.

Root cause: Friend-link attribution logic does not distinguish the link generator's role (author vs Friend member), miscounting shares in author statistics.

> Source: https://karol-mazurek.medium.com/medium-member-friend-links-bug-b1d0020fbe39

---

## Movie-ticket price tampering - Rs 1027 recliner seat booked for Rs 10

**Target:** redacted movie-booking site (India)

**Severity/Bounty:** ->

1. Select movie, showtime and a recliner seat; click Book Now with BurpSuite intercepting.
2. The intercepted booking request carries the payable amount (1027).
3. Change the amount value from 1027 to 10 and forward the request.
4. The booking completes - a Rs 1027 ticket is bought for Rs 10 (payment gateway charges the tampered amount).
5. Tip from the author: always capture the request at the moment of payment.

Root cause: The server trusts the client-supplied amount at booking time instead of re-computing the price server-side from the seat/show selection.

> Source: https://medium.com/@sahilkushwaha275/buy-any-movie-tickets-for-just-rs-10-idor-vulnerability-670d03a45def

---

## Send emails from anyone to anyone - unverified custom sender address in a mailing platform

**Target:** mailing/marketing platform

**Severity/Bounty:** internal duplicate (later fixed)

1. The platform's email-settings feature lets users customize the sender email address for outgoing mail.
2. Set the sender to any arbitrary address - there is NO verification that the user controls it (e.g. support@facebook.com, arbitrary Gmail/Hotmail addresses, or other merchants' addresses on the platform).
3. Send mail through the platform's providers - recipients receive mail that genuinely originates from the impersonated domain/sender.
4. Impact: full sender impersonation for phishing (anyone to anyone), including impersonating other merchants on the same platform.

Root cause: The custom sender email is accepted and used for dispatch without ownership verification, allowing arbitrary sender spoofing through the platform's trusted mail infrastructure.

> Source: https://medium.com/@zeesek/how-i-was-able-to-send-emails-from-anyone-to-anyone-a44c57fd015b

---

## Appraisal-system abuse - response-drop resubmission after final submit, localStorage role swap, and appraisal-history IDOR

**Target:** sub.domain.com (employee tracking/appraisal system)

**Severity/Bounty:** ->

1. IDOR: the appraisal-history download endpoint can be replayed with another employee's identifiers - anyone's appraisal history (ratings, comments) can be downloaded.
2. Resubmit after final submission (Angular SPA behavior): open the already-submitted form, reload the page with Burp intercepting, and DROP the response that contains the submitted reviews - the client then renders a fresh, editable form that can be resubmitted even after the manager's review (state-machine bypass on the client side).
3. Role swap: the frontend stores the JWT's role key in localStorage and renders the manager UI from it; change role from 'user' to 'manager' in devtools storage and reload - the manager UI loads with real organizational data (project lists, resources) in the dropdowns.
4. Report all three as API misconfiguration/business logic issues.

Root cause: The appraisal API does not enforce final-submitted state server-side (the client decides via dropped responses), trusts the client-rendered role for data exposure, and fails to authorize appraisal-history downloads.

> Source: https://interc3pt3r.medium.com/how-employee-can-change-managers-review-for-him-a903bd329111

---

## Account-cancellation reward farming - re-registering the same phone through an invite link claims the new-user bonus repeatedly

**Target:** new business venture of a target company (China program)

**Severity/Bounty:** ->

1. Register account A on the target; generate A's invite-new-users referral link.
2. Register account B through the invite link so A earns the referral reward.
3. Use the account-cancellation feature on B - the platform should impose a cooling-off period (same phone/email blocked from re-registering for ~7 days) but does not: the same phone number can re-register immediately and is recognized as a NEW user.
4. Loop: cancel B -> re-register via A's invite link -> reward credited to A each cycle - unlimited referral/new-user reward farming.
5. Focus new business ventures of established companies - anti-abuse controls are frequently missing there.

Root cause: Account cancellation does not tombstone the registration identifier (phone/email), and referral rewards key on 'new user' status without deduplication against cancelled accounts.

> Source: https://medium.com/@xiaodongsec/how-i-exploited-the-account-cancellation-feature-to-farm-rewards-19f6d6c0e181

---

## Appraisal rating manipulation - the id=0-vs-employeeID convention lets employees forge manager requests

**Target:** sub.domain.com (employee appraisal system, part 2)

**Severity/Bounty:** ->

1. Capture the employee's own appraisal request: POST /api/employeeApraisal?id=0&abc=&bcd= - the backend derives the caller from the JWT and sets id to 0 for self-requests.
2. Understand the server convention: id=0 means 'request from the employee', a non-zero employee ID means 'rating set by the manager'.
3. Change the id parameter from 0 to the target employee's ID (e.g. 535) and send - the backend now treats the request as a manager's rating and applies it.
4. The employee's previously set 'Average' ratings are increased - employees can inflate their own (or alter colleagues') appraisal ratings at will.
5. Fix: the backend must verify the caller is a valid manager for the target employee instead of trusting the id parameter's shape.

Root cause: Role determination is inferred from the client-supplied id parameter (0 = employee, non-zero = manager) rather than from verified role claims, so any employee can forge manager-origin rating updates.

> Source: https://interc3pt3r.medium.com/api-mis-configuration-how-employee-can-change-managers-review-for-him-part-2-28b242216b40

---

## Logic loopholes on a gray-market platform - refund forgery, GET-based CSRF-token removal, and rating races

**Target:** social-media boosting marketplace (part 2 of the series)

**Severity/Bounty:** ->

1. Comment gating bypass: posting a comment requires a purchase - replay the comment request with a second account's cookies that never bought anything and it still posts (fake reviews at scale).
2. REFUND FORGERY: the refund endpoint needs only price and purchase ID - both guessable by the buyer. Send the refund request with the BUYER's cookies: balance restored after receiving the product (free purchases). It also works from an account that is NEITHER buyer NOR seller - refund money to any user's balance.
3. CSRF-token removal on GET: all POST endpoints enforce a CSRF token via middleware, but the comment-delete action is a GET with the token appended - REMOVE the token and the request still deletes the comment.
4. GET-based money transfer: transferring balance to the insurance fund is a GET with no CSRF at all - forcing the transfer on any logged-in user.
5. Race condition on ratings: the new product-rating system averages into the store's main page rating - concurrent comment/rating submissions manipulate the average.
6. Technique: (1) test every authorization gate with a THIRD uninvolved account, not just the two legitimate parties; (2) enumerate GET variants of state-changing endpoints - they often escape the POST CSRF middleware; (3) when a token is appended to a GET, try removing it.

Root cause: The platform's authorization checks are scattered per-endpoint (refund authorization trusts guessable IDs, comment deletion and transfers ride unprotected GET routes), enabling refund forgery, CSRF-free state changes, and rating manipulation.

> Source: https://medium.com/@khode4li/logic-loopholes-the-fun-flaws-5a8e14b09dc7

---

## Sub-account ID exhaustion via scientific notation - 1e9 to INT_MAX denies the feature for every client ($2,250)

**Target:** application with client sub-accounts (undisclosed)

**Severity/Bounty:** $2,250

1. Locate the sub-account permission edit request: {"security":true,"contacts":true,"send_emails":true,"id":2023}.
2. Swap id to another client's sub-account - rejected ('not allowed'): cross-tenant authorization works.
3. Change id to '1e9' (scientific notation): accepted - the backend parses it as 1000000000 and assigns it; the NEXT created sub-account gets id 1000000001 (sequential allocation from the stored value).
4. Set the id to the maximum 32-bit integer 2147483647 - the allocation now sits at INT_MAX.
5. Any client creating a sub-account now triggers a server error (integer overflow on the next ID): the feature is denied platform-wide for all clients. Rewarded $2,250.
6. Technique: when an ID field rejects other users' IDs but accepts numeric STRING forms, try scientific notation (1e9), leading zeros, and floats - parsers (JSON/JS) often coerce them past validation; then push the counter to its type ceiling for a persistent DoS.

Root cause: The sub-account ID is client-assignable through scientific-notation coercion and the allocator increments from the stored value without bounds or ownership re-checks, allowing one user to park the counter at INT_MAX and break creation for everyone.

> Source: https://medium.com/@mostafaaboelnour19/ability-to-deny-subaccounts-feature-from-all-users-e8fca424ffb9

---

## Apple Music/TV parental control bypasses - independent web/app controls and unauthenticated settings sync

**Target:** Apple Music / Apple TV (web + mobile app)

**Severity/Bounty:** -> (reported to Apple; one path fixed)

1. Bypass 1 (web vs app): parental controls set on music.apple.com do NOT restrict the Apple Music desktop/mobile app - Apple initially replied 'working as intended', pointing to their note that web restrictions apply to web playback only.
2. Bypass 2 (app-to-web sync): analyzing Apple Music app traffic shows settings changed in the app REFLECT on the website - without any authentication/PIN re-verification.
3. A teen with device access opens the Apple Music app, changes the content-restriction settings there (no parental PIN required), and the restrictions on the web player lift - contradicting Apple's own claim that web restrictions hold.
4. The author demonstrated the flow, then found the vulnerable flow gone before recording the final PoC video (partial fix).
5. Technique: when a product enforces a control per-surface (web/app/TV), test (1) whether each surface enforces independently and (2) whether settings SYNC between surfaces without re-authentication - the sync path is where the control breaks.

Root cause: Parental restrictions are enforced per-surface and the app-side settings sync to the web without re-authenticating the parent, allowing the restricted user to disable controls via the app.

> Source: https://medium.com/@sam0-0/multiple-business-logic-errors-in-apple-music-tv-allowing-bypass-of-parental-controls-0d870d4870c5

---

## KYC level skip - change the URL digit, upload a random PNG, and you are verified

**Target:** crypto platform KYC (redacted.com)

**Severity/Bounty:** -> (bounty paid)

1. Reach the KYC flow: /account/kyc/individual/1 is Level 1 (selfie-based verification).
2. Change the URL digit 1 -> 3: the flow jumps directly to Level 2 verification (proof of address), which should require a completed Level 1.
3. On the Level 2 page, use the proof-of-address upload feature: upload a RANDOM PNG file (no real document).
4. The platform accepts it: the account becomes verified (Level 2 passed with a meaningless image and no Level 1 at all).
5. Report with a full PoC; bounty paid within five days.
6. Technique: multi-stage verification flows often encode the STAGE in the URL/path - walk the stage numbers directly, and always test the document-upload validation with junk files before assuming the gate is real.

Root cause: The KYC stage is client-selected via the URL path and the Level 2 document check neither validates the uploaded document nor requires Level 1 completion.

> Source: https://medium.com/@srishavinkumar/unveiling-a-surprising-bug-in-kyc-verification-the-discovery-worth-a82f3282b033

---

## Hidden shipping_fees parameter - negative shipping makes any book order $0

**Target:** private book-selling website (x.com, pentest)

**Severity/Bounty:** -> (free unlimited purchases)

1. Test the obvious first: tamper the checkout parameters items[...][qty], items[...][price], items[...][amount] - the server recomputes, no effect.
2. Mine for HIDDEN parameters on the order request (the developer assumed hidden = safe): 11 found, 10 already known.
3. The new one: shipping_fees - a parameter the client sends that adds shipping to the total.
4. Manipulate shipping_fees (negative value): the total price drops below zero and the order completes for $0 - buy any number of books free.
5. Technique: when price/qty tampering is server-recomputed, parameter-mine the checkout request (arjun-style) for fee/tax/discount/shipping fields - surcharge parameters are frequently trusted from the client because the 'real' price is protected.

Root cause: The order-total calculation trusts the client-supplied shipping_fees value, so a negative fee zeroes out the payable amount.

> Source: https://medium.com/@karimelsayed0x1/pay-0-get-books-0e093a5eb0de

---

## Flip the gate boolean in the intercepted response - billingEnabled false to true

**Target:** Google cloud platform (Dialogflow/messenger feature)

**Severity/Bounty:** -> ($500, paid feature unlocked)

1. Pick the paid feature: enabling the messenger service requires a billing account on the Google cloud project.
2. Intercept the network traffic while attempting to enable the feature.
3. Inspect the server's JSON response: {"name": "projects/<agent>/billingInfo", "billingAccountName": "", "billingEnabled": false} - the boolean is the client-side gate.
4. Modify the RESPONSE (not the request) in Burp: change "billingEnabled": false to true and forward it.
5. Retry enabling the feature: it activates - the paid tier turns on without any billing account, because the server enforces the entitlement only through what the client believes after reading the response.
6. Report: response manipulation unlocks paid functionality (revenue impact) - rewarded $500 by Google.
7. Technique: for every feature-gated flow, intercept the GATING RESPONSE and flip the boolean/enum that decides availability (billingEnabled, isPremium, hasSubscription, role) - when the server-side state change keys off the client's interpretation, the feature unlocks for free. Check whether the unlock is real server-side (persisting) before reporting.

Root cause: The feature-activation flow trusts the client-side interpretation of the billingEnabled response field, so flipping the boolean in the intercepted response unlocks the paid tier without a billing account.

> Source: https://medium.com/@hellother18/flipping-a-false-to-true-the-google-bug-that-paid-off-c9c3b11944fb

---

## Billdesk callback tampering - flip the transaction status code in the msg field

**Target:** India Today (indiatoday.in) via Billdesk payment gateway

**Severity/Bounty:** -> (2-year free subscription)

1. Pick the payment gateway: e-commerce parameter tampering fails, but the site offers Billdesk among the gateways (Paytm, ICICI, Billdesk) - focus on the one you have never tested.
2. Read the gateway's API documentation first: Billdesk response codes - 0300 = Successful Transaction, 0399 = Invalid Authentication at Bank / Failed Transaction.
3. Add a subscription to the cart, choose Billdesk, confirm, and let the browser land on the gateway page with Burp intercepting.
4. Cancel/abort the transaction to capture the callback/status requests the site exchanges with the gateway.
5. Identify the request whose msg field carries the transaction status and response code - tamper the status: change the failure code (0399) to SUCCESS (0300) in the msg field and forward.
6. The site accepts the forged success - the order is marked paid and the subscription (2 years of magazines) activates without any real payment.
7. Technique: payment-gateway response-code documentation is public - map the success/failure codes BEFORE testing; then intercept the gateway callback and flip the code inside the signed-looking msg field. If the callback's integrity is not actually verified (no signature check or a check that only covers part of the message), the order completes for free. Test each gateway the site offers - they are independently implemented.

Root cause: The payment callback's transaction status is trusted from the message field without cryptographic verification of its integrity, so flipping the response code to the success value marks unpaid orders as paid.

> Source: https://anudeep-vysyaraju.medium.com/how-i-hacked-india-today-subscription-for-2-years-4e49701fa7c8

---

## Base64-encoded amount parameter - decode, drop the price, re-encode

**Target:** Indian event-registration site (24,000+ attendee event)

**Severity/Bounty:** -> (payment bypass, unreported - no vendor contact)

1. First finding - OTP leak: intercept the mobile-verification flow with browser devtools; the OTP (e.g. 7411) is returned IN THE RESPONSE of the verification request - anyone bypasses mobile-number verification by reading it.
2. Payment flow analysis: the payment page encodes the candidate's details AND the amount in Base64 parameters; the key one is TP (Total Price).
3. Decode the value: TP=MjEyLjAw -> 212.00 (the true fee).
4. Manipulate: encode your own price - TP=MS4wMA== -> 1.00 - and submit the payment.
5. The gateway accepts the tampered amount: the fee drops from 212 to 1 with no server-side price check.
6. Impact context: 24,000+ attendees at the event; no vendor contact existed, disclosure attempts to the organizers went unanswered.
7. Technique: (1) when parameters look like opaque base64 blobs, ALWAYS decode them - amounts, quantities and item IDs hidden in encoded params are trusted more often than plaintext ones; (2) the OTP-in-response check is a two-minute test on every verification flow; (3) encode-format tampering (base64/hex/json-in-param) is its own bypass class - filters and validation rarely apply post-decode.

Root cause: The payment flow trusts a client-modifiable Base64-encoded amount parameter without server-side price verification, and the mobile OTP is leaked in the verification response.

> Source: https://medium.com/@tirqwork1/hack-and-pay-later-bypassing-online-payment-method-8b366e0dc7ee

---

## Auto-mail-responder + invite reply-to leak + SaaS domain capture - join any company's internal workspace

**Target:** Figma (and any SaaS with invite + domain-capture), plus Figma's own Zendesk

**Severity/Bounty:** bounty rewarded (full chain)

1. Primitive 1 - autoresponder echo: company addresses (support@target.com, help@target.com) auto-reply to any incoming mail; the auto-reply contains 'thank you' text PLUS the original message appended.
2. Primitive 2 - invite reply-to: in many SaaS invite flows (observed in Figma), the invite mail is sent from no-reply@email.figma.com to the invitee but with reply-to set to the INVITER's address (attacker-controlled).
3. Chain: attacker (rikesh@gmail.com) invites an autoresponder address (e.g. redacted@hackerone.com or any support@target.com) to their Figma team.
4. The autoresponder auto-replies to the invite mail - and because reply-to points at the attacker, the reply (which APPENDS THE ORIGINAL EMAIL, including the signup/invite link addressed to @target.com) lands in the attacker's inbox.
5. The attacker now holds a signup link for an @target.com account: complete signup to get a VERIFIED @target.com Figma account.
6. Figma's domain-capture feature auto-joins verified domain accounts to the company's internal workspace - the attacker is inside target.com's internal Figma workplace.
7. Impact boundary: organizations using SSO login are secure against this; non-SSO orgs are exposed.
8. Bonus chain against Figma itself: figma@<autoresponder-domain> was an autoresponder; the signup link yielded a verified figma.com-address account; Figma's Zendesk support portal authenticates via the Figma account - logging into Zendesk with the verified account exposed INTERNAL SUPPORT TICKETS.
9. Technique: (1) always inspect invite/notification mails for the reply-to header - any flow where reply-to is attacker-settable turns autoresponders into forwarders of the original content; (2) autoresponders echo the full original message, so ANY secret mailed to them (links, tokens, one-time codes) is effectively mailed to whoever controls reply-to; (3) SaaS domain-capture + a verified company-domain account = internal workspace access; test the whole chain on your own SaaS accounts; (4) support-desk portals that SSO from the main product (Zendesk-via-Figma) inherit the forged identity.

Root cause: The SaaS invite email set the inviter's address as reply-to, so any autoresponder invited to a team auto-replied the invite/signup link to the attacker, enabling creation of a verified company-domain account that domain-capture auto-joined to the internal workspace.

> Source: https://rikeshbaniya.medium.com/abusing-auto-mail-responders-to-access-internal-workplaces-04fcc8ba2c99

---

## Invite the victim's service-account email - duplicate-key DoS on their service accounts

**Target:** GraphQL web application with service-account feature

**Severity/Bounty:** Critical 9.7 (CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:H/A:L)

1. Target: GraphQL API app; new feature - service accounts, used to mint API keys for integrations.
2. Query the 'me' query with a service-account API key: the service account has a DETERMINISTIC email format - redacted-service-account-<org_id>@email.com.
3. Prior recon established two behaviors: inviting a NON-registered user to an organization CREATES that user in the database, and the app has no email/password login (OAuth from the main app only).
4. Attack scenario: attacker account A invites the VICTIM's service-account email address (from B's org) into A's organization - the server creates that service-account user in A's org.
5. Victim impact: when account B (victim) tries to generate its own service account, the server returns a DATABASE ERROR - duplicate key violates unique constraint - the victim customer is PERMANENTLY UNABLE to create a service-account API key.
6. Prerequisite to scale: the victim's org_id (32-character alphanumeric, unguessable) - recovered via an enumeration technique + a small automation script (org id and org name retrievable for arbitrary organizations).
7. Report with CVSS environmental metrics - Critical 9.7 (integrity + availability impact on any customer's integration capability).
8. Technique: (1) deterministic machine-account email formats (<name>-service-account-<org>@domain) are a global namespace - inviting them into YOUR org poisons the uniqueness constraint at the victim; (2) any feature that auto-creates users on invite can be weaponized to pre-register identifiers that block the legitimate owner (a reserve-and-block DoS); (3) GraphQL 'me' queries on service/machine accounts leak the deterministic identifiers you need; (4) unique-constraint errors in responses are not just noise - they reveal exactly which collision you engineered.

Root cause: Inviting an unregistered email created the user in the inviter's organization, and the service-account email format was globally unique and deterministic - so inviting a victim's service-account email pre-created the account and permanently blocked the victim from creating it (duplicate key violation).

> Source: https://medium.com/@rifqihz/bounty-weekend-disable-any-customer-ability-to-create-service-account-with-business-logic-b83baa893b4d

---

## is_paid in the purchase JSON - the payment-status boolean nobody validates

**Target:** Indonesian job-search startup (VIP subscription feature)

**Severity/Bounty:** $200 (free VIP entitlement)

1. Map the monetized feature: the site sells a VIP account upgrade (faster job offers, profile border).
2. Intercept the buy-VIP request in Burp - it is a JSON POST: {"is_paid": false, "payment_method": "xxx", "amount": 15000, "product_name": "xxx", "timezone_offset": -7}
3. Note what the client controls: is_paid (the payment-status boolean) and amount (the price) are both client-supplied - values only the server should ever determine.
4. Change is_paid to true and send the request.
5. Check the profile: the VIP border is granted - entitlement activated with no payment at all. (The amount is equally tamperable to zero.)
6. Report; $200 awarded.
7. Technique: (1) in every purchase/upgrade/subscription request, enumerate the payment-authority fields - is_paid, paid, status, amount, currency - anything the SERVER should decide that the CLIENT is sending; (2) the boolean status flag is often missed by testers who only fuzz the price; (3) verify entitlement from the victim/product side (profile border, feature unlock) - the response alone proves nothing; (4) new features ('fresh meat' - recently shipped VIP/subscription tiers) are the least-tested payment flows on a target.

Root cause: The purchase endpoint trusted the client-supplied is_paid payment-status boolean (and amount) instead of verifying payment server-side, granting paid entitlements without any transaction.

> Source: https://systemweakness.com/breaking-into-the-vip-club-a-tale-of-parameter-tampering-exploits-83df7b6b9691

---

## Invite-field poisoning - special characters in a pre-set name that block the victim's registration

**Target:** famous public program (invite-member feature)

**Severity/Bounty:** $100

1. Explore the invite-member flow: the invitation form asks for the invitee's email AND first/last name - the inviter is effectively setting profile fields for a user who does not exist yet.
2. Confirm the behavior: after inviting, the chosen first/last name is actually SET on the site for that email - anyone can define the name of any unregistered email.
3. Inject special characters into the first/last name fields of the invite.
4. Effect: the victim's future registration with that email FAILS - and so does the forgot-password flow - the abnormal name breaks both. The attacker has effectively disabled any email address in the system (permanent registration block for a targeted victim).
5. Report; $100 awarded.
6. Technique: (1) invite flows that pre-set profile fields for unregistered emails are a multi-bug surface - always payload those fields (XSS, CSTI, and now registration-blocking); (2) the DoS shape: corrupt the pre-set record with special characters and the victim's own lifecycle flows (register, reset) break on the poisoned data - test what the victim can NO LONGER do, not just what renders; (3) 'uncommon but not obviously a bug' behaviors (setting names for strangers) deserve a payload pass - the bug is usually one step downstream of the oddity.

Root cause: The invite-member flow stored invader-controlled first/last names against unregistered email addresses without validation, and downstream registration and password-recovery flows failed on the poisoned records, allowing targeted registration blocking.

> Source: https://medium.com/@rewmcode/new-100-bug-in-my-methodology-60d99f0dafe2

---

## Contact-form POST exposes the raw mail fields - to, from, subject, html

**Target:** e-commerce company (redacted; HackerOne)

**Severity/Bounty:** low, raised to medium after capability escalation

1. Enumerate every site functionality and note candidates: admin login, user profiles, contact-us form, supplier portal.
2. Capture the contact-us form submission: the POST body carries the raw mail parameters - to, from, subject, html.
3. Test each parameter: only from is validated (locked to the company address); to, subject and html are fully client-controlled.
4. Send mail to ANY external address FROM the company's real internal email; the html parameter renders all HTML tags (links, buttons, images) - clone the company's real email template and embed a malicious download button for a trusted-domain phishing email.
5. Escalate by researching the underlying email-sending service: enumerate its full parameter set - cc and bcc work, and attachments are supported.
6. Report trajectory: initially downgraded to low; the cc/bcc/attachment demonstrations convinced the program to raise it to medium.
7. Technique: (1) contact/support forms that call a mail service directly often forward the whole mail structure as discrete parameters - capture and tamper every one (to, from, cc, bcc, subject, html, attachments); (2) validation is usually bolted onto ONE field (from) - the rest are open; (3) severity arguments win on breadth: fingerprint the mail service and demonstrate its FULL capability set rather than the single spoofed send; (4) frame impact as trusted-domain phishing against the company's own customers and partners.

Root cause: The contact form's backend passed client-controlled mail parameters (to, subject, html, plus cc/bcc/attachments) directly to the email service, validating only the from address, allowing anyone to send arbitrary HTML emails from the company's internal mail identity.

> Source: https://infosecwriteups.com/phishing-or-what-how-i-got-access-to-the-internal-email-of-a-company-a098fb08728

---

## Invitation as a trap - pending invites block signup and membership is inescapable

**Target:** dashboard SaaS platform, public program (redacted)

**Severity/Bounty:** duplicate (accepted class); mass signup-blocking + forced membership

1. The invitation endpoint POST /dashboard/organization/invitation/ accepts an arbitrary email, role (e.g. ADMIN) and organization_uid - there is no restriction on WHO can be invited.
2. Send an invitation to a victim email (an address you do not control).
3. The victim can no longer sign up normally with that email: the platform reports the email already has an invitation and blocks creating a new organization.
4. The victim's only path forward is accepting the invitation - joining the attacker's organization with the attacker-chosen role.
5. Once inside, membership is inescapable: the user cannot delete their own account, cannot leave the organization, and cannot create their own organization (one-org limit).
6. Mass exploitation: replay the invite request in Intruder with many victim emails - there is no rate limit on invitations - blocking large numbers of users from ever creating their own organizations.
7. Technique: (1) invitation endpoints accept arbitrary emails - test whether a PENDING invitation consumes or blocks the signup path for that address (pre-acceptance hijack); (2) the role and organization fields in the invite are attacker-controlled - invite as ADMIN into your own org; (3) check the post-acceptance state machine: account deletion, org-leave, and second-org creation are the escape hatches - when all three are blocked, membership is a trap; (4) a missing rate limit on invitations turns a single-user trap into mass signup-blocking; (5) impact framing: denial of the platform's core onboarding plus forced membership in an attacker-controlled organization.

Root cause: The invitation system allowed any organization admin to invite arbitrary email addresses with no verification or rate limit, pending invitations blocked fresh signup for those addresses, and the platform provided no path to leave an organization or delete an account, trapping invited users.

> Source: https://0xmatrix.medium.com/no-way-out-enforced-and-inescapable-organizational-membership-125ae7f52d61

---

## The file named %0a - control characters that break deletion

**Target:** collaborative data-management platform (ExampleHub pseudonym)

**Severity/Bounty:** $150; medium downgraded to low

1. Collaborative data-management platform with file/folder management and sharing between users.
2. Create a file whose NAME is the URL-encoded newline character: %0a.
3. Share the file with another user, or place it in a folder accessible to other users on the platform.
4. The victim adds the file to their folder, then attempts to delete the file or the folder containing it.
5. Deletion fails: the backend interprets the newline in the file name as a command/argument delimiter and terminates the delete operation prematurely - the file becomes undeletable and the folder holding it unmanageable.
6. Impact: data-integrity and workflow DoS - users are permanently stuck with the poisoned file. Bounty $150; severity initially medium, later downgraded to low.
7. Technique: (1) upload a file whose NAME is a control character (%0a newline) - storage layers accept it, but downstream operations (delete, move, zip, sync, index) that pass names into commands or line-based processing break; (2) land the impact on OTHER users: share the poisoned file so victims cannot delete it from their own folders - a shared-object DoS, not a self-DoS; (3) extend the battery with %0d, %00, %0d%0a, unicode separators and reserved names (CON, NUL) - the same surface as the classic extension-bypass tricks, but aimed at every downstream file OPERATION instead of upload filters; (4) the finding is small but reportable where programs accept availability/data-integrity issues.

Root cause: The platform stored file names containing control characters and later interpolated them into line/command-based deletion processing, where the newline terminated the operation, making the affected files and their parent folders impossible to delete.

> Source: https://infosecwriteups.com/newline-character-cause-dos-folder-file-deletion-flaw-8bec3079ed85

---

## Anonymous posting mints a second ID - group suspension enforced on the wrong one

**Target:** Facebook groups (Facebook bug bounty)

**Severity/Bounty:** bounty awarded; fixed

1. Facebook groups support anonymous posting - posts appear without the author's identity.
2. The feature generates an anonymous ID alongside the poster's real user ID.
3. A user suspended from a group is blocked from posting and commenting under their real user ID.
4. Posting anonymously goes through the anonymous-ID path - the suspension check (keyed on the real user ID) never fires; the suspended user keeps posting and commenting in the group.
5. Reported Jun 29; triaged Jul 1; bounty Jul 3; fixed Jul 17.
6. Technique: (1) moderation/enforcement features (suspensions, bans, mutes, blocks) are enforced on ONE identity surface - enumerate every alternate identity surface the platform offers (anonymous posting, guest checkout, page identity vs personal profile, business accounts, API app identities) and retry the restricted action through each; (2) the root pattern: any feature that mints a secondary ID creates a parallel authorization path that restriction checks rarely cover; (3) proof shape: perform the restricted action anonymously from the suspended account, capture both the suspension notice and the successful anonymous post.

Root cause: Facebook's group suspension was enforced against the member's real user ID only, while the anonymous-posting feature generated and acted under a separate anonymous identity, leaving a parallel path for suspended users to post and comment.

> Source: https://ph-hitachi.medium.com/bypassing-account-suspension-using-anonymous-posting-facebook-bug-bounty-b204433c98d1

---

## Disabled project, accepted expense - status restrictions enforced in the UI only

**Target:** expense-management platform (ExamFit pseudonym)

**Severity/Bounty:** $1000

1. Expense-management platform: admins can restrict/disable projects; disabled projects must not accept expense reports.
2. Attempt the submission through the UI as a standard user: the disabled project is not selectable or submittable - the restriction holds in the interface.
3. Capture the expense submission API: POST /hr/expenses/submission/submit with a projectId parameter.
4. Replay the request with the DISABLED project's ID in the projectId parameter: the API accepts it - the expense report is created and associated with the restricted project.
5. Impact: policy bypass - expense reports for closed/archived/restricted projects can be submitted, breaking audit and compliance integrity. $1000.
6. Technique: (1) status-based restrictions (disabled, archived, closed, expired objects) are frequently UI-enforced only - take the object ID of a restricted object and submit it through the raw API; (2) the object-list API usually still RETURNS disabled objects (they must be visible somewhere) - harvest their IDs there; (3) expense/finance flows are policy machines: every status transition (open->closed, active->frozen) needs server-side re-validation at the write path; (4) frame the impact as compliance/audit integrity, not just an unauthorized write.

Root cause: The expense submission endpoint accepted any projectId without re-checking the project's status server-side, so the disabled-project restriction enforced in the UI could be bypassed by direct API requests.

> Source: https://medium.com/@a13h1/1000-idor-unauthorized-project-inclusion-in-expense-b9ce08b28c71

---

## codecovAccess: true - entitlement flags in the settings API bypass the plan check

**Target:** ExamenTry (error-monitoring/analytics platform; Sentry pseudonym)

**Severity/Bounty:** $350

1. The platform gates code coverage insights behind the Team plan subscription.
2. As a free-plan organization owner, the UI blocks enabling the feature.
3. Find the organization settings endpoint: PUT /api/0/organizations/<org-slug>/ - the settings payload includes a codecovAccess field.
4. Send the PUT with codecovAccess: true on the free-plan organization: the API accepts it - code coverage insights activate without the Team subscription.
5. Impact: premium-feature entitlement bypass. $350 bounty.
6. Technique: (1) plan/subscription gates are often enforced in the UI tier while the underlying settings API accepts the entitlement flag directly - enumerate the settings PUT/PATCH endpoints for feature-flag fields (codecovAccess and siblings like advancedSearch, ssoEnabled); (2) the pattern generalizes: any premium feature toggle stored server-side as a boolean can be flipped by direct API call; (3) find the feature's API field name in the JS bundle or in the network traffic of a trial/Team account; (4) impact framing: unauthorized premium-feature access plus revenue loss.

Root cause: The organization settings endpoint updated the codecovAccess entitlement flag without verifying the organization's subscription plan, so the Team-plan requirement for code coverage insights was enforced only in the UI.

> Source: https://infosecwriteups.com/bypass-plan-restriction-get-350-bounty-2df24f406462

---

## Replaying a consumed transfer-acceptance to reclaim transferred ownership

**Target:** ExamenTry (pseudonym), error-tracking/monitoring platform (us.examentry.io)

**Severity/Bounty:** $800

1. The platform promises project transfers are PERMANENT and cannot be undone.
2. As the victim (Account A), transfer a project to the attacker (Account B); the attacker accepts and captures the POST /api/0/accept-transfer/ request. The body carries a base64 data blob (actor_id, from_organization_id, project_id, user_id, transaction_id plus a signature) and the organization name.
3. Transfer the project BACK: the attacker (B) transfers it to the victim (A), who accepts - the victim owns the project again.
4. The attacker replays the captured accept-transfer request verbatim: the server re-executes the OLD transfer acceptance and moves the project back to the attacker - the transaction was never invalidated after consumption.
5. Impact: unauthorized reclamation of transferred projects - access to project data and configuration the platform contractually promises is permanent. $800 bounty.
6. Technique: (1) capture the acceptance/mutation request of any irreversible ownership operation during a legitimate cycle; (2) after the object changes hands again, replay the old request - if the server neither binds the transaction to current ownership state nor expires the transaction_id, the old acceptance re-fires; (3) general rule: for every state-transition endpoint advertised as permanent (transfers, releases, deletions), test whether the acceptance request is single-use by replaying it after the state has moved on.

Root cause: The project-transfer acceptance endpoint did not invalidate or bind the transfer transaction to the current ownership state, so a previously consumed accept-transfer request could be replayed after subsequent transfers to reclaim ownership.

> Source: https://medium.com/@a13h1/800-improper-authorization-flaw-unauthorized-project-reclaiming-post-transfer-15fe36976604

---

## Invite links for unregistered emails - swap the identity at the registration step

**Target:** cloud-storage platform (project invitations by email)

**Severity/Bounty:** unauthorized project access (invitation link hijacking)

1. Platform rule: project owners invite collaborators by email, and only the invited email should be able to join the project.
2. First test (negative): inviting an email that ALREADY HAS an account and opening the link adds that account directly - the existing-account path is properly bound to the invited email.
3. Invite an email with NO account on the platform: the invite link redirects to a REGISTRATION page (a different code path).
4. Fill in the registration form, capture the request in Burp, and change the email field to the ATTACKER's email - send.
5. The attacker's account (a different identity than the invited address) joins the victim's project - the registration path consumes the invite without binding the registration to the invited email.
6. Technique: (1) when testing invitation flows, ALWAYS include the no-existing-account path - login acceptance and registration acceptance are different code paths with different binding checks; (2) the swap point is the registration request's email field (the invite token stays valid while the identity changes); (3) impact: unauthorized access to shared projects/files intended for a specific invitee.

Root cause: The invite-acceptance registration path validated the invite token but did not bind the registering account to the invited email address, allowing any identity to consume an invitation meant for someone else.

> Source: https://harish45.medium.com/invitation-link-hijacking-on-a-bug-bounty-program-50d3b92d5532

---

## Empty the visitor cookie - per-user uniqueness keyed on a client-controlled value

**Target:** automobiles platform (dealer reviews with likes)

**Severity/Bounty:** EUR 500

1. Platform rule: users leave reviews for dealers, and each logged-in user can like a review ONCE (one-like-per-review restriction).
2. Click like on a review, intercept the request in Burp and send it to Repeater. A plain replay returns a 500 error - the server recognizes the repeat visitor.
3. The request carries a cookie parameter 'vi=' (visitor identifier) - this is the server's deduplication key for the like restriction.
4. Strip the value from the vi parameter (send it empty) and resend: 200 OK - the like registers AGAIN. Every replay with the emptied cookie adds another like from the same account.
5. Unlimited like inflation on any review - a dealer can artificially boost their own reviews' credibility on a buying/selling platform (review-integrity manipulation). EUR 500 bounty.
6. Technique: (1) per-user uniqueness/dedup restrictions (likes, votes, ratings, one-per-account claims) are often keyed on a CLIENT-CONTROLLED cookie or parameter - identify the key (vi, vid, uid, fingerprint) and empty or rotate it; (2) the 500-on-plain-replay vs 200-on-modified-replay difference is the signal that the server's repeat-detection state is carried in the request itself, not bound to the authenticated account; (3) impact framing: review/rating manipulation on commerce platforms pays because it directly distorts purchasing decisions.

Root cause: The one-like-per-review restriction was keyed on a client-supplied visitor-identifier cookie rather than the authenticated account, so emptying the cookie made each request count as a new visitor and allowed unlimited like inflation from a single account.

> Source: https://medium.com/@asharm.khan7/like-bypass-on-customer-reviews-500-bounty-b8d45a98c096

---

## Client-supplied identity fields in user-generated content - commenterlink tampering for trusted-profile impersonation

**Target:** private SaaS collaboration platform with public template marketplace (template-worlds social layer)

**Severity/Bounty:** reported high (pending at write-up time)

1. Find the social layer: the platform's template marketplace (example.com/template-worlds/) behaves like a social app - profiles, comments, likes, saved items.
2. Note the identity split: the UI shows the account NAME (freely changeable to any existing company's name) while the profile URL is a backend identifier.
3. Analyze the comment POST request: it carries a client-controlled "commenterlink" field - the profile link rendered on the comment is whatever the client sends, not derived server-side from the session.
4. Change the account name to the target company's name and set commenterlink to the company's real profile URL (https://target.com/profile/company-name/) - the comment appears to come from the official company profile and clicking it opens the genuine profile.
5. The UI blocks links in comments - replay the comment request in Repeater to post arbitrary links (UI restriction not enforced server-side).
6. PoC: a comment "Congratulations, you've won $5,000! Register at evil.com to claim" displayed under the trusted company's identity with a working link.
7. Technique: (1) in every user-generated-content request (comments, reviews, messages, mentions), enumerate IDENTITY fields - name, avatar, profile link, handle - and check whether the server derives them from the session or trusts the client; (2) impersonation impact = trusted-entity phishing inside the platform: pair the spoofed identity with a link-restriction bypass for the full chain; (3) verify how far the fake identity propagates (notifications, emails, search).

Root cause: The comment-creation API accepted client-supplied identity fields (display name plus the commenterlink profile URL) instead of deriving them from the authenticated session, and the no-links-in-comments UI restriction was not enforced server-side, allowing trusted-profile impersonation with arbitrary phishing links.

> Source: https://medium.com/@mahdisalhi0500/using-platform-profiles-to-send-fake-in-information-a-security-risk-good-logic-bug-0510d73802b8

---

## Username recycling after account deletion - the new registrant inherits the old owner's chat history

**Target:** Nextcloud (chat/Talk feature; found via the vendor's own comparison-page feature testing)

**Severity/Bounty:** $1,000 (privacy leak, fixed by Nextcloud)

1. Test the account-deletion lifecycle: delete a test account that participated in chat conversations (Nextcloud Talk).
2. Check whether the username becomes available again - register a NEW account with the same username.
3. Open the chat feature as the new account: old conversations tied to that username are visible to the new owner - the previous owner's chat history leaks to whoever claims the recycled name.
4. Technique: (1) account deletion rarely cascades through secondary data stores (chats, mentions, files shared by username, notifications, @-references) - after any deletion, re-register the same username/handle and audit what the new account can see; (2) usernames that are re-assignable make every historical reference to the name a future data leak; (3) vendor feature pages (comparison/checklist pages) are a productive source of features to test - the researcher found this while reviewing Nextcloud's data-request and account-deletion features advertised on nextcloud.com/compare.

Root cause: Nextcloud's account deletion made the username available for re-registration without purging or re-keying chat data tied to that username, so a newly registered account inheriting the name could read the previous owner's chat conversations.

> Source: https://medium.com/@zerodaystories/account-deletion-flaw-exposes-chats-researcher-gets-1-000-5-30days-d51245c30c65

---

## Privacy attribute not inherited on append - adding a photo to an 'Only Me' post on m.facebook.com resets the audience to Public

**Target:** m.facebook.com (Meta bug bounty, mobile web surface)

**Severity/Bounty:** Meta reward (privacy/authorization; reported 2022-04-19, triaged 2022-04-20, fixed 2022-05-05, rewarded 2022-05-06)

1. On m.facebook.com, create a post with the audience set to 'Only Me'.
2. Edit the post and add a photo to it.
3. Observe the post's audience: it is no longer 'Only Me' - the photo-add flow applied the account's default audience (Public) instead of inheriting the parent post's privacy, and the post (with photo) is now publicly visible.
4. The user's default privacy settings are also left pointing at the previous (Public) default afterward.
5. Technique: (1) for any privacy/visibility-bearing object, test EVERY mutation path (edit, append media, quote, re-share, cross-surface clients - mobile web m. hosts vs desktop www) and verify the security attribute is inherited by the child/edited object rather than re-defaulted; (2) append operations are the classic gap - the add-media flow is often a separate code path that constructs a fresh object with the default audience instead of copying the parent's; (3) cross-surface clients (m.facebook.com vs facebook.com) frequently diverge in which flows enforce the audience correctly - test the same operation on every client surface.

Root cause: The m.facebook.com photo-add-to-post flow created the media attachment without inheriting the parent post's privacy audience, defaulting it to the account's default audience (Public), so restrictive posts became public when edited.

> Source: https://infosecwriteups.com/title-privacy-disclosure-on-m-facebook-com-after-add-photo-to-the-post-e7e07e2083e5

---

## Hidden identity fields in the share request - blank the owner then re-share their email at Can-View to permanently downgrade the report owner

**Target:** customer engagement / business support platform, HackerOne public BBP (reports feature; unpatched at write-up, target anonymised; bounty rewarded)

**Severity/Bounty:** bounty rewarded (privilege downgrade / permanent report lockout)

1. Enumerate the REPORTS sharing model: roles Owner / Can-Manage / Can-Edit / Can-View; the SHARE function is reachable by Owner, Can-Edit and Can-Manage (not Can-View).
2. Intercept the share request: the JSON body carries firstname, lastname and email parameters for the target user, even though the UI offers no way to edit them (mass-assignment surface).
3. Probe the hidden fields: changing the values shows in the UI but reverts after refresh (transient); setting them to "" blanks the user row in the UI - and, BEFORE refreshing, the same email re-appears in the Available Users list for sharing again (the app treats the blanked user as removable/re-addable).
4. Exploit as Can-Edit/Can-Manage: blank the OWNER's firstname/lastname/email via the share request, then without refreshing re-share the report with the owner's original email at Can-View permission.
5. The platform accepts the duplicate email; the owner's effective permissions are downgraded while the UI still labels them OWNER: the owner can no longer share with Can-Manage/Can-Edit, cannot promote viewers, and if no other Can-Manage user exists the report is permanently locked with no recovery path.
6. Technique: (1) share/edit-user endpoints that carry identity fields (name/email) beyond what the UI exposes are a mass-assignment + identity-manipulation surface - always blank AND change them, and check the user list state before refresh; (2) a user whose identity is blanked can often be RE-ADDED at a lower role - turning a Can-Edit share right into an owner downgrade/lockout; (3) verify impact from the OWNER's session, not the attacker's; (4) check whether the role label (UI) and effective permissions diverge after the manipulation.

Root cause: The share endpoint accepted client-controlled identity fields (firstname/lastname/email) and allowed re-sharing a report with an email that was already present once its identity was blanked, so a Can-Edit/Can-Manage user could re-register the owner's email at a lower permission level, permanently downgrading the owner's effective access.

> Source: https://som3a.medium.com/business-logic-error-leads-to-unauthorized-privilege-downgrade-of-report-owner-d34fcb43e0f3

---

## Out-of-enum comment type value 500s on write and permanently bricks the project for every role

**Target:** role-based review platform (Owner/Admin/Reviewer/Viewer roles; bug bounty program)

**Severity/Bounty:** project-wide DoS + data loss (comments deleted, all users including Owner locked out)

1. Map the role model: Owner / Admin / Reviewer / Viewer, where Viewer is design-limited to read-only.
2. Note the first flaw: a Viewer CAN submit comments (broken access control on the comment-create endpoint).
3. Intercept the comment POST: the JSON body carries "type": "comment".
4. Change the type to an out-of-enum value ("type": "test") and send - the server returns 500 Internal Server Error.
5. Re-open the project from ANY account, including Owner/Admin: the project is now stuck in a permanent loading state, previously submitted comments are deleted, and the project is completely unusable - a Viewer-triggered persistent denial of service with data loss.
6. Technique: (1) whenever a write endpoint accepts a type/kind/category enum, submit values OUTSIDE the allowed set - unhandled values can throw on read-back and corrupt the object persistently, not just fail the request; (2) after any 500 on a write, ALWAYS reload the object as every role (viewer, owner) to check for persisted bad state; (3) combine low-priv write access (BAC) with value confusion for the impact escalation - the 500 alone is noise, the permanent loading state plus deleted comments is the finding; (4) frame as availability + integrity (data loss), not just a crash.

Root cause: The comment-create endpoint allowed Viewer-role writes and accepted arbitrary values for the comment type field without validation, so an unrecognised type was persisted and threw an unhandled error when the project was rendered, permanently breaking project loading and deleting existing comments for all users.

> Source: https://medium.com/@muhammedelkesht404/tittle-a9218e507b1a

---

## Workspace role-grant 400 validation only rejects group members - leave the group, add it as Owner, rejoin

**Target:** redacted.com SaaS on HackerOne (user management with Owner/Admin/Member org roles, workspaces, groups)

**Severity/Bounty:** High 7.1 CVSS, $2,000 bounty

1. Map the role model: org roles (Owner/Admin/Member), workspaces users join with permissions derived from their default role, and groups that Owners create and assign; a Member can invite users or whole groups into a workspace, but only with Member permissions.
2. Capture the invite request: POST /api/v1/updateWorkspaceMembers with {"organizationId", "newMembersOrGuestsToAdd": [{"entity_type": "group", "type": "member", "group_id"}]} - the UI only offers Member.
3. Try the direct mass-assignment: change "type": "member" to "type": "owner" - the server responds 400 Bad Request (validation present).
4. Bypass by changing the requester's STATE, not the payload: remove yourself from the target group first - now the same "type": "owner" request succeeds and the group is added to the workspace with Owner-level access.
5. Re-establish membership: rejoin the group afterwards (or keep a second account inside it) - you now hold full Owner access over the workspace.
6. Technique: (1) a 400 on a privilege-parameter change means the validation is SCOPED somewhere - find what it is scoped to (here: the requester's membership in the target entity); (2) when validation checks the REQUESTER's current relationship instead of the grant's effect, manipulating your own state (leave the group, remove self, use a second account) defeats the check while the grant still applies to everyone else in the entity; (3) always test group-targeted grants with the attacker BOTH inside and outside the target group - the two states exercise different validation paths; (4) re-entry is part of the exploit chain: the granted permission persists after your relationship to the entity changes.

Root cause: The updateWorkspaceMembers endpoint validated the "owner" grant by checking whether the requesting user was a member of the target group (rejecting only direct self-escalation), so removing oneself from the group bypassed the check while the granted Owner permissions still applied to every group member upon rejoining.

> Source: https://abumaryamrahmat.medium.com/%D8%A8%D8%B3%D9%85-%D8%A7%D9%84%D9%84%D9%87-%D8%A7%D9%84%D8%B1%D8%AD%D9%85%D9%86-%D8%A7%D9%84%D8%B1%D8%AD%D9%8A%D9%85-7e837698fe4b

---

## Integration-gap bugs at system seams - payment-ID representation replay ("123" vs "123.0"), shared-upstream quota exhaustion, and per-call credit drains

**Target:** crypto exchange integrated with Perfect Money (payment-ID replay -> repeated balance credit); image site forwarding uploads to Imgur; exchange using a per-call-credit PII-verification service

**Severity/Bounty:** infinite-money glitch on an exchange (self-reported, real target); minor feature DoS elsewhere

1. Frame the hunt: vulnerabilities cluster where two systems combine into one - the integrator and the integrated service parse, validate, count, or charge differently (cache vs CDN, regex vs URL library, exchange vs payment gateway).
2. Payment-ID representation replay: after paying $1 through Perfect Money, the gateway returns an ID (e.g. 123) and the exchange stores it to prevent reuse. Resubmit the identical "123" - rejected as duplicate. Resubmit "123.0": the exchange's dedup compares RAW STRINGS ("123.0" not found), but Perfect Money PARSES the value numerically (123.0 == 123) and returns payment-success - the account is credited again. Append another zero per re-credit.
3. Shared-upstream quota exhaustion: an image-upload feature forwards uploads to Imgur with no rate limit on the trigger endpoint; hammer it until IMGUR's rate limit trips - the shared quota means every other user's uploads now fail too (feature-level DoS via the upstream's limit, not the app's).
4. Per-call credit drain: a third-party PII-verification service charges the company a small credit per request; the verification endpoint has no rate limiting - rapid requests drain the company's credits directly (financial DoS through a side-effect-cost integration).
5. Technique: (1) for any used-once/nonce/ID check, try EQUIVALENT REPRESENTATIONS of the same value (numeric with trailing zeros "123.0"/"123.00", leading zeros, "+1", scientific notation, whitespace, case changes, URL-encodings) - if the local dedup compares raw and the upstream parses, the replay goes through; (2) enumerate which integrated calls cost the company money per invocation (SMS sends, PII checks, AI tokens, maps geocoding) and check the rate limit on the TRIGGER endpoint - the cost is upstream but the throttle is missing locally; (3) a shared upstream quota (Imgur, Maps, any per-account API tier) is a denial-of-service lever: exhaust it through the unthrottled front door and the feature breaks for every user; (4) read the integrated service's documentation the way the developer should have - how the upstream parses the values you submit is exactly the mismatch you are hunting.

Root cause: The exchange's duplicate-payment check compared the gateway's payment ID as a raw string while the payment gateway parsed it numerically, so equivalent textual representations bypassed the used-once check; analogous seams (unthrottled triggers in front of rate-limited or per-call-cost upstreams) produced the same class of integration-gap abuse.

> Source: https://medium.com/@khode4li/inconsistencies-663e5da2c8c5

---

## Promo/free cart items are ordinary cart items - the quantity-update endpoint multiplies the freebie

**Target:** McDelivery India (be.mcdelivery.co.in; reported May 2024, fixed within two days)

**Severity/Bounty:** fixed, no vendor response (unlimited free promo items per order)

1. Trigger an offer ("Free X burger on Y order value"): meeting the conditions and selecting the offer adds the free item to the cart with "promo_item": true and its item id visible in the cart API response (GET /cart/?business_model_id=4&restaurant_id=...).
2. Note that the free item is a NORMAL cart row with its own id - and the generic quantity-update endpoint is PUT /cart/items/<id>.
3. PUT /cart/items/<promo-item-id> repeatedly: each call increments the quantity of the promo item - 2, then 10 free burgers - while the final amount at checkout stays unchanged.
4. Confirm via the cart API (quantity: 10 on the promo item) and the payment screen (no price change).
5. Technique: (1) offer-granted items are usually inserted as regular cart entries with their own item id - test the QUANTITY endpoints (PUT/POST /cart/items/<id>, quantity parameters) against them; the promo entitlement check runs at OFFER-APPLICATION time, not at item-quantity time; (2) any "one per order" rule must be re-checked on every mutation path that touches the granted item (quantity update, re-add by id, cart merge, reorder/duplicate-order flows); (3) the item id of a freebie is exposed in the cart response - that id is the handle for the multiplication.

Root cause: The offer engine added free items as regular cart entries and the cart's quantity-update endpoint enforced no limit on items flagged promo_item, so the one-per-order promo rule existed only at offer-application time.

> Source: https://monish-basaniwal.medium.com/unlimited-free-burgers-hacking-mcdonalds-india-99feca7dc26f

---

## Mixed-stack migration seam: Next.js cart server actions merge meta-* keys into a client-side cookie cart that the legacy WooCommerce checkout copies into core price fields

**Target:** telecom e-commerce site (public program); ~$9K total for two price manipulation bugs; full write-up at author's migrated blog (blog.ayoubnouri.me/blog/when-the-price-goes-wrong)

**Severity/Bounty:** ~$9,000 combined (any item purchasable for free; negative prices reduce whole-cart total)

1. Map the migration seam first: the target had rebuilt homepage/cart/plans in Next.js while CHECKOUT still ran the original WordPress/WooCommerce stack - during staggered migrations the boundary between the two stacks is the trust boundary. Cart actions (duplicate/remove/modify/BXGX offer) all run as Next.js server actions (POST /cart/ with Next-Action: <hash> header and multipart fields like 1_$ACTION_KEY and 1_change_metaData).
2. Read the merge behavior: the change_metaData server action takes JSON like {"itemId":..., "meta-sim_type":"esim", ...} and blindly merges ANY key prefixed with meta- into the cart item's metaData array - user-supplied metadata is trusted and injected into the cart structure.
3. Test the prefix against core properties: replay the modify-item request with meta- prepended to every existing cart-item property and hostile values - e.g. {"itemId":..., "meta-regularPrice":"-779", "meta-price":"-779", "meta-lp_override_price":"-779", "meta-lp_override_sku":"...", "meta-esimOverride":"..."}. The Next.js cart page will look NORMAL (price unchanged) - do not stop there.
4. Carry it to the OTHER stack's page: proceed to checkout - the price applies there (-779, order submittable for free). Root mechanics: with no auth on the cart, all cart data lives client-side in cookies; at checkout WordPress reads the cart straight from the cookie, rebuilds it server-side for WooCommerce, and blindly copies metaData entries into the item's CORE properties including price fields. The two renders disagree because only the legacy stack performs the meta->core merge.
5. Hunt hidden price fields in sibling actions: the BXGX (Buy-X-Get-X-Free) server action (1_bxgx_offer) creates the free item and its response metaData includes a previously-unseen field poc_price - inject a custom poc_price value into the request payload to set the FREE item's price negative, which reduces the total price of the entire cart.
6. Technique: (1) at every mixed-stack seam (Next.js/legacy, SPA/legacy), diff which properties EACH stack trusts - a field that is display-only metadata on one side can be authoritative price data on the other; (2) client-side cookie carts (no auth) mean the cart object is fully attacker-authored by the time the server-side checkout reads it - enumerate every prefix/merge convention (meta-, lp_, poc_) the backend honors; (3) deferred-impact rule: a manipulation that 'does nothing' on the page where it is applied must be re-tested at every downstream consumer (checkout, payment intent, invoice, email confirmation) before declaring it dead; (4) enumerate ALL server actions on the page (Next-Action IDs), not just the one wired to the visible button - the BXGX action and the modify action shared the endpoint; (5) negative prices that reduce the whole cart (not just the item) are the impact amplifier for the report.

Root cause: The Next.js server actions blindly merged user-supplied meta-* keys into cart-item metadata stored in an unauthenticated client-side cookie, and the legacy WooCommerce checkout then copied that metadata into core item properties including price and regularPrice without re-validation - so the two-stack handoff let the client author its own prices.

> Source: https://ay0ub-n0uri.medium.com/when-the-price-goes-wrong-9k-from-2-price-manipulation-343b839bd522
