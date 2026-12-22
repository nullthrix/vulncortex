# HTTP Parameter Pollution — Techniques

1 step-by-step write-ups.

## ,800 for Sending the Same Parameter Twice: An HTTP Parameter Pollution Story That Bypassed a WAF

**Target:** Corvid Systems B2B Platform

**Severity/Bounty:** High / ,800

1. Identified that sending single unauthorized user IDs (e.g. GET /api/account/profile?userId=778) was blocked by the edge WAF with HTTP 403 Forbidden.
2. Sent a request containing duplicate userId parameters: GET /api/account/profile?userId=104&userId=778 (where 104 is the attacker's account and 778 is the victim's account).
3. The WAF inspected the first occurrence (104), found it matching the authenticated session, and permitted the request.
4. The backend application server parsed the query string by taking the last occurrence (778), returning victim account 778's profile data and bypassing the access control filter.
Root cause: Parser differential between the edge WAF (first-parameter precedence) and the backend application framework (last-parameter precedence).

> Source: https://medium.com/@t4nv1/9-800-for-sending-the-same-parameter-twice-an-http-parameter-pollution-story-that-bypassed-a-4fe6c3e15209
