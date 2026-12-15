# TMG Portfolio Intelligence Dashboard

### EGP 760bn contracted, 46.9% collected, and only 47.1% of planned units handed over.

**A seven-page Power BI-style dashboard for Talaat Moustafa Group's twelve communities: portfolio overview, projects, performance, cash and collections, sales and demand, delivery and operations, 2022 to 2026.**

<table>
<tr><td>

**▶ [Open the live dashboard](https://momahmoud02.github.io/TMG/)**

Runs in the browser, no install. Built on a sample dataset, as noted below.

</td></tr>
</table>

---

## About the project

I built this as a portfolio case study. A developer sells, collects and hands over at the same time, and in most companies those three stories live in three separate reports. I wanted one model where the sales figure, the cash position and the handover plan all come from the same numbers, so a question like "which project needs attention" has one answer instead of three.

The headline: EGP 759.6bn contracted across twelve communities and 50,000 contracts, EGP 356.4bn of it collected. The interesting part is that collection is almost identical on every project while delivery is not, which moves the attention from sales to handovers.

> **Data note:** the figures come from a **sample dataset** I prepared for this case study. Project facts are taken from TMG public pages; contract, expense and delivery records are simulated. They are not reported results of the company.

## The problem

A developer's dashboard usually stops at sales. But contracted value is not cash, and cash is not a finished unit. I wanted a model that keeps the three apart and still lets you move between them: value sold, value collected, and units actually delivered against plan.

## How I solved it

1. **Excel.** I started from the source workbook (contracts, projects, customers, unit types, channels, expenses and delivery plans) and checked row counts, keys and totals before building anything.
2. **Star Schema.** One fact table for contracts with dimension tables for date, project, unit type, sales channel, customer segment, buyer region and status, so every page filters and totals the same way.
3. **DAX-style measures.** Net contracted value, collection rate, outstanding balance, delivery versus plan, cancellation rate, average ticket, value per square metre and cost per handover, each defined once and reused across pages.
4. **Dashboard.** Seven pages in the Power BI look: five cross-filters on every page, hover details on every chart, and a 3D portfolio city where each community is a block you can rotate, filter and click through to its own page.

## What the dashboard shows

| Page | Question it answers |
| :--- | :--- |
| **Home** | What does the portfolio look like at a glance, and where do I start? |
| **Portfolio Overview** | How much is contracted, collected and still outstanding, and where does the value sit? |
| **Projects** | Twelve communities side by side: value, collection, units, status and location. |
| **Performance** | Which projects are ahead, which are at risk, and what separates them? |
| **Cash & Collections** | Contracted value versus cash actually collected, month by month. |
| **Sales & Demand** | What sells, to whom, at what ticket size and through which channel? |
| **Delivery & Operations** | Handovers against plan, and where the spend goes. |

## Key numbers (sample data)

| Metric | Value |
| :--- | :--- |
| Net contracted value | EGP 759.6bn, 50,000 contracts |
| Cash collected | EGP 356.4bn, 46.9% of contracted value |
| Outstanding balance | EGP 403.1bn |
| Delivery versus plan | 47.1%, 56,640 of 120,325 planned units |
| Largest projects | Madinaty EGP 128.4bn, SouthMED 125.8bn, Noor Smart 104.3bn (47.2% of value) |
| Collection rate spread | 45.9% to 47.5% across all twelve projects |
| Delivery rate spread | Al Rabwa 60.1% of plan, Celia 33.6% |
| Cancellation | 6.1% of contracts |
| Average ticket | EGP 15.2m, average discount 4.0% |
| Delivery spend | EGP 5.2bn, construction 52%, cost per handover EGP 92K |

## What I learned

In this sample dataset, collection is flat across every project (45.9% to 47.5%), so the EGP 403.1bn outstanding is a payment-plan and timing story rather than a project-level risk. Delivery is the opposite: it runs from 33.6% to 60.1% of plan, which is where the projects actually separate. The figures describe what changed. They do not show what caused it, so I kept causes out of the conclusions.

## Pages

| Home | Portfolio Overview |
| :---: | :---: |
| ![Home](assets/01-home.png) | ![Portfolio Overview](assets/02-overview.png) |

| Projects | Performance |
| :---: | :---: |
| ![Projects](assets/03-projects.png) | ![Performance](assets/04-performance.png) |

| Cash & Collections | Sales & Demand |
| :---: | :---: |
| ![Cash and Collections](assets/05-cash.png) | ![Sales and Demand](assets/06-demand.png) |

| Delivery & Operations |
| :---: |
| ![Delivery and Operations](assets/07-delivery.png) |

## Repository contents

| File / folder | Purpose |
| :--- | :--- |
| [`index.html`](index.html) | The interactive dashboard, a single self-contained page. |
| [`assets/`](assets/) | Screenshots of the seven pages at 1920 x 1080. |
| `README.md` | This file. |

---

## الملخص بالعربي

مشروع داشبورد بشكل Power BI لمجموعة طلعت مصطفى، على داتا **تجريبية** (مش نتايج منشورة للشركة؛ حقائق المشاريع من صفحات الشركة العامة، وعقود ومصروفات وتسليمات محاكاة)، من 2022 لـ2026، على ١٢ كوميونيتي و50 ألف عقد.

- **٧ صفحات:** الرئيسية، نظرة عامة على البورتفوليو، المشاريع، الأداء، الكاش والتحصيل، المبيعات والطلب، التسليم والتشغيل.
- **أهم الأرقام:** قيمة التعاقدات 759.6 مليار جنيه، المتحصل 356.4 مليار (46.9%)، المتبقي 403.1 مليار، والتسليم 47.1% من الخطة (56,640 وحدة من 120,325).
- **الملاحظة الأهم:** نسبة التحصيل شبه ثابتة في كل المشاريع (45.9% لـ47.5%)، يعني المتبقي حكاية جدولة وتوقيت مش مشكلة مشروع. التسليم هو اللي بيفرق فعلاً: من 33.6% في سيليا لـ60.1% في الربوة.
- **اللي اتعلمته:** الأرقام بتوصف اللي حصل في الداتا التجريبية، مش بتثبت سببه، فمحطتش استنتاجات عن الأسباب.
