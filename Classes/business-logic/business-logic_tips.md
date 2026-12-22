# Business Logic — Tips

42 tips, payloads and methodology notes.

## Commerce and cart logic battery

Write the invariants FIRST (money flows). - Intercept add-to-cart and modify the request: price, unit cost, currency, product/plan ID swap towards a pricier SKU billed at the lower price. - Free/unpriced line items: quantity = -1 accepted where no price is present (credit/value moves the wrong way). - Fractional quantity (0.1) to trip odd discount/rounding paths. - Client-visible credit/balance/coupon/wallet fields: tamper in the request and in response queues; only counts if the persisted entitlement actually changes (owner-side verification). - Rounding and precision edges that always favour the client (numeric boundary battery from the logic invariants).

---

## Business Logic Errors

> Business logic errors, also known as business logic flaws, are a type of application vulnerability that stems from the application's business logic, which is the part of the program that deals with real-world business rules and processes. These rules could include things like pricing models, transaction limits, or the sequences of operations that need to be followed in a multi-step process.

> Source: PayloadAllTheThings

---

## Business Logic Errors — Methodology

Unlike other types of security vulnerabilities like SQL injection or cross-site scripting (XSS), business logic errors do not rely on problems in the code itself (like unfiltered user input). Instead, they take advantage of the normal, intended functionality of the application, but use it in ways that the developer did not anticipate and that have undesired consequences. Common examples of Business Logic Errors.

> Source: PayloadAllTheThings

---

## Currency Arbitrage

* Attempt to pay in one currency, for example, USD, and request a refund in another, like EUR. The difference in conversion rates could result in a profit.

> Source: PayloadAllTheThings

---

## Delivery Fee Manipulation

* Experiment with negative values for delivery charges to see if it reduces the final amount. * Evaluate if free delivery can be activated by modifying parameters.

> Source: PayloadAllTheThings

---

## Premium Feature Exploitation

* Explore the possibility of accessing premium account-only sections or endpoints without a valid subscription. * Purchase a premium feature, cancel it, and see if you can still use it after a refund. * Look for true/false values in requests/responses that validate premium access. Use tools like Burp's Match & Replace to alter these values for unauthorized premium access. * Review cookies or local storage for variables validating premium access.

> Source: PayloadAllTheThings

---

## Refund Feature Exploitation

* Purchase a product, ask for a refund, and see if the product remains accessible. * Look for opportunities for currency arbitrage. * Submit multiple cancellation requests for a subscription to check the possibility of multiple refunds.

> Source: PayloadAllTheThings

---

## Review Feature Testing

* Assess if you can post a product review as a verified reviewer without having purchased the item. * Attempt to provide a rating outside of the standard scale, for instance, a 0, 6 or negative number in a 1 to 5 scale system. * Test if the same user can post multiple ratings for a single product. This is useful in detecting potential race conditions. * Determine if the file upload field permits all extensions; developers often overlook protections on these endpoints. * Investigate the possibility of posting reviews impersonating other users. * Attempt Cross-Site Request Forgery (CSRF) on this feature, as it's frequently unprotected by tokens.

> Source: PayloadAllTheThings

---

## Rounding Error

The report [hackerone #176461](https://web.archive.org/web/20170303191338/https://hackerone.com/reports/176461) describes a business logic flaw in a cryptocurrency platform (using XBT/Bitcoin), where an attacker exploits a rounding error in the internal transfer system to generate money out of nothing. The attacker initiate a transfer of 0.000000005 XBT (0.5 satoshi), this is below the system's minimum precision which is 1 satoshi minimum. * Sender's balance doesn't change. The algorithm might be rounded down to 0 satoshi. * Receiver's balance increases by 1 satoshi (0.00000001). The algorithm might be rounding up to 1 satoshi. The attacker generated 0.00000001 XBT from nothing, since there's no rate limit, OTP, or fraud detection, the attacker can automate this process and repeat it infinitely, effectively printing money. In this example, instead of rounding and rejecting or enforcing a minimum transfer, it ignores the deduction from the sender and credits the receiver.

> Source: PayloadAllTheThings

---

## Thread Comment Testing

* Check if there's a limit to the number of comments on a thread. * If a user can only comment once, use race conditions to see if multiple comments can be posted. * If the system allows comments by verified or privileged users, try to mimic these parameters and see if you can comment as well. * Attempt to post comments impersonating other users.

> Source: PayloadAllTheThings

---

## Business Logic Vulnerabilities — Overview

Flaws in application logic that allow unintended behavior: price manipulation, workflow bypass, state machine abuse, encoding bypasses.

---

## Methodology — Delivery Fee Manipulation

* Experiment with negative values for delivery charges to see if it reduces the final amount.
* Evaluate if free delivery can be activated by modifying parameters.

---

## Methodology — Currency Arbitrage

* Attempt to pay in one currency, for example, USD, and request a refund in another, like EUR. The difference in conversion rates could result in a profit.

---

## Methodology — Thread Comment Testing

* Check if there's a limit to the number of comments on a thread.
* If a user can only comment once, use race conditions to see if multiple comments can be posted.
* If the system allows comments by verified or privileged users, try to mimic these parameters and see if you can comment as well.
* Attempt to post comments impersonating other users.

---

## Payment Bypass Techniques — Request Interception

Map the complete transaction state machine—cart, checkout session, payment-provider redirect, webhook/callback, order fulfillment, refund, and cancellation—and intercept every request in an authorized test account. The application must derive the paid amount, currency, order, and final status from trusted server-side state, not browser-controlled values.

- **Success**: This parameter often indicates the status of the transaction.
- **Referrer**: It might point to the source from where the request originated.
- **Callback**: This is typically used for redirecting the user after a transaction is completed.

---

## Payment Bypass Techniques — Stale Pricing State and Checkout State-Machine Abuse

A checkout can be vulnerable even when the client never submits a price. The backend may create a derived pricing object (discount, quote, promotion result, shipping selection, or checkout session) for **cart state A**, accept a later transition to **cart state B**, and then reuse the state-A pricing context. If checkout trusts only the cart/session identifier instead of rebuilding or validating all dependent pricing data, the server itself can calculate an attacker-beneficial total.

Test the workflow as a sequence of state transitions, not as isolated requests. The core probe is to create valid pricing state, mutate the cart through an accepted application action, and request checkout again without editing any explicit `price` field:

```text
record product -> cart -> checkout baseline
trigger quote/discount/promotion calculation
return to cart and intercept one state transition
change its state-controlling value and forward it
request checkout again with the same cart/session
compare the new server-generated pricing and payable amount
```

Repeat this around quantity changes, item replacement/removal, coupons, bundles, shipping methods, subscription options, and promotion activation/deactivation. After each transition, verify that `productId`, quantity, currency, subtotal, discount eligibility/value, shipping, tax, and total all describe the **same current cart state**. If exposed, also compare cart revisions, quote IDs, promotion IDs, and checkout-session IDs; an older identifier that remains valid after a dependent mutation is a strong stale-state signal.

Do not stop at a checkout preview or browser-rendered amount. Trace the reduced server-side total through order creation and the payment request/callback: if the final stage recalculates the authoritative amount, impact is limited; if it accepts and fulfills the stale lower amount, this is server-side price manipulation.

---

## Payment Bypass Techniques — Session Hijacking

1. **Session tokens**: Check whether checkout and payment tokens are unpredictable, short-lived, single-use, and bound to the correct user, cart, amount, and environment. Test replay and cross-account substitution only with engagement-owned accounts.

---

## Negative or zero reply id bypasses duplicate-tweet protection

In the GraphQL `CreateTweet` body, `variables.reply.in_reply_to_tweet_id` decides whether a tweet is a reply. Setting it to `0` or a negative integer makes the backend post the content as a new original tweet - which also sidesteps the duplicate-content protection that blocks reposting identical text. Test integer-id fields with 0/negative values wherever a control keys off object existence.

> Source: https://jayateerthag.medium.com/bypass-duplicate-tweet-protection-using-negative-tweet-id-71e6802955b4

---

## When price fields are opaque encoded strings, transplant a cheaper product's value into the expensive one

A car-rental checkout sent its price as an encoded string that would not decode with any obvious base64/hex/URL scheme. Instead of reversing it, book a cheap product, copy the encoded value from that request, and paste it into the expensive booking: the payment page accepted the cheap amount and the luxury rental went through for 1 INR. Repeat across currency, duration and plan fields, and try swapping values between two of your own carts before touching live checkout. Opaque encodings are usually integrity-unprotected client state - the server decodes the value and trusts it.

> Source: https://medium.com/@yashsancheti24/discovering-a-hidden-security-loophole-rent-luxury-cars-for-a-single-dollar-706b4a7bf101

---

## Negative withdrawal amount credited the wallet twice ($1,000)

Send a negative number to the withdrawal endpoint (`{"amount":-1000}`). On this wallet the negative withdrawal was queued, the amount was marked "frozen", and the same amount was also added to the withdrawable balance - because freezing a balance first requires it to be withdrawable. Net effect: spendable credit multiplied. Test negative values on every balance-affecting call - withdrawal, transfer, top-up, refund, fee, quantity - and watch whether a single negative amount lands in two ledgers.

> Source: https://medium.com/@mahitman1/free-wallet-topups-f814bb56640f

---

## The 'you already voted' flag lived in localStorage, so clearing it let you vote for every option

A poll recorded the vote in the browser's local storage and the server never checked whether the user had already voted. Voting for option A disabled the other options in the UI, but clearing the browser storage reset the client flag - the poll then showed "already voted" while the remaining options were enabled again, so you could vote for option B, wipe storage, and collect every option. Server-side, the first vote stayed recorded. Whenever a one-per-user action is gated by the client (a vote, a coupon, a referral, a like), the check belongs on the server: after the action, look for the flag in localStorage, sessionStorage and cookies and retry with the storage cleared.

> Source: https://shahjerry33.medium.com/client-side-cache-manipulation-the-voting-haunt-e4c84862d1d8

---

## The premium download endpoint returned the object URL for whatever id you sent

A CV builder gates the pro download behind a "you need a pro account" message, but the download button sends a request carrying the CV's id, and the server answers with an S3 link for that id. Swap the id in the request and the pro asset comes back without an entitlement check. Whenever a paywall or plan gate exists, find the request that serves the file (a signed URL, a CDN path, an export job) and replay it with another object's id - gates enforced only in the UI are not gates.

> Source: https://medium.com/@ishfaqfariq.infosec/unlocking-premium-cv-features-my-journey-to-downloading-cvs-for-free-461147e6ae63

---

## Change your account's e-mail to somebody else's and their registration is blocked forever

The profile API lets you set the e-mail on your own record (`PUT /api/v3/people/{id}` with `{"person":{"email":"..."}}`). The attacker sets it to the victim's address, then triggers the victim's registration - the app refuses to create the account because the address is already taken, and the attacker restores his own e-mail again. The result is a durable denial of service: the victim can neither register nor reset the password, because the address belongs to somebody else's profile. Test the same trick with the victim's phone number, and check whether the profile update verifies that the new address is unclaimed.

> Source: https://mufazmi.medium.com/unauthorized-email-address-change-blocks-user-account-access-200-151990a061f6

---

## The UPI payment request could be replayed, so anyone could ask anyone else for money

A shop using Razorpay produced a request carrying the payee's UPI id, a description and an amount - the payload that becomes a payment request in the victim's UPI app. That request was not bound to the session and could be re-sent, so the same payment request could be pushed to arbitrary UPI ids, spamming users with money requests they never asked for (a phishing/abuse vector). The fix: bind the payment request to the session and the order, and require the payee to initiate or confirm it server-side.

> Source: https://anudeep-vysyaraju.medium.com/how-i-sent-multiple-payment-requests-on-phonepe-paytm-and-google-pay-66c84a38e0ac

---

## The premium check was a request to a third-party service - block it and you are premium

A streaming site fetched the video content itself and then asked a third-party service whether the viewer was a premium subscriber; if not, the third party told the site to block playback. That means the entitlement decision lived outside the site: open the request in Burp and drop it (or block the third-party host in the browser), and the content plays. Any paywall that is enforced by a call the client can simply not make is a paywall you can walk through. Look for the enforcement call in the request list of every gated feature - a subscription check, a licence server, a token validation - and see what the application does when the answer never arrives.

> Source: https://abd11atarek.medium.com/easy-money-from-the-most-trivially-easy-broken-access-control-4d810af327f7

---

## The price in the invoice URL was only base64-encoded

The invoice links carried their parameters base64-encoded, which reads like protection but is not: decode the string and the price is right there in the clear. Re-encode a modified price, replay the request, and the invoice (and the payment) follows the new amount. The same shape appears in signed-but-verifiable values (a JWT whose signature is not checked, an HMAC over known fields, a `data:` blob the client parses). Test every encoded parameter by decoding it first - if you can change the meaning and the server accepts it, the encoding was never a control.

> Source: https://medium.com/@bry4nzheng/idor-insecure-direct-object-referece-price-manipulation-through-encoded-url-parameter-4232fa4758b0

---

## A negative quantity took the checkout total to zero

The cart sends the quantity of each item with the checkout request, and the server accepted a negative value: `quantity: -1` subtracted from the total instead of adding to it, and by balancing a few lines the whole checkout came to $0. The server-side invariant is "quantity is a positive integer and the total is recomputed from the catalogue prices" - neither was enforced. The same test applies to every numeric field in a checkout: quantity, price, discount, tax, shipping, coupon amount, tips, refund amounts - send 0, -1, a huge number, a fraction, `NaN`, `0x41`, an array and a string, and check that the server rejects rather than absorbs them.

> Source: https://medium.com/@bry4nzheng/idor-insecure-direct-object-reference-price-manipulation-on-private-bug-bounty-program-2527431ffcfd

---

## Card payment functionality testing checklist

When testing card payment flows, walk: known vulns/misconfig on the web server and app; default/guessable passwords; non-production/test card data in prod; transaction logic (negative amounts, zero, decimals/rounding, currency confusion, integer overflow, duplicate submission/replay of payment and refund requests); tampering with price/quantity/currency/discount client-side before submission; race conditions on wallet/balance/coupon (concurrent redemptions); tampering with payment response/callback (fake success, replayed webhook, signature bypass); OTP/3DS flow abuse; price manipulation via decimal separators and thousands separators; refund logic (over-refund, refund of uncompleted payment); and state-machine steps (skip payment step, reorder checkout, reuse stale order IDs).

> Source: https://medium.com/@kerstan/card-payment-functionality-checklist-bug-bounty-tuesday-6eab127d0126

---

## Enter wrong data - replay the successful validation response and reuse discount-code IDs at checkout

Checkout-flow probing discipline that turned into free VIP tickets: run the full purchase flow once with a VALID discount code and record every request/response; then run it with an INVALID code and diff the two traces. Then attack the seams: (1) replay the SUCCESSFUL validation response from the earlier run over the failed one (response tampering); (2) reuse the ID of a valid discount code from a previous purchase in a new purchase; (3) group IDs - some codes belong to a group and any member's ID may validate. Systems whose validation only checks one side of the pair (code exists / code belongs to this user / code not yet used) fall to one of these. Generalizes beyond discounts: any two-pass flow (validate then commit) is tested by mixing objects between the passes.

> Source: https://systemweakness.com/an-easy-way-to-find-bugs-enter-wrong-data-0765ed4e9afd

---

## Poison an object's NAME after receiving a grant, then exercise the owner's revocation - malformed names that break management workflows lock in access

In a collaboration platform with folder sharing (View/Edit/Transfer-Rights grants), creating a folder whose name starts with a newline broke the backend's path handling so badly that the owner could neither revoke the collaborator's rights nor delete the folder - the granted edit access became permanent. Malicious request: `POST /api/v1/fs?path=&rid=<resource_id>&dirname=%0aattackerfolder`. Battery: (1) after receiving a grant on an object you do not own, create/rename child objects (folders, files, projects, workspaces) with control characters at the START of the name (%0a, %0d, %00, unicode separators); (2) then have the OWNER attempt every management operation on the poisoned tree - revoke, delete, transfer, downgrade - and watch for backend errors; (3) a management operation that throws on the malformed name while the access-check path still succeeds = privilege persistence (denial-of-control: the revocation workflow is dead while the grant lives; attacker can create more such folders to lock down the workspace). Outcome: High 8.5 downgraded to Medium 6.0, $500 + $250 creativity bonus - programs pay for well-documented workflow breakage even with low confidentiality impact. Root pattern: revocation and admin logic is only ever tested against well-formed objects.

> Source: https://medium.com/@a13h1/how-a-newline-injection-in-folder-names-broke-access-revocation-750-bug-f9a73a8cd978

---

## Invite an identity the system cannot later remove - unicode/special-char emails accepted by the API but unprocessable by management operations

An org-management SaaS (Owner/Admin/Membership roles) validated invite emails client-side only: the UI rejected special/unicode characters (freePalestine@anyth.com OK, freePalestine@ányth.com blocked), but the invite API accepted them when replayed through Burp. The attacker invited their own unicode-domain email (received via Burp Collaborator - Pipedream's free custom domain is the no-Pro alternative), accepted the ADMIN-level invite - and the Owner's remove-member operation then FAILED on the unicode email: an admin account no one can remove = persistent organization takeover. Sibling of the malformed-object-name family (see the newline-folder-name tip in this file): there the poisoned identifier breaks revocation of a grant; here the poisoned IDENTITY (the email itself) breaks removal of the whole account. Battery: (1) for every input the UI validates with character rules, replay the same request through the API with unicode/special characters (accented letters, homoglyphs, control characters) - UI validation is not API validation; (2) once the malformed identity is ACCEPTED into a privileged state, exercise every management operation against it from the OWNER side (remove, demote, ban, delete) - a management op that cannot process the identifier it must act on = irremovable persistent access; (3) to receive mail for a domain you do not own, use an OOB/collaborator domain or a catch-all you control - the invite email only needs to ARRIVE once; (4) report framing: an irremovable privileged account is a permanent org takeover (a hacked or malicious admin can plant a backdoor admin the Owner cannot evict). Outcome calibration: the program REJECTED it (did not grasp the impact) - transferable mechanics matter more than the triage result.

> Source: https://xs0x.medium.com/the-unicode-trick-that-let-me-takeover-an-entire-organization-44e02fc189ee

---

## Environment cross-trust - dev-API carts with $0.00 debug pricing are honored by the production checkout

HackerOne-validated (duplicate-closed). Recon: while browsing the main production site, the frontend's async requests called a Shopify DEV subdomain (redacted-dev.myshopify.com) with a valid X-Shopify-Storefront-Access-Token exposed in the browser traffic. With the token: GraphQL introspection was enabled on the dev API - full internal schema, unreleased products (coming_soon hardware), and internal developer notes (inventory instructions naming employees). The critical flaw: dev environments carry subscriptions with debug pricing of $0.00, and the PRODUCTION checkout engine relies on cart objects created via the dev API. Exploit: (1) cartCreate mutation on the dev endpoint -> cart ID; (2) cartLinesAdd with the subscription's dev merchandiseId -> cost.totalAmount = $0.00; (3) the dev API returns a checkoutUrl that the PRODUCTION checkout takes over - a $0.00 total skips the payment gateway entirely (no card/PayPal; a billing address alone finalizes the order) -> order confirmed, months of premium service free. Root causes: production frontends pointing at dev instances; no server-side revalidation of the final price against the production catalog before checkout completes. Battery: (1) enumerate the DEV bridges: watch production page traffic for development subdomains, staging hostnames and the tokens that ride with them - a production frontend leaking a dev endpoint + its access token is an open door; (2) on any dev/staging commerce API, check introspection and hunt the debug-priced items ($0.00 test SKUs, subscriptions, entitlements); (3) the decisive test: create the cart on the DEV side and follow its checkoutUrl - if the PRODUCTION checkout honors the dev cart object (and its dev pricing), the debug price purchases a real entitlement; (4) $0.00 totals are a payment-gateway skip: no-card completion with just a billing address - price the impact as the entitlement granted, not the discount.

> Source: https://medium.com/@0xpedrop/environment-cross-trust-leveraging-staging-apis-to-buy-for-0-00-cb257e2bb605

---

## Duplicate-protection that validates the representation, not the content - re-hosting an identical RSS file at a fresh URL clones any Apple podcast

Apple Podcasts Connect, Hall of Fame February 2026, patched. To prevent spam and duplicates, Apple rejects duplicate RSS feed URLs with 403 Access Denied - but the validation compares the URL STRING only, completely ignoring the XML CONTENT of the feed. Repro: (1) pick any podcast already published on Apple Podcasts and download its .rss file; (2) upload the exact unmodified file to your own cloud storage (Google Cloud Storage or AWS S3); (3) log into Apple Podcasts Connect and submit your new storage URL - the system accepts it and creates a CLONED version of the show with the original's content and identity. Impact: show-identity hijacking, premium-content cloning, listener confusion, duplicate-feed spam. Battery: (1) wherever a platform blocks duplicates or spam (feeds, listings, app-store submissions, content uploads, review systems, username handles), identify the dedup KEY: if it is the REPRESENTATION (URL, filename, string form) rather than the CONTENT (hash, semantic identity), re-host or minimally re-encode the identical content at a fresh representation and resubmit; (2) the canonical first test is a byte-identical artifact at a new location - if that passes, the control is cosmetic; escalate to trivial re-encodings (whitespace, attribute order) only if needed; (3) frame impact in platform-trust terms (identity hijack of existing shows/listings, premium content cloning) rather than 'spam' - that framing is what moves representation-vs-content flaws from ignored to acknowledged and patched.

> Source: https://medium.com/@anas-nady/how-i-bypassed-apples-security-to-clone-any-podcast-and-got-hof-b4c878d540fd

---

## Self-asserted records become verified data - a citizen-data platform's generic record API accepts fabricated vehicles, companies, and registration identifiers with ownershipValid:true, persists them as first-class profile records, and auto-selects them to pre-fill official government forms

Real assessment finding on a public-facing citizen-data platform (government e-services). The platform maintains structured user records - contact info, VEHICLE records, business identity, business/association registration identifiers, phone numbers - whose purpose is convenience: centrally stored info automatically pre-fills future OFFICIAL forms and administrative procedures. THE FLAW: a generic create/update API ({"recordType": <type>, "content": {...}}) accepts whatever the client submits with NO server-side verification, NO validation against authoritative sources, NO confirmation the information exists. Tested with intentionally fictitious values (non-existent vehicle registration numbers, invented company names, fabricated business registration identifiers, random association numbers, arbitrary phone numbers) - every submission succeeded, and the response included "ownershipValid": true. PERSISTENCE CHANGES EVERYTHING: after reloading the profile, the fabricated records were FIRST-CLASS records - rendered throughout the UI exactly like legitimate ones, and automatically selected for form pre-filling workflows. The platform was not merely storing user assertions - it was OPERATIONALIZING them. THE SECURITY PRINCIPLE: "Validation and authorization are not the same thing." The platform correctly verified users could modify their OWN records (authorization) but never verified the records represented REALITY - blurring 'verified information' and 'user-supplied information' into indistinguishable categories. Once false information enters a trusted workflow, downstream consumers (caseworkers, partner systems, automated workflows) may reasonably assume verification already occurred - TRUST LEAKS DOWNSTREAM. "The most valuable lesson wasn't about breaking access controls. It was about understanding how easily trust can be manufactured when validation is missing." Note what this is NOT: no privilege escalation, no account takeover, no cross-user data access - the API, authentication, authorization, and input filtering all worked; the flaw is the implicit trust in unvalidated content. Battery: (1) on any platform storing structured records used in official/regulated workflows (gov e-services, citizen portals, KYC-adjacent apps, insurance/permit applications): enumerate the record TYPES (vehicle, company, registration, license numbers) and submit deliberately FICTITIOUS values - watch for authoritative-source validation (registry lookup, document check, OTP to the registered channel); (2) check the RESPONSE for verified/valid flags (ownershipValid:true on fabricated data = the finding's smoking gun); (3) check PERSISTENCE and PROPAGATION: reload the profile, then check whether the record appears in pre-fill pickers, is auto-selected in official form workflows, or is exposed to downstream/admin views - acceptance alone is a profile feature; operationalization in trusted workflows is the vulnerability; (4) frame impact on the trust boundary: fabricated records flowing into official administrative processes where caseworkers and partner systems assume prior verification - self-asserted claims laundered into verified identity fields; (5) test each record TYPE separately - vehicle and business-identity records carry the strongest eligibility/authority implications; (6) the root-cause fix shape: verify record contents against the authoritative source at creation (or mark records explicitly as self-declared and render that distinction everywhere they surface).

> Source: https://medium.com/@espadar.julian/when-verified-doesnt-mean-verified-finding-a-business-logic-flaw-in-a-citizen-data-platform-fc91a3e12dfe

---

## logic_testing: Identify logic attack surface

Identify logic attack surface

---

## logic_testing: Test transmission of data via client

Test transmission of data via client

---

## logic_testing: Test reliance on client-side input validation

Test reliance on client-side input validation

---

## logic_testing: Test multi-stage processes for logic flaws

Test multi-stage processes for logic flaws

---

## logic_testing: Test handling of incomplete input

Test handling of incomplete input

---

## logic_testing: Try modifying item prices in request/response

Try modifying item prices in request/response

---

## logic_testing: Modify quantities to -1 or 0.1

Modify quantities to -1 or 0.1

---

## logic_testing: Test OTP cross-account reuse

Test OTP cross-account reuse
