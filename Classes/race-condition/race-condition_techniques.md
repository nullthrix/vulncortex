# Race Condition — Techniques

30 step-by-step write-ups.

## Breaking the Vault: Bypassing Chatbot Limits via Race Conditions & Response Manipulation

**Target:** Undisclosed Fintech Platform (AI Chatbot)

**Severity/Bounty:** Low /

1. Created 4 active chatbot conversations up to the maximum limit of 5.
2. Intercepted the initialization request for the 5th conversation (POST /api/v1/chatbot/conversations/init) and sent 3-5 concurrent requests in parallel via Turbo Intruder.
3. Obtained multiple valid conversation_id tokens simultaneously due to lack of atomic locking on the database count check.
4. Manipulated the GET /api/v1/chatbot/conversations response in Burp Suite to hide one conversation and re-enable the UI 'New Conversation' button.
5. Intercepted the backend's HTTP 429 Too Many Requests error response on subsequent creations, swapped the status to 200 OK, and injected one of the harvested valid race condition IDs.
Root cause: Missing database concurrency locks on conversation count checks paired with frontend client-side validation trust.

> Source: https://medium.com/@aazzazy772/breaking-the-vault-bypassing-chatbot-limits-via-race-conditions-response-manipulation-e8f68ce3e354

---

## One Race Condition, Nine Projects, One Shared Data

**Target:** Web Application Project Management Platform

1. Intercepted the project creation request: POST /backend/createproject/create.
2. Sent 10 concurrent creation requests with identical project names and identifiers using Burp Repeater parallel grouping.
3. The server created 9 duplicate project entries and assigned all 9 projects the exact same internal Project ID: 919909.
4. Confirmed that modifying data or uploading files in one project modified and exposed data across all 9 project instances.
Root cause: Missing database transactions and concurrency locking on the project creation handler allowed duplicate simultaneous inserts with identical identifiers.

> Source: https://medium.com/@Khouf/one-race-condition-nine-projects-one-shared-data-651e22021ea2

---

## POSIX CPU Timers TOCTOU race (CVE-2025-38352)

**Target:** N/A (reference: HACKTRICKS)

This page documents a TOCTOU race condition in Linux/Android POSIX CPU timers that can corrupt timer state and crash the kernel, and under some circumstances be steered toward privilege escalation.

- Affected component: kernel/time/posix-cpu-timers.c
- Primitive: expiry vs deletion race under task exit
- Config sensitive: CONFIG_POSIX_CPU_TIMERS_TASK_WORK=n (IRQ-context expiry path)

Quick internals recap (relevant for exploitation)
- Three CPU clocks drive accounting for timers via cpu_clock_sample():
  - CPUCLOCK_PROF: utime + stime
  - CPUCLOCK_VIRT: utime only
  - CPUCLOCK_SCHED: task_sched_runtime()
- Timer creation wires a timer to a task/pid and initializes the timerqueue nodes:

```c
static int posix_cpu_timer_create(struct k_itimer *new_timer) {
    struct pid *pid;
    rcu_read_lock();
    pid = pid_for_clock(new_timer->it_clock, false);
    if (!pid) { rcu_read_unlock(); return -EINVAL; }
    new_timer->kclock = &clock_posix_cpu;
    timerqueue_init(&new_timer->it.cpu.node);
    new_timer->it.cpu.pid = get_pid(pid);
    rcu_read_unlock();
    return 0;
}
```

- Arming inserts into a per-base timerqueue and may update the next-expiry cache:

```c
static void arm_timer(struct k_itimer *timer, struct task_struct *p) {
    struct posix_cputimer_base *base = timer_base(timer, p);
    struct cpu_timer *ctmr = &timer->it.cpu;
    u64 newexp = cpu_timer_getexpires(ctmr);
    if (!cpu_timer_enqueue(&base->tqhead, ctmr)) return;
    if (newexp < base->nextevt) base->nextevt = newexp;
}
```

- Fast path avoids expensive processing unless cached expiries indicate possible firing:

```c
static inline bool fastpath_timer_check(struct task_struct *tsk) {
    struct posix_cputimers *pct = &tsk->posix_cputimers;
    if (!expiry_cache_is_inactive(pct)) {
        u64 samples[CPUCLOCK_MAX];
        task_sample_cputime(tsk, samples);
        if (task_cputimers_expired(samples, pct))
            return true;
    }
    return false;
}
```

- Expiration collects expired timers, marks them firing, moves them off the queue; actual delivery is deferred:

```c
#define MAX_COLLECTED 20
static u64 collect_timerqueue(struct timerqueue_head *head,
                              struct list_head *firing, u64 now) {
    struct timerqueue_node *next; int i = 0;
    while ((next = timerqueue_getnext(head))) {
        struct cpu_timer *ctmr = container_of(next, struct cpu_timer, node);
        u64 expires = cpu_timer_getexpires(ctmr);
        if (++i == MAX_COLLECTED || now < expires) return expires;
        ctmr->firing = 1;                           // critical state
        rcu_assign_pointer(ctmr->handling, current);
        cpu_timer_dequeue(ctmr);
        list_add_tail(&ctmr->elist, firing);
    }
    return U64_MAX;
}
```

Two expiry-processing modes
- CONFIG_POSIX_CPU_TIMERS_TASK_WORK=y: expiry is deferred via task_work on the target task
- CONFIG_POSIX_CPU_TIMERS_TASK_WORK=n: expiry handled directly in IRQ context

POSIX CPU timer run paths

```c
void run_posix_cpu_timers(void) {
    struct task_struct *tsk = current;
    __run_posix_cpu_timers(tsk);
}
#ifdef CONFIG_POSIX_CPU_TIMERS_TASK_WORK
static inline void __run_posix_cpu_timers(struct task_struct *tsk) {
    if (WARN_ON_ONCE(tsk->posix_cputimers_work.scheduled)) return;
    tsk->posix_cputimers_work.scheduled = true;
    task_work_add(tsk, &tsk->posix_cputimers_work.work, TWA_RESUME);
}
#else
static inline void __run_posix_cpu_timers(struct task_struct *tsk) {
    lockdep_posixtimer_enter();
    handle_posix_cpu_timers(tsk);                  // IRQ-context path
    lockdep_posixtimer_exit();
}
#endif
```

In the IRQ-context path, the firing list is processed outside sighand

IRQ-context handling path

```c
static void handle_posix_cpu_timers(struct task_struct *tsk) {
    struct k_itimer *timer, *next; unsigned long flags, start;
    LIST_HEAD(firing);
    if (!lock_task_sighand(tsk, &flags)) return;   // may fail on exit
    do {
        start = READ_ONCE(jiffies); barrier();
        check_thread_timers(tsk, &firing);
        check_process_timers(tsk, &firing);
    } while (!posix_cpu_timers_enable_work(tsk, start));
    unlock_task_sighand(tsk, &flags);              // race window opens here
    list_for_each_entry_safe(timer, next, &firing, it.cpu.elist) {
        int cpu_firing;
        spin_lock(&timer->it_lock);
        list_del_init(&timer->it.cpu.elist);
        cpu_firing = timer->it.cpu.firing;         // read then reset
        timer->it.cpu.firing = 0;
        if (likely(cpu_firing >= 0)) cpu_timer_fire(timer);
        rcu_assign_pointer(timer->it.cpu.handling, NULL);
        spin_unlock(&timer->it_lock);
    }
}
```

Root cause: TOCTOU between IRQ-time expiry and concurrent deletion under task exit
Preconditions
- CONFIG_POSIX_CPU_TIMERS_TASK_WORK is disabled (IRQ path in use)
- The target task is exiting but not fully reaped
- Another thread concurrently calls posix_cpu_timer_del() for the same timer

Sequence
1) update_process_times() triggers run_posix_cpu_timers() in IRQ context for the exiting task.
2) collect_timerqueue() sets ctmr->firing = 1 and moves the timer to the temporary firing list.
3) handle_posix_cpu_timers() drops sighand via unlock_task_sighand() to deliver timers outside the lock.
4) Immediately after unlock, the exiting task can be reaped; a sibling thread executes posix_cpu_timer_del().
5) In this window, posix_cpu_timer_del() may fail to acquire state via cpu_timer_task_rcu()/lock_task_sighand() and thus skip the normal in-flight guard that checks timer->it.cpu.firing. Deletion proceeds as if not firing, corrupting state while expiry is being handled, leading to crashes/UB.

Why TASK_WORK mode is safe by design
- With CONFIG_POSIX_CPU_TIMERS_TASK_WORK=y, expiry is deferred to task_work; exit_task_work runs before exit_notify, so the IRQ-time overlap with reaping does not occur.
- Even then, if the task is already exiting, task_work_add() fails; gating on exit_state makes both modes consistent.


…
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Race timeline

**Target:** N/A (reference: HACKTRICKS)

1. Child tells the parent the worker TID via `c2p`, then blocks on the barrier.
2. Parent `PTRACE_ATTACH`es, waits in `waitpid(__WALL)`, then `PTRACE_CONT` to let the worker run and exit.
3. When heuristics (or manual operator input) suggest the timer was collected into the IRQ-side `firing` list, the parent executes `waitpid(tid, __WALL)` again to trigger release_task() and drop `tsk->sighand`.
4. Parent signals the child over `p2c` so child main can call `timer_delete(timer)` and immediately run a helper such as `wait_for_rcu()` until the timer’s RCU callback completes.
5. IRQ context eventually resumes `handle_posix_cpu_timers()` and dereferences the freed `struct k_itimer`, tripping KASAN or WARN_ON()s.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## **Hidden substates**

**Target:** N/A (reference: HACKTRICKS)

Exploiting complex race conditions often involves taking advantage of brief opportunities to interact with hidden or **unintended machine substates**. Here’s how to approach this:

1. **Identify Potential Hidden Substates**
   - Start by pinpointing endpoints that modify or interact with critical data, such as user profiles or password reset processes. Focus on:
     - **Storage**: Prefer endpoints that manipulate server-side persistent data over those handling data client-side.
     - **Action**: Look for operations that alter existing data, which are more likely to create exploitable conditions compared to those that add new data.
     - **Keying**: Successful attacks usually involve operations keyed on the same identifier, e.g., username or reset token.
2. **Conduct Initial Probing**
   - Test the identified endpoints with race condition attacks, observing for any deviations from expected outcomes. Unexpected responses or changes in application behavior can signal a vulnerability.
3. **Demonstrate the Vulnerability**
   - Narrow down the attack to the minimal number of requests needed to exploit the vulnerability, often just two. This step might require multiple attempts or automation due to the precise timing involved.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Finding hidden substates faster

**Target:** N/A (reference: HACKTRICKS)

If every raced request returns the same status/body, don't stop there. A useful workflow is:

1. Build **two near-identical requests** where only one should hit the suspected hidden branch.
2. Release them with the **same synchronization primitive** (single-packet / last-byte / last-frame) and **alternate the order** across many attempts.
3. Compare timing deltas, not just bodies. Tiny differences can reveal a hidden validation step, cache miss, backend lookup, or lock contention even when the visible response is identical.

If you confirm a timing signal first, come back and turn it into a full race exploit. For more ideas check [Timing Attacks](timing-attacks.md).
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## HTTP/2 Single-Packet Attack vs. HTTP/1.1 Last-Byte Synchronization

**Target:** N/A (reference: HACKTRICKS)

- **HTTP/2**: Supports sending two requests over a single TCP connection, reducing network jitter impact. However, due to server-side variations, two requests may not suffice for a consistent race condition exploit.
- **HTTP/1.1 'Last-Byte Sync'**: Enables the pre-sending of most parts of 20-30 requests, withholding a small fragment, which is then sent together, achieving simultaneous arrival at the server.

**Preparation for Last-Byte Sync** involves:

1. Sending headers and body data minus the final byte without ending the stream.
2. Pausing for 100ms post-initial send.
3. Disabling TCP_NODELAY to utilize Nagle's algorithm for batching final frames.
4. Pinging to warm up the connection.

The subsequent sending of withheld frames should result in their arrival in a single packet, verifiable via Wireshark. This method does not apply to static files, which are not typically involved in RC attacks.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Race layout

**Target:** N/A (reference: HACKTRICKS)

1. Build a writable tree whose final relative name is useful at the intended destination. The example uses `%TEMP%\\Flanker_{GUID}\\WindowsPowerShell\\v1.0\\bcrypt.dll`, but initially writes an OLE macro document—not a PE DLL—to `bcrypt.dll`. Content-based detection triggers the remediation while the attacker-controlled basename is preserved for the later side-load.
2. Open the directories with broad sharing and `FILE_OPEN_REPARSE_POINT`, then request an asynchronous RH oplock on the trigger with `FSCTL_REQUEST_OPLOCK`, `OPLOCK_LEVEL_CACHE_READ | OPLOCK_LEVEL_CACHE_HANDLE`, and `REQUEST_OPLOCK_INPUT_FLAG_REQUEST`. Wait for the overlapped event and use its completion as the path-switch cue. An RH oplock-break notification is advisory rather than proof that every conflicting operation is blocked, so exploitability still depends on the victim's exact open/remediation sequence.
3. After the break, remove the leaf directory with `FileDispositionInformationEx` (information class 64) using delete plus POSIX-semantics flags, close its handle, and apply an `IO_REPARSE_TAG_MOUNT_POINT` to the now-empty parent with `FSCTL_SET_REPARSE_POINT_EX`. The mount point redirects the unchanged suffix into a protected tree such as `\\SystemRoot\\System32\\WindowsPowerShell`; setting a reparse point fails if the directory is not empty, which explains the preceding deletion step.
4. Resume the privileged workflow. If it resolves the string again without proving that the directory chain and final object are the ones previously inspected, the same logical pathname now reaches the attacker-selected protected directory. In the example, success is tested by reopening `C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\bcrypt.dll` read/write from the original process; this distinguishes the confused-deputy write primitive from the later code-execution stage.
5. Replace the resulting file with the real DLL and activate a privileged loader. The PoC uses `CreateTransaction` + `CreateFileTransacted`, truncates the file, maps the DLL-sized replacement, copies the PE, and commits; TxF binds the file handle and subsequent handle-based operations to the transaction, but it is a post-race replacement mechanism rather than the source of the privilege boundary failure.
6. Finally, run an existing privileged scheduled task whose executable probes the planted adjacent filename. FalconFlank invokes `\\Microsoft\\Windows\\Application Experience\\MareBackup`, waits for the DLL to connect to `\\??\\pipe\\FALCONFLANK`, and then deletes the planted file. Do not assume a particular resulting token solely from the task name—verify the launched process, module path, integrity level, and token on the tested build.

The core audit question is therefore not “does the service validate the original input path?” but “does every privileged mutation remain bound to the same opened file and directory objects that were validated?” Holding handles across check and use, opening child objects relative to a trusted directory handle, rejecting unexpected reparse tags, and revalidating file identity before mutation close this class of pathname-substitution bug.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Exploitation workflow

**Target:** N/A (reference: HACKTRICKS)

1. **Locate the vulnerable open** – Trace the kernel path (via symbols, ETW, hypervisor tracing, or reversing) until you find an `NtOpen*`/`ObOpenObjectByName` call that walks an attacker-controlled name or a symbolic link in a user-writable directory.
2. **Replace that name with a slow path**
   - Create the long component or directory chain under `\BaseNamedObjects` (or another writable OM root).
   - Create a symbolic link so that the name the kernel expects now resolves to the slow path. You can point the vulnerable driver’s directory lookup to your structure without touching the original target.
3. **Trigger the race**
   - Thread A (victim) executes the vulnerable code and blocks inside the slow lookup.
   - Thread B (attacker) flips the guarded state (e.g., swaps a file handle, rewrites a symbolic link, toggles object security) while Thread A is occupied.
   - When Thread A resumes and performs the privileged action, it observes stale state and performs the attacker-controlled operation.
4. **Clean up** – Delete the directory chain and symbolic links to avoid leaving suspicious artifacts or breaking legitimate IPC users.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Slowdown primitive #3 – Shadow directories, hash collisions & symlink reparses (minutes instead of microseconds)

**Target:** N/A (reference: HACKTRICKS)

Object directories support **shadow directories** (fallback lookups) and bucketed hash tables for entries. Abuse both plus the 64-component symbolic-link reparse limit to multiply slowdown without exceeding the `UNICODE_STRING` length:

1. Create two directories under `\BaseNamedObjects`, e.g. `A` (shadow) and `A\A` (target). Create the second using the first as the shadow directory (`NtCreateDirectoryObjectEx`), so missing lookups in `A` fall through to `A\A`.
2. Fill each directory with thousands of **colliding names** that land in the same hash bucket (e.g., varying trailing digits while keeping the same `RtlHashUnicodeString` value). Lookups now degrade to O(n) linear scans inside a single directory.
3. Build a chain of ~63 **object manager symbolic links** that repeatedly reparse into the long `A\A\…` suffix, consuming the reparse budget. Each reparse restarts parsing from the top, multiplying the collision cost.
4. Lookup of the final component (`...\\0`) now takes **minutes** on Windows 11 when 16 000 collisions are present per directory, providing a practically guaranteed race win for one-shot kernel LPEs.

```cpp
ScopedHandle shadow = CreateDirectory(L"\\BaseNamedObjects\\A");
ScopedHandle target = CreateDirectoryEx(L"A", shadow.get(), shadow.get());
CreateCollidingEntries(shadow, 16000, dirs);
CreateCollidingEntries(target, 16000, dirs);
CreateSymlinkChain(shadow, LongSuffix(L"\\A", 16000), 63);
printf("%f\n", RunTest(LongSuffix(L"\\A", 16000) + L"\\0", 1));
```

*Why it matters*: A minutes-long slowdown turns one-shot race-based LPEs into deterministic exploits.
Root cause: N/A (reference technique, no target context)

> Source: HackTricks

---

## Partial construction race empty array token bypasses the nul

**Target:** N/A (reference: LEARNED)

1. GET /register -> csrf.
2. Flood, concurrently:
   - POST /register  (username, password, email = <name>@<allowed-domain>)  [must still
     satisfy the app's own email rule], and
   - POST /confirm?token[]=  (empty body)
   The ?token[]= form makes $_GET['token'] an empty array; PHP evaluates null == []
   as true, so a confirm landing in the token window matches the half-built user.
3. Success oracle observed: "Account registration for user <name> is successful!".
   (A normal miss returns "Incorrect token: Array".)
4. Log in with the username/password used in the winning register request, then act as
   that (now confirmed) user.
Root cause: N/A (reference technique, no target context)

---

## Example 1

**Target:** N/A (reference: PATT)

1. Send request to turbo intruder
2. Use this python code as a payload of the turbo intruder

   ```python
   def queueRequests(target, wordlists):
       engine = RequestEngine(endpoint=target.endpoint,
                           concurrentConnections=30,
                           requestsPerConnection=30,
                           pipeline=False
                           )

   for i in range(30):
       engine.queue(target.req, i)
           engine.queue(target.req, target.baseInput, gate='race1')

       engine.start(timeout=5)
   engine.openGate('race1')

       engine.complete(timeout=60)

   def handleResponse(req, interesting):
       table.add(req)
   ```

3. Now set the external HTTP header x-request: %s - :warning: This is needed by the turbo intruder
4. Click "Attack"
Root cause: N/A (reference technique, no target context)

> Source: PayloadAllTheThings

---

## Partial-construction race: empty-array token bypasses the NULL confirmation token

**Target:** N/A (reference: own notes)

## Class
Race condition / TOCTOU where a record is built in two or more queries and a dependent
endpoint can interact with the half-built record.

## Pattern to look for
- Registration (or any create-flow) that emails a confirmation/verification token.
- The record INSERT and the token WRITE are separate operations, so between them the
  token column is NULL. Signals: the create request is noticeably slower than the
  confirm request; the confirm endpoint errors differently for "missing" vs "wrong".
- A comparison of the supplied token against the stored token using PHP loose
  comparison (==), which lets a non-string value match NULL.

## Exploit (observed on the lab)
1. GET /register -> csrf.
2. Flood, concurrently:
   - POST /register  (username, password, email = <name>@<allowed-domain>)  [must still
     satisfy the app's own email rule], and
   - POST /confirm?token[]=  (empty body)
   The ?token[]= form makes $_GET['token'] an empty array; PHP evaluates null == []
   as true, so a confirm landing in the token window matches the half-built user.
3. Success oracle observed: "Account registration for user <name> is successful!".
   (A normal miss returns "Incorrect token: Array".)
4. Log in with the username/password used in the winning register request, then act as
   that (now confirmed) user.

## Why the obvious paths failed (negatives — do not re-derive)
- token=        (empty STRING) -> 403 Forbidden. Reads like the null path is patched; it
  is NOT. Only an empty ARRAY reaches the loose compare.
- token=0       -> 400 Incorrect token: 0   (no loose-compare magic-hash hit)
- token=x       -> 400 Incorrect token: x   (echoed; no SQLi)
- token missing -> 400 Missing parameter: token
- GET /confirm  -> just renders the page; the token is read from the query string only
  (POST-body token -> missing).
- Fixed simultaneous batch (1 register + N confirms) tends to finish before the window
  opens because /confirm completes faster than /register. Use a sustained in-flight
  flood so some confirms are processed late, inside the window.
- Representative tokens (username / email / password / csrf / md5) all -> 400.

## Tooling note
No raw HTTP/2 client (Turbo Intruder / h2) needed: Chromium's own single-connection H2
multiplexing, driven by Promise.all of fetch() from page.evaluate, is enough — same as
the limit-overrun race. Keep bursts modest.
Root cause: N/A (reference technique, no target context)

---

## Limit-Overrun Race Condition Bypasses a Monthly 'Thanks' Quota

**Target:** social app (bug bounty)

1. Find a feature with a monthly per-type limit (the app allowed 2 "Thanks" of the same type per month).
2. Exhaust the limit for type A, then send a type B "Thanks" and capture the request.
3. Send the request to Repeater, duplicate it ~20 times, group the tabs and choose "send group in parallel (single-packet attack)".
4. Observe that many requests return 200 while the rest hit the counter error — the check-then-update window was raced.
5. Confirm the overrun in the UI (the app displayed "Awards remaining: -9").
Root cause: The monthly Thanks limit was enforced by a check-then-update sequence with no atomicity, so a single-packet burst of parallel requests all passed the check before the counter was written.

> Source: https://medium.com/@manibharathi.b/breaking-the-rules-how-a-race-condition-allowed-me-to-bypass-the-limits-by-mani-d6840746a04e

---

## Double Race Condition Bypasses a Paid-Team Invite Limit

**Target:** public bug bounty program (team collaboration app)

1. Find the invite-members feature: after one invite the app blocks further invites unless you buy the $175 plan.
2. Capture the invite request in Burp and send it to Repeater.
3. Duplicate the request many times, group the tabs, and send them in parallel (single-packet attack) to hit the check-then-insert window.
4. Confirm multiple invites are accepted while the plan limit says one — the "double" race (invite count + seat count) both race.
5. Verify the extra members persist on the team.
Root cause: The invite limit was enforced with separate check-then-write steps for invite count and seat count, so parallel requests all passed the checks before either counter was updated.

> Source: https://sayedv2.medium.com/double-race-condition-breaking-rules-88850372afb8

---

## Race Conditions on Target's Tweet Likes and Password Reset

**Target:** Target (retailer bug bounty)

1. Capture the `like` request for a tweet and send it to Repeater.
2. Duplicate it into a group of tabs and send the whole group in parallel (single-packet attack) — the like count increases beyond the one-per-user limit.
3. Repeat on other tweets to manufacture virality.
4. For the password reset: fire multiple parallel reset requests for the victim's email.
5. Reuse a reset code across the racing requests before the server invalidates it, then set the password — account takeover with only the victim's email known.
Root cause: Like counting and reset-code validation used non-atomic check-then-write logic, so parallel requests bypassed the per-user limit and reused a reset code before it was invalidated.

> Source: https://medium.com/@elkhawaga1900/x-twitter-my-first-real-bug-7c7d26bef48f

---

## Race condition bypasses the one-team-per-user limit (Turbo Intruder)

**Target:** Private bug bounty program (team collaboration app)

**Severity/Bounty:** Not stated

1. The app lets an admin create a team and refuses further teams once one exists.
2. Fill the add-team form, intercept the submit request, send it to Turbo Intruder and drop the original.
3. Queue 20-30 copies with the engine in `race` mode so they all hit the server in the same window.
4. Several requests pass the "already has a team" check before any insert commits, so multiple teams are created for one user.
Root cause: The limit is a check-then-act on a non-transactional read, so concurrent requests all observe 'no team' and each inserts one.

> Source: https://thehemdeep.medium.com/breaking-business-logic-part-2-7-1-f19924b18783

---

## Race condition on a like button produced negative like counts ($100)

**Target:** LinkedIn-style web app (redacted)

**Severity/Bounty:** USD 100

1. Map the app as a normal user; find a post/comment like button that issues a single like request.
2. Send the like request to Burp Intruder with a null payload and ~100 requests, all fired in parallel (single-packet style / high thread count).
3. Watch the responses: the same like is processed many times, and the counter on the post goes negative.
4. Confirm by refreshing the post - the corrupted count persists server-side.
5. Report the race condition on the like counter (non-atomic read-modify-write); paid $100.
Root cause: The like counter is updated with a non-atomic read-modify-write, so concurrent requests all read the same value and apply the delta multiple times, driving the count below zero.

> Source: https://medium.com/@jodyritonga/how-i-get-100-in-just-10-minutes-b018b28645ce

---

## Bypassing a free-account creation limit with a Turbo Intruder race (30 parallel requests)

**Target:** Self-hosted bug bounty program (notes app)

**Severity/Bounty:** Not stated (marked duplicate)

1. Free accounts are capped at 3 active notes; the 4th creation is refused. That is a client-visible business rule worth testing server-side.
2. Capture the create-note request and send it to Burp Turbo Intruder.
3. Queue 30 identical requests behind one gate so they all leave at once:
   `engine = RequestEngine(endpoint=target.endpoint, concurrentConnections=30, requestsPerConnection=100, pipeline=False)` then `for i in range(30): engine.queue(target.req, target.baseInput, gate='race1')` and `engine.complete(timeout=60)`.
4. The limit check is a read-then-write with no locking, so all 30 requests see "3 notes" and pass; the account ends up with 30+ notes.
5. Confirm by browsing the account: all created notes exist and are editable.
6. Report the TOCTOU race (duplicate here, but the technique is the point) - the same shape applies to coupon redemption, invitation quotas, wallet withdrawals and one-per-user claims.
Root cause: The quota check and the object creation are separate steps without an atomic lock or unique constraint, so concurrent requests all pass the limit check before any of them is committed.

> Source: https://medium.com/@soyelmago/bypassing-a-creation-limit-on-free-accounts-a-race-condition-vulnerability-in-bug-bounty-program-33e69592d36a

---

## A race won with HTTP pipelining: two videos prepared for download although only one is allowed at a time

**Target:** Video platform (bug bounty)

**Severity/Bounty:** Accepted by the vendor (confirmed by James Kettle)

1. The rule: a user may prepare only one video for download at a time; the preparation happens in `POST /video/generate`.
2. Every parallel approach failed - Burp Intruder, threads, manual repetition - because the server serialised the requests, but pipelining did not: the check and the write are not atomic.
3. Find a cheap static asset that the origin serves instantly (`GET /images/apple-touch-icon.png`) and use it as the leading request in the pipeline: the connection is kept busy while your real request is already in flight.
4. Pipeline the asset request together with the `POST /video/generate` request, so both are processed back to back without a round trip between them.
5. The result: two videos prepared for download at the same time, and the second response only shows up when the connection is reused - so read both responses, not just the last one.
6. Report it as a pipelining race: the limit check and the counter update must happen in one atomic step, and the endpoint should be idempotent per user.
Root cause: The one-item-per-user limit was enforced with a non-atomic check-then-update, so two requests pipelined on one connection were both accepted.

> Source: https://infosecwriteups.com/race-conditions-with-pipelining-9034358a2781

---

## Medium claps race condition - single-packet attack drives any article/comment clap count negative

**Target:** Medium

**Severity/Bounty:** -> (not paid)

1. Understand the flow: a user has a clap budget (50 per post); the server checks budget >= clapsToAdd, then decrements the user's budget and increments the post's count.
2. Capture the clap request; use Burp Suite v2023.9.1+ (single-packet attack, HTTP/2) to send many clap requests simultaneously in one TCP packet on one connection.
3. The server processes the budget check on multiple parallel threads: the budget 50 gets decremented several times (e.g. 5 requests -> -200) before the post increment, so the POST's clap count goes negative.
4. Every future genuine clap from other users then feeds the negative number (200+ claps needed to return to 0) - any article/comment's claps can be zeroed or bricked on command, site-wide, affecting Partner Program revenue and reputation.
5. Also works on the clap-removal (-1) path which has a delay before applying, creating a second race window.

Root cause: The clap budget check-and-decrement is not atomic - concurrent requests within the same connection (single-packet technique) decrement one budget multiple times, producing negative post clap counts. (Medium fixed it but did not pay.)

> Source: https://medium.com/@super_burgundy_weasel_439/how-i-hacked-medium-and-they-didnt-pay-me-f6c89cca3af7

---

## Race condition in multi-step OTP login - parallel init-email + check-otp requests authenticate as the victim

**Target:** large-cap eCommerce company

**Severity/Bounty:** -> (full account takeover)

1. The login is a multi-step OTP flow: initialize-email, send-OTP and check-OTP requests all carry a flowId that binds the flow to a specific user account.
2. Requests can be sent out of order (initialize an email after sending the OTP), creating inconsistent states.
3. Initiate the flow with the ATTACKER's email and receive the OTP normally.
4. In Burp Repeater, send two requests in parallel: init-email with the VICTIM's email (same flowId) and check-otp with the attacker's received OTP.
5. The two operations are processed by different backend threads simultaneously: the email attached to the flow becomes the victim's while the OTP (issued to the attacker) validates - the session is created for the victim's account.
6. Technique enabled by the post-'Smashing the State Machine' turbo-intruder/Repeater parallel-request capability.

Root cause: The flow's email-binding step and OTP-verification step run on separate threads without synchronization, so racing them re-binds the flow to the victim while validating the attacker's OTP.

> Source: https://medium.com/@keizobugbounty/race-condition-authentication-bypass-leads-to-full-account-takeover-6b5c9bc0a54d

---

## Worldcoin World ID SDK race condition - parallel verify requests bypass the unique-human action limit

**Target:** Worldcoin / World ID cloud SDK (Tools for Humanity, HackerOne)

**Severity/Bounty:** $3,000 (High)

1. Understand the target: the cloud-based World ID SDK lets apps enforce per-human action limits (e.g. 1 vote per verified human); the verify operation checks a nullifier before counting a use.
2. Capture the verify request in Burp Repeater; duplicate the request ~20 times into one Repeater group.
3. Use Burp Pro's 'Send in Parallel' (single-packet style) to fire all 20 at once - 20 verifications of the same unique human succeed where only 1-2 should.
4. Root confirmation in source (project is open source): canVerifyForAction appends the nullifier to an array and checks array length with no lock, so parallel requests all pass the check.
5. Impact: bypass of any preset verification limit (e.g. 20 votes where 1 is allowed) on every app relying on the SDK.
6. Fix applied by the team: database-backed nullifier tables creating an artificial lock; uses counted via the DB instead of array length.
7. Note: only the Cloud implementation is vulnerable - the Blockchain version requires transaction finality.

Root cause: The nullifier single-use check in canVerifyForAction is a non-atomic read-then-append, so concurrent parallel requests all observe the pre-increment state and are all accepted.

> Source: https://medium.com/@gonzo-hacks/the-fast-and-the-curious-finding-a-race-condition-in-worldcoin-621c89bfbd61

---

## Multi-endpoint single-packet race - join-class + role-change requests fired together grant class admin

**Target:** class-management web app (private program)

**Severity/Bounty:** low severity (inconsistent, ~4/10)

1. Map the role model: joining/being invited to a class sets your user_id to 0; user_id must be 3 to perform admin actions (adding/removing users in the class).
2. Find the role-change request an admin uses, performed from an ATTACKER-controlled class, and note the class_id parameter it carries.
3. Group two requests in Burp Repeater: (a) request-to-join the VICTIM's class, (b) the role-change request with class_id changed to the victim's class.
4. Send both in the same packet (single-packet attack) - during the race window you are connected to the class but your user_id is not yet set to 0, so the role change elevates you to admin in the victim's class.
5. Caveats observed: the attack is inconsistent (~4 of 10 classes) and one-shot per class (once joined, your id is 0 there) - program closed it as low severity.

Root cause: The join flow and the role-assignment flow are not synchronized: between connection and user_id assignment there is a race window where an admin-level role change on the same class is accepted.

> Source: https://medium.com/@0x3adly/how-i-almost-got-2k-through-a-race-condition-3b09232b3a25

---

## Change-email race condition - Devise send/DB inconsistency enables arbitrary email forgery

**Target:** www.vidio.com (Devise-based email change)

**Severity/Bounty:** -> (arbitrary email forgery)

1. Log in as the attacker and open the email setting page https://www.vidio.com/dashboard/setting/email.
2. Submit a victim email in the form and intercept the PATCH /dashboard/setting/email request (body user[email]=...).
3. Send it to Turbo Intruder and adapt examples/race-single-packet-attack.py: RequestEngine(endpoint=target.endpoint, concurrentConnections=1, engine=Engine.BURP2), queue the same request twice behind one gate - once with the VICTIM's email and once with the ATTACKER's email - then engine.openGate('race1') to fire both in one packet.
4. Both requests process concurrently: send_devise_notification is invoked with the email passed as an argument (the victim's address) while the email body - including the confirmation_link - is generated from user.unconfirmed_email read from the database (set to the attacker's email by the second racing request).
5. Result: the VICTIM receives a genuine platform email (correct sender, genuine look) containing the attacker's confirmation link - arbitrary email forgery / phishing-grade primitive.
6. Retry on failure: the race window is probabilistic. Same root class as the GitLab Devise race (already patched upstream there).

Root cause: Devise's email dispatch uses the call-argument address while the body is rendered from the database value, creating a race window where the destination and the confirmation content can be made to belong to different email addresses.

> Source: https://medium.com/@blackarazi/race-condition-on-change-email-leads-to-arbitrary-email-forgery-741b720ac840

---

## TOCTOU race on team-role assignment - three parallel requests grant System Administrator (P1)

**Target:** Bugcrowd program (deployable app, Spanish write-up)

**Severity/Bounty:** P1 (4-figure bounty)

1. Model the permission system: User Roles (with privileges) -> Teams (assigned roles) -> Users (added to teams, inheriting permissions). Direct self-assignment of System Administrator fails with an error.
2. Probe each atomic action: creating a new User Role WITH the System Administrator privilege - ALLOWED. Assigning that role to a new team - ALLOWED. Adding a user to the team holding the max-privilege role - BLOCKED.
3. Observe the validation order: the user-to-team check reads the team's CURRENT roles; removing the role from the team makes adding the user allowed again.
4. Prepare three requests in separate Burp Repeater tabs: (1) add user to the new (still role-less) team, (2) assign the new role to the team, (3) grant the System Administrator privilege to the role.
5. Group the tabs and switch the group to send in PARALLEL - all three succeed: the user-assignment validation ran before the privilege landed on the team.
6. Result: your user now holds System Administrator - full application configuration control. Reported with exploitation videos; triaged in a week, P1, first 4-figure bounty.
7. Technique: when a workflow validates step N against state that step N+1 changes, race the steps in parallel - the check-theater passes while the end state is privileged.

Root cause: The user-to-team assignment validates the team's current privileges at check time rather than at commit time, so racing the role-grant and user-assignment requests creates a privileged end state that sequential requests can never reach.

> Source: https://medium.com/@duality084/privilege-escalation-mediante-race-condition-0254df6ffbd8

---

## Scratch-reward single-packet race - the same scratch card credited five times

**Target:** mobile app with refer-a-friend rewards

**Severity/Bounty:** -> (money credited 5x, withdrawable)

1. Create two accounts; use account A to invite account B - both earn a scratch-card reward ($1-$100 random).
2. Turn on Burp intercept and send the scratch request; capture the reward-claim request.
3. Send it to Turbo Intruder (Burp extension) and select the examples/race-single-packet-attack.py script.
4. Add the $S= placeholder on the request value and click Attack - the script fires the request ~100 times in a single TCP packet.
5. The server cannot process the concurrent claims atomically: the reward is credited multiple times ('The money has been added to my account 5 times and is now available for withdrawal').
6. Technique: any one-time reward/claim/scratch/coupon endpoint is a race candidate - single-packet attack with the value as the only variable.

Root cause: The reward-claim endpoint does not atomically check-and-set the one-time reward state, so concurrently arriving claims in one packet each pass the not-yet-consumed check.

> Source: https://medium.com/@dr4040x00/real-world-example-of-race-condition-exploits-adding-money-c8fe62964067

---

## CVE-2024-28999 SolarWinds Orion login race - lockout beaten by parallel requests, valid .ASPXAUTH from a locked account

**Target:** SolarWinds Orion /Orion/Login.aspx (CVE-2024-28999)

**Severity/Bounty:** CVSS 8.1 NIST / 6.4 CNA (CWE-362)

1. Configure/observe the lockout policy: account locks for 15 minutes after 5 failed logins.
2. Baseline (sequential): send 6 wrong passwords one-by-one - account locks; the 7th request with the CORRECT password is rejected (lock enforced).
3. Race exploitation: send the same requests CONCURRENTLY - all in one parallel burst (single packet) - the lockout counter and the authentication check race, the account does not lock mid-flight, and the correct-password request succeeds.
4. Refinement (removing ASP.NET_SessionId): by default each request carries a different ASP.NET_SessionId cookie. STRIP the session cookie from all requests and send them in parallel: (a) wrong passwords all return 200 OK; (b) the correct password returns 302 Found; (c) the account DOES lock - but the 302 response hands the attacker a valid .ASPXAUTH authentication cookie.
5. Result: even though the account ends up locked, the attacker holds a valid session cookie and can use the system - locked account, authenticated session.
6. Exploit/PoC: github.com/HussainFathy/CVE-2024-28999.
7. Technique: (1) lockout thresholds are sequential-state machines - concurrency is the universal bypass; test single-packet/burst timing on ANY lockout or rate-limit counter tied to authentication; (2) in ASP.NET stacks, strip the session cookie so all racing requests share server-side state handling - response-code deltas (200 vs 302) then cleanly identify the correct password; (3) the strongest impact framing for this class is 'authentication succeeds despite the lock' - capture the auth cookie from the racing response as proof; (4) dictionaries work again: lockout was the only brute-force brake.

Root cause: The login endpoint incremented and checked the lockout counter without synchronization against concurrent authentication requests, allowing parallel requests to validate credentials before the lock took effect and to obtain a valid authentication cookie from an account that ends up locked.

> Source: https://medium.com/@0xSphinx/cve-2024-28999-solarwinds-race-condition-62e175339b46

---

## Same OTP to two phones - racing the time-seeded OTP generation

**Target:** secure website with phone-number + OTP login

**Severity/Bounty:** account takeover

1. Phone-number + OTP login: enter the phone number, receive an OTP, validate it. The standard battery failed: brute force is blocked (3 failed attempts invalidate the OTP, plus a rate limit on validation), the OTP is not leaked in the response, and parameter-removal bypasses do not work.
2. Race the GENERATION, not the validation: send OTP requests for TWO DIFFERENT phone numbers simultaneously (parallel requests - Burp Repeater send-group or Turbo Intruder).
3. The OTP generation is time-dependent: both simultaneous requests produce the IDENTICAL code - the same OTP is delivered to both phones.
4. Attacker flow: request an OTP for your OWN phone and for the VICTIM's phone at the same time; the code that arrives on your phone equals the victim's code.
5. Enter the attacker-received code into the victim's login flow - the single legitimate validation succeeds and the victim's account is taken over.
6. Technique: (1) when OTP entropy looks weak, race the generation endpoint with requests for two different identities at once - a time/seed-derived code collides across accounts; (2) the attacker never needs the victim's phone - the collision delivers the code to YOUR phone; (3) this variant survives rate limits and attempt caps because it makes exactly ONE legitimate validation attempt per identity; pair it with (not instead of) the standard OTP battery.

Root cause: OTP codes were generated from a time-dependent seed, so OTP requests for different phone numbers issued simultaneously produced identical codes, allowing an attacker to receive the victim's OTP on their own phone and validate it in the victim's login.

> Source: https://medium.com/@raxomara/account-takeover-same-otp-81bfba35d9b3

---

## Race the state transition that makes a field immutable - invitation-acceptance vs email update poisons ownership transfer

**Target:** HackerOne public program (project platform, account.example.com + project.example.com split)

**Severity/Bounty:** triaged low, but the chain yields full project ownership takeover

1. Map the ownership-transfer logic: only the project owner can transfer ownership by entering the target's email; if the target email is NOT a project member an invitation is sent (must be accepted), but if the email IS already a member the transfer is INSTANT.
2. Probe member-edit for UI-omitted parameters: the pending invitee's email could not be changed through the UI, but adding an "email" field to the UpdateStaffMember request body (GraphQL-style operation with a details:{} object) changed it - active members' emails stayed immutable.
3. Pin down WHEN the email becomes immutable: testing across account states showed the invited user's email freezes only at the moment the invitation is ACCEPTED (pending -> active transition).
4. Set up the race: tab A holds the invitation-acceptance form open; tab B holds the member-edit (pin update) request, with a Burp match-and-replace rule rewriting "details":{"pin": to "details":{"email":"new_owner@example.com","pin": so the edit also carries the email change.
5. Queue both requests behind Burp intercept, then release: acceptance first, email update immediately after - the update lands AFTER acceptance but BEFORE the immutability flag takes effect, so the now-ACTIVE member's email is changed.
6. Observe the split: the login email on the account domain stays attacker@example.com, but the project domain shows new_owner@example.com (profile updates on the account domain revert the project-domain copy).
7. Poison the transfer: when the project owner transfers ownership to new_owner@example.com, the system finds that email already "in the project" (the poisoned member record) and transfers INSTANTLY - control lands on the attacker's account.
8. Technique: (1) for every field documented as immutable, find the exact state transition that freezes it and race an update request across that boundary (queue acceptance + update behind one intercept release); (2) UI-omitted parameters in edit endpoints are the race's vehicle - append the frozen field to an unrelated edit operation; (3) cross-domain/state-store mismatches are exploit primitives: a poisoned secondary store can redirect irreversible owner-level lookups (instant-transfer member matching) to the attacker.

Root cause: The email-immutability flag was set after the invitation-acceptance transaction committed, leaving a TOCTOU window where a concurrent member-edit request could still change the email of an active member; the project-domain email store then diverged from the account-domain one, and the ownership-transfer lookup matched members against the poisoned project-domain email, granting instant transfer to the attacker's member record.

> Source: https://medium.com/@mrasg/how-a-race-condition-became-an-account-takeover-vulnerability-756f14990f38
