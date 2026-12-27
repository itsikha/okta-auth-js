# תוכנית ביצוע — קוקפיט אישי לצי סוכנים

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** סריקה שעתית של כל הסוכנים, תור החלטות אחד, התראת פוש אחת כשמישהו תקוע, ומענה אחד שמשחרר את הסוכן הנכון.

**Architecture:** שתי שכבות. **לוגיקה טהורה** — ספריית Node בלי רשת ובלי תלויות, שמקבלת רשומות סשנים כ‑JSON ומחזירה תור, התראה ופעולות; זה כל מה שנבדק בבדיקות. **שכבת ביצוע** — סוכן שמופעל ממשימה מתוזמנת, שולף את הסשנים דרך כלי ה‑MCP, מעביר אותם ללוגיקה, ומבצע את הפעולות שהיא החזירה. הפרדה זו היא הסיבה שאפשר לבדוק הכול מקומית בלי לגעת בצי האמיתי.

**Tech Stack:** Node 20+, ESM, בלי תלויות ריצה, בדיקות עם `node --test` המובנה. מאגר פרטי ב‑GitHub לקוד ולמצב.

**Spec:** `docs/superpowers/specs/2026-12-25-agent-cockpit-design.md`

## Global Constraints

- **ערוץ התראה:** פוש מובנה בלבד. הודעה של שורה אחת, **עד 200 תווים**, בלי Markdown.
- **סודות לא עוברים בקוקפיט לעולם.** לא בהתראה ולא בהודעת מענה.
- **הגדרת "חסום"** לפי סעיף 7.1 במפרט: נכנס לתור רק סשן שסיים תור בבקשה מפורשת, או שנכשל/נעצר באמצע. סשן שסיים ואינו ממתין לדבר — לא בתור. ארכיון — לא בתור.
- **סף דיווח חוזר:** פריט שכבר דווח ולא השתנה מדווח שוב רק אחרי **24 שעות**.
- **קודים קבועים** לכל סשן (`K3`, `M8`), לכל אורך חייו, ולעולם לא ממוחזרים.
- **שני סוגי פריטים:** `answerable` (אפשר לשחרר בהודעה) ו‑`human_only` (דורש את המשתמש באפליקציה, מגיע עם קישור).
- **שתיקה היא תשובה תקפה.** אין החלטה לקבל — אין התראה.
- **אין הבטחת אכיפה מונעת.** הקוקפיט צופה ומדווח; הוא אינו חוסם פעולות בזמן אמת.
- **שפה:** טקסט שהמשתמש רואה — עברית. מזהים, שמות קבצים ופונקציות — אנגלית.

## Review Focus

1. **טקסט "מה נדרש" שמכיל מחרוזת שנראית כמפתח או אסימון** — חייב להיחסם לפני שהוא נכנס להתראה (Task 3).
2. **מענה עם קוד שכבר אינו רלוונטי** — אסור שינותב לסשן אחר; חייב להיענות "הקוד אינו רלוונטי" (Task 5).
3. **אפס סשנים חסומים** — חייבת להיות שתיקה מוחלטת, לא הודעת "הכול תקין" (Task 4).
4. **רשימת סשנים חלקית** (`has_more` אמת) — אסור להסיק "אין ממתינים"; הסריקה חייבת לסמן את עצמה כלא שלמה (Task 6).
5. **תור ארוך מ‑200 תווים** — חיתוך דטרמיניסטי שמשאיר את הוותיקים ומוסיף מונה לשאר (Task 4).

---

## דרישה מקדימה (חוסמת שמירה, לא פיתוח)

- [ ] **P1: גישת GitHub ומאגר פרטי**

הדחיפה נכשלה ב‑403: לקלוד אין גישה למאגרי המשתמש בסשן הזה. המשתמש מחבר מחדש את GitHub ומתקין את האפליקציה על החשבון, ואז נוצר מאגר פרטי בשם `agent-cockpit`.
עד שזה קורה — הפיתוח והבדיקות רצים מקומית ב‑`/home/user/agent-cockpit`, והמצב נשמר בקובץ מקומי. אין צורך להמתין לזה כדי להתחיל.

## File Structure

| קובץ | אחריות |
|---|---|
| `src/classify.js` | רשומת סשן אחת → סיווג, האם חסום, ומה נדרש |
| `src/codes.js` | הקצאת קוד קבוע לסשן ושמירתו |
| `src/diff.js` | השוואה למצב קודם: מה חדש, מה השתנה, מה כשל, משך חסימה |
| `src/kind.js` | סוג הפריט (`answerable` / `human_only`) וחסימת סודות |
| `src/notify.js` | הרכבת שורת ההתראה, כולל חיתוך ל‑200 תווים |
| `src/reply.js` | פענוח מענה המשתמש → פעולה מכוונת |
| `src/state.js` | קריאה וכתיבה של קובץ המצב |
| `bin/cockpit.js` | ממשק שורת הפקודה: `scan` ו‑`reply` |
| `RUNBOOK.md` | ההנחיות שהסוכן המתוזמן מבצע בכל הפעלה |
| `test/*.test.js` | בדיקה לכל מודול |

---

### Task 1: סיווג סשן

**Files:**
- Create: `src/classify.js`, `test/classify.test.js`

**Interfaces:**
- Produces: `classify(session) -> { id, title, bucket, blocked, needsAction, failed, updatedAt }` כאשר `bucket` הוא `'working' | 'blocked' | 'failed' | 'done' | 'archived'`.

- [ ] **Step 1: Write the failing test**

```js
test('session with needs_action is blocked', () => {
  const r = classify({ id: 's1', title: 'a', status_bucket: 'SESSION_STATUS_BUCKET_BLOCKED',
    post_turn_summary: { needs_action: 'paste the key' }, updated_at: '2026-12-25T05:00:00Z' });
  assert.equal(r.blocked, true);
  assert.equal(r.needsAction, 'paste the key');
});
test('completed session without needs_action is not blocked', () => {
  assert.equal(classify({ id: 's2', status_bucket: 'SESSION_STATUS_BUCKET_COMPLETED',
    post_turn_summary: { recent_action: 'done' } }).blocked, false);
});
test('failed session is reported even with nothing to answer', () => {
  const r = classify({ id: 's3', status_bucket: 'SESSION_STATUS_BUCKET_FAILED' });
  assert.equal(r.failed, true);
  assert.equal(r.blocked, true);
});
test('archived session is excluded', () => {
  assert.equal(classify({ id: 's4', session_status: 'SESSION_STATUS_ARCHIVED' }).bucket, 'archived');
});
```

- [ ] **Step 2: Run test to verify it fails** — `node --test test/classify.test.js` → FAIL, אין `classify`
- [ ] **Step 3: Implement `classify(session)` in `src/classify.js`** — ארכיון גובר על כל סיווג אחר; `failed` תמיד `blocked: true` אך מסומן לידיעה בלבד.
- [ ] **Step 4: Run test to verify it passes** — PASS
- [ ] **Step 5: Commit** — `git add src/classify.js test/classify.test.js && git commit -m "classify fleet sessions"`

### Task 2: קודים קבועים והשוואה למצב קודם

**Files:**
- Create: `src/codes.js`, `src/diff.js`, `test/diff.test.js`

**Interfaces:**
- Consumes: `classify` מ‑Task 1.
- Produces: `assignCode(sessionId, state) -> string` ו‑`diff(classified[], state, now) -> { items: QueueItem[], incomplete: boolean }`, כאשר `QueueItem = { code, id, title, needsAction, failed, blockedSince, blockedHours, isNew, shouldReport }`.

- [ ] **Step 1: Write the failing test**

```js
test('a code stays with the same session across scans', () => {
  const s = {}; const c1 = assignCode('s1', s); const c2 = assignCode('s1', s);
  assert.equal(c1, c2);
});
test('a released code is never reused', () => {
  const s = {}; const c = assignCode('s1', s); delete s.codes.s1.active;
  assert.notEqual(assignCode('s2', s), c);
});
test('blockedHours counts from the first scan that saw the block', () => {
  const state = { items: { s1: { blockedSince: '2026-12-12T17:41:00Z' } } };
  const { items } = diff([{ id: 's1', blocked: true }], state, new Date('2026-12-25T17:41:00Z'));
  assert.equal(items[0].blockedHours, 312);
});
test('an unchanged item is not re-reported before 24h', () => {
  const state = { items: { s1: { lastReportedAt: '2026-12-25T10:00:00Z', needsAction: 'x' } } };
  const { items } = diff([{ id: 's1', blocked: true, needsAction: 'x' }], state, new Date('2026-12-25T20:00:00Z'));
  assert.equal(items[0].shouldReport, false);
});
test('an unchanged item is re-reported after 24h', () => { /* same, +25h → true */ });
```

- [ ] **Step 2: Run test to verify it fails** — FAIL
- [ ] **Step 3: Implement `assignCode` and `diff`** — קוד = אות ראשונה מהכותרת באנגלית, או `X`, ועוד מונה רץ; הקודים נשמרים במצב ואינם ממוחזרים.
- [ ] **Step 4: Run test to verify it passes** — PASS
- [ ] **Step 5: Commit**

### Task 3: סוג הפריט וחסימת סודות

**Files:**
- Create: `src/kind.js`, `test/kind.test.js`

**Interfaces:**
- Produces: `itemKind(item) -> { kind: 'answerable' | 'human_only', reason, safeText }`.

- [ ] **Step 1: Write the failing test**

```js
test('a plain question is answerable', () => {
  assert.equal(itemKind({ needsAction: 'האם השלבים קשים מדי?' }).kind, 'answerable');
});
test('a request for a key is human_only', () => {
  assert.equal(itemKind({ needsAction: 'paste the Monitor API key in settings' }).kind, 'human_only');
});
test('install or permission prompts are human_only', () => {
  assert.equal(itemKind({ needsAction: 'click the install button on the card' }).kind, 'human_only');
});
test('a key-like string never reaches safeText', () => {        // Review Focus 1
  const r = itemKind({ needsAction: 'use sk-abc123def456ghi789jkl012mno345pqr' });
  assert.ok(!r.safeText.includes('sk-abc123def456'));
  assert.equal(r.kind, 'human_only');
});
test('a failed item is informational, not answerable', () => {
  assert.equal(itemKind({ failed: true }).kind, 'human_only');
});
```

- [ ] **Step 2: Run test to verify it fails** — FAIL
- [ ] **Step 3: Implement `itemKind(item)`** — זיהוי לפי מילות מפתח (key/token/secret/password/מפתח/סיסמה, install/התקן, approve/אישור) ולפי תבנית מחרוזת ארוכה בלי רווחים; `safeText` מחליף כל התאמה ב‑`[הוסתר]`.
- [ ] **Step 4: Run test to verify it passes** — PASS
- [ ] **Step 5: Commit**

### Task 4: הרכבת ההתראה

**Files:**
- Create: `src/notify.js`, `test/notify.test.js`

**Interfaces:**
- Consumes: פריטים אחרי העשרה — `QueueItem` מ‑Task 2 בתוספת `{ kind, safeText }` מ‑Task 3. המיזוג עצמו נעשה ב‑`bin/cockpit.js` (Task 6), ולכן `buildNotification` אינה קוראת ל‑`itemKind` בעצמה.
- Produces: `buildNotification(items) -> string | null`.

- [ ] **Step 1: Write the failing test**

```js
test('no reportable items produces no notification', () => {      // Review Focus 3
  assert.equal(buildNotification([]), null);
  assert.equal(buildNotification([{ shouldReport: false }]), null);
});
test('oldest block comes first and its age is shown', () => {
  const s = buildNotification([{ code: 'K3', blockedHours: 2, shouldReport: true, title: 'דלתות' },
                               { code: 'M8', blockedHours: 312, shouldReport: true, title: 'רייזאפ' }]);
  assert.ok(s.indexOf('M8') < s.indexOf('K3'));
  assert.ok(s.includes('13 יום'));
});
test('notification never exceeds 200 characters', () => {          // Review Focus 5
  const many = Array.from({ length: 30 }, (_, i) => ({ code: 'A' + i, blockedHours: i, shouldReport: true, title: 'כותרת ארוכה מאוד '.repeat(3) }));
  const s = buildNotification(many);
  assert.ok(s.length <= 200);
  assert.ok(/ועוד \d+/.test(s));
});
test('single line, no markdown', () => { assert.ok(!/[\n*_`]/.test(buildNotification([/* one item */]))); });
```

- [ ] **Step 2: Run test to verify it fails** — FAIL
- [ ] **Step 3: Implement `buildNotification(items)`** — מסננת `shouldReport`, ממיינת לפי `blockedHours` יורד, משתמשת ב‑`safeText`, ומוסיפה `ועוד N` כשחותכת.
- [ ] **Step 4: Run test to verify it passes** — PASS
- [ ] **Step 5: Commit**

### Task 5: פענוח מענה וניתוב פעולה

**Files:**
- Create: `src/reply.js`, `test/reply.test.js`

**Interfaces:**
- Produces: `parseReply(text, state) -> { action: 'send' | 'interrupt' | 'noise' | 'unknown_code' | 'unparsed', sessionId?, message?, response }`.

- [ ] **Step 1: Write the failing test**

```js
test('code plus text routes a message to that session', () => {
  const r = parseReply('K3 המשך בלי זה', { codes: { s9: { code: 'K3', active: true } } });
  assert.deepEqual([r.action, r.sessionId, r.message], ['send', 's9', 'המשך בלי זה']);
});
test('stop routes an interrupt', () => {
  assert.equal(parseReply('K3 עצור', { codes: { s9: { code: 'K3', active: true } } }).action, 'interrupt');
});
test('noise marks feedback without touching the session', () => {
  const r = parseReply('K3 רעש', { codes: { s9: { code: 'K3', active: true } } });
  assert.equal(r.action, 'noise');
  assert.equal(r.sessionId, undefined);
});
test('an inactive code is refused, never rerouted', () => {        // Review Focus 2
  const r = parseReply('K3 עצור', { codes: { s9: { code: 'K3', active: false } } });
  assert.equal(r.action, 'unknown_code');
  assert.match(r.response, /אינו רלוונטי/);
});
test('a secret in the reply is refused before sending', () => {
  assert.equal(parseReply('K3 sk-abc123def456ghi789jkl012', { codes: { s9: { code: 'K3', active: true } } }).action, 'unparsed');
});
```

- [ ] **Step 2: Run test to verify it fails** — FAIL
- [ ] **Step 3: Implement `parseReply(text, state)`** — קוד בתחילת ההודעה; `עצור`/`stop` → `interrupt`; `רעש`/`noise` → `noise`; בדיקת סוד לפני כל `send`.
- [ ] **Step 4: Run test to verify it passes** — PASS
- [ ] **Step 5: Commit**

### Task 6: מצב, שלמות הסריקה וממשק שורת הפקודה

**Files:**
- Create: `src/state.js`, `bin/cockpit.js`, `test/cli.test.js`

**Interfaces:**
- Consumes: כל המודולים הקודמים.
- Produces: `cockpit scan --input <sessions.json> --state <state.json>` שמדפיסה `{ notification, items, incomplete }` ל‑stdout, ו‑`cockpit reply --text "<...>" --state <state.json>` שמדפיסה את הפעולה המכוונת. שתיהן כותבות את המצב בחזרה.

- [ ] **Step 1: Write the failing test**

```js
test('an incomplete session list is flagged and never reported as empty', () => {  // Review Focus 4
  const out = runScan({ data: [], has_more: true });
  assert.equal(out.incomplete, true);
  assert.match(out.notification ?? '', /חלקית/);
});
test('state round-trips: a second identical scan reports nothing new', () => {
  const first = runScan(fixtureWithOneBlocked); const second = runScan(fixtureWithOneBlocked);
  assert.ok(first.notification); assert.equal(second.notification, null);
});
test('a missing state file starts empty instead of crashing', () => { /* no state.json → runs, treats all as new */ });
```

- [ ] **Step 2: Run test to verify it fails** — FAIL
- [ ] **Step 3: Implement `src/state.js` and `bin/cockpit.js`** — קובץ מצב JSON אחד: `{ version, codes, items, noise }`. כשהרשימה חלקית, ההתראה נושאת סימון מפורש ואף פעם אינה מסיקה "אין ממתינים".
- [ ] **Step 4: Run test to verify it passes** — `node --test` על כל הבדיקות → PASS
- [ ] **Step 5: Commit**

### Task 7: ספר ההפעלה של הסוכן המתוזמן

**Files:**
- Create: `RUNBOOK.md`

**Interfaces:**
- Consumes: ממשק שורת הפקודה מ‑Task 6.

- [ ] **Step 1: כתיבת `RUNBOOK.md`** — ההנחיות המדויקות להפעלה אחת: לשלוף את כל הסשנים עם דפדוף מלא ולשמור ל‑JSON, תוך דילוג על סשנים שלא עודכנו זה זמן רב ועל סשנים בארכיון, כדי שהסריקה לא תתנפח; היסטוריית הקומיטים של קובץ המצב היא היומן שבסעיף 7.6 במפרט; להריץ `cockpit scan`; אם יש התראה — לשלוח פוש; לשמור את המצב בקומיט; ואם אין התראה — לסיים בשקט בלי לכתוב דבר. כולל כלל מפורש: אל תשלח הודעה לשום סשן בהפעלת סריקה, רק בהפעלת מענה.
- [ ] **Step 2: בדיקה ידנית** — הרצת הצעדים על נתוני אמת **בקריאה בלבד**, בלי לשלוח הודעות ובלי להתריע, והשוואת התור שהתקבל לשלושת הסשנים החסומים הידועים.
- [ ] **Step 3: Commit**

### Task 8: הפעלה אמיתית ומדידה

- [ ] **Step 1: הרצה יבשה מלאה** — סריקה אחת מקצה לקצה כולל התראה אחת אמיתית לטלפון, ואישור מהמשתמש שהיא הגיעה וקריאה.
- [ ] **Step 2: יצירת המשימה המתוזמנת** — אחת לשעה, בדקה שאינה 0 או 30, עם סשן רענן בכל הפעלה והתראת פוש מופעלת.
- [ ] **Step 3: שבוע מדידה** — בסוף השבוע: כמה סוכנים המתינו מעל 24 שעות (היעד: אפס), וכמה התראות סומנו `רעש` (היעד: אפס). ללא עמידה בשני אלה — מתקנים את הסינון לפני שממשיכים למדיניות ולאוטונומיה.
- [ ] **Step 4: Commit**

---

## מה מחוץ לתוכנית הזו

מדיניות (סעיף 7.4) ולמידה מהחלטות (סעיף 7.5) אינן בגרסה הראשונה, ולכן אינן בתוכנית. הן ייכתבו כתוכנית נפרדת אחרי שבוע המדידה, ורק אם הוא עבר.
