# HTML Injection — Tips

2 tips, payloads and methodology notes.

## Second-order HTML injection in transactional email templates

Find features that make the app send mail: contact/help forms, support requests, invitations, email-merge. Then check four things in order. (1) Do you actually receive the email? If not, there is no template to inject into. (2) Can you choose the recipient address? If the address is bound to your account, intercept the request and add/replace it with a victim address. (3) Is any submitted or profile data reflected in the email body? If not, change your account fields (username, first/last name, company) - these are second-order injection points, since the profile value is stored once and rendered later in mail. (4) Inject a harmless marker to confirm interpretation, e.g. `vul<strong>ne</strong>rable` - if "ne" renders bold in the received mail, HTML is interpreted. Then verify dangerous tags (`<a href>` for phishing, `<img>`/`<style>`) are not filtered, and bypass front-end filters by submitting benign values and editing the request in the proxy. Bypass server-side filters exactly like XSS.

> Source: https://medium.com/@zhero_/html-injection-in-an-email-template-f1a3fe77012c

---

## A support ticket created from an e-mail rendered the e-mail body as HTML

The company took complaints by e-mail and a staff member turned each mail into a ticket that was displayed on the website. The tester sent the payload inside the e-mail body and it fired in the browser of the person reading the ticket - so an anonymous sender reaches a trusted, authenticated page. The pattern is worth checking on every help-desk that turns mail into tickets: e-mail is untrusted input that arrives with a trusted sender, so the body must be sanitised before it is rendered. The impact is usually phishing (the payload can rewrite the ticket to look like a system message) or script execution in the staff's session.

> Source: https://medium.com/@pandeyrishu621/my-first-bug-html-injection-82bbad239934
