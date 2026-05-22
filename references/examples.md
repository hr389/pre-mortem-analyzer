# Pre-Mortem Examples — Annotated from Real Case Work

Source: AI Recruiter for Drivers/Couriers case (4 document iterations, Tier 1 market, subscription model).
These examples show what strong vs. weak looks like in practice.

---

## Example 1 — Failure Definition

### ✅ Strong version (from v1/v3 of the case)

> Уявімо, що минув 1 рік роботи над проєктом.
> Продукт технічно запущений. Є Telegram/WhatsApp-бот, AI-сценарії, базовий prescreening,
> кілька пілотів. Проте:
> - Проєкт не виходить на окупність навіть операційних витрат
> - Менше 5 активних платних клієнтів, які використовують продукт щомісяця
> - Середній churn після першого місяця перевищує 40%
> - % найму кандидатів до рішення той самий, що і з використанням
> - NPS серед рекрутерів нижче 6

**Why it works:**
- Time horizon explicit (1 year)
- Product existence trap named ("технічно запущений, але не критично потрібний")
- Every signal is a number or measurable comparison
- Covers revenue (окупність), retention (churn), outcome (% найму), satisfaction (NPS)

### ❌ Weak version (paraphrase of common failure)

> Проєкт провалився, бо не мав достатнього росту і не став прибутковим за рік.

**Why it fails:** no numbers, no measurable signal, "не став прибутковим" tells you nothing about when to stop.

---

## Example 2 — Failure Cause with Mechanism

### ✅ Strong version (Risk 1 from the case)

**Title:** Продукт залишився chatbot'ом, а не став hiring workflow

**Core risk:** побудувати продукт, який добре спілкується в Telegram/WhatsApp, але не вирішує
головну задачу клієнта: швидко знайти придатного кандидата і довести його до найму.

**Failure chain:**
- Клієнт сприймає продукт як "бот для збору анкет"
- Рекрутери все одно вручну перевіряють кандидатів
- AI не дає надійного scoring
- Кандидати проходять діалог, але не доходять до найму
- Конкуренти з ATS/CRM-стеком легко повторюють базову функціональність

**Evidence:** Workday Paradox показує 72% application completion і 3.5 days average time-to-hire,
Fountain — до 50% faster time-to-hire. Планка результативності вже висока — просто "бот" не зайде.

**Early signal:** рекрутер все ще вручну обробляє > 50% кандидатів після впровадження.

**Why it works:** has specific mechanism (chain of events), uses real competitor benchmarks as
evidence, early signal is observable before the product fully fails.

### ❌ Weak version

> Продукт може провалитись через технічні проблеми або недостатню якість AI.

**Why it fails:** vague, no mechanism, no evidence, no early signal, and it's fixable by iteration
— not a structural risk.

---

## Example 3 — Field Test

### ✅ Strong version (from mitigation work)

**Hypothesis:** водій, якому написали персонально у WhatsApp з конкретним офером,
відповідає частіше, ніж на звичайну вакансію на job board.

**Method (Ручний WA-аутбаунд):**
1. Знаходимо 200–300 активних профілів водіїв через Indeed, OLX, локальні job boards
2. Пишемо у WhatsApp Business — 3 варіанти тексту (A/B/C)
3. Тих, хто відповів — ведемо через 5 скринінгових питань вручну, імітуючи бота
4. Фіксуємо: скільки відповіли, пройшли скринінг, погодились на інтерв'ю

**Budget:**
- WhatsApp Business API або SIM-карта: $200
- Підписка на базу кандидатів (якщо потрібна): $300
- Час команди (40 год × $12): $480
- **Разом: ~$980**

**Timeline:**
- Тиждень 1: зібрати 300 профілів, налаштувати WA Business, написати тексти
- Тиждень 2: відправити outreach, вести скринінг вручну, фіксувати в таблиці

**Metrics table:**

| Метрика | Провал | Успіх |
|---|---|---|
| Response rate | < 10% | > 20% |
| Screening completion | < 25% | > 40% |
| Час до кваліфікованого кандидата | > 5 днів | < 2 днів |
| Готовність роботодавця платити | 0 з 5 | 2+ з 5 |

**Why it works:** has hypothesis, specific steps, budget with line items, weekly plan, binary
metrics with explicit thresholds.

### ❌ Weak version (from v1 of the case — 3 lines total)

> Публікуємо вакансії в соцмережах і дивимось чи відгукуються. Якщо не відгукуються —
> значить проблема є.

**Why it fails:** no budget, no timeline, no target audience, no measurement, no pass/fail
threshold. "Дивимось" is not a test.

---

## Example 4 — Risk Selection Justification

### ✅ Strong version

**Selected:** Немає власного пулу кандидатів = немає цінності з першого дня

**Why this over the others:**
- Ризик 1 (chatbot vs workflow): can be fixed by product iterations — technical problem
- Ризик 2 (compliance): solvable via Checkr partnership in 30–60 days — workable path exists
- **Ризик 3 (no pool): structural.** Fountain накопичував 30M заявок роками. Tenstreet має
  Driver Pulse з мільйонами водіїв. Новий продукт стартує з нулем. Клієнт платить за
  інструмент, але кандидатів мусить залучати сам — ця проблема не закривається кодом.

**Early signal:** якщо за перші 3 тижні пілоту response rate на outreach нижче 15% — ризик підтверджено.

**Why it works:** explicitly compares all three risks and explains the decision logic.
The early signal is a specific, time-bound threshold.

### ❌ Weak version

> Найбільший ризик — відсутність кандидатів, бо без них продукт не працює.

**Why it fails:** circular reasoning ("бо без них не працює"), no comparison with other risks,
no early signal.

---

## Example 5 — Mitigation Stop Criterion

### ✅ Strong version

> Стоп-критерій: якщо після обох методів польового тесту (4 тижні) жоден із 5 роботодавців
> не готовий платити за кваліфікованого кандидата — закриваємо або переходимо до Pivot B.
> Ресурси не розпорошуємо.

**Why it works:** specific (5 employers), time-bound (4 weeks), binary (pay or not pay),
names the next action (close or pivot).

### ❌ Weak version

> Якщо результати незадовільні — переглянемо стратегію і скоригуємо підхід.

**Why it fails:** "незадовільні" has no definition, "переглянемо" has no action, no threshold,
no timeline, no commitment.

---

## Pattern Summary — What Made v3 Score 8.4 vs v1 Score 6.8

| What changed | v1 | v3 |
|---|---|---|
| Failure metrics | 5 specific numbers | 5 specific numbers (same — already strong) |
| Competitor table | Present with data | Present with data + fit rationale |
| Field test | 3 lines, no plan | Two methods, budget, timeline, metrics table |
| Risk selection | Not justified | Explicitly compared all 3, structural logic |
| Mitigation | Scattered | Two horizons + stop criterion in one block |
| Killer Feature | Hidden in LTV section | Still needs explicit label (gap in v3 too) |
| General conclusion | Missing | Present — product strategy + investor angle |
