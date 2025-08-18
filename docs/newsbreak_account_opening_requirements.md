# Newsbreak Media Account Opening – Requirements Document

## 1. Document Control
| Item | Detail |
|------|--------|
| Version | 1.0 |
| Status  | Draft |
| Author  | Product Team |
| Created | YYYY-MM-DD |
| Reviewed |  |
| Approved |  |

---

## 2. Purpose
This document specifies the functional and non-functional requirements for the **Newsbreak Media Account Opening Card & Submission Form**. The goal is to collect all information required by Newsbreak’s advertising team to review and create a new advertiser account for either **E-commerce** or **App** clients.

## 3. Scope
1. **Frontend** web page (internal admin portal) that presents:
   * An information “card” summarising an advertiser’s key info.
   * An editable form for entering / updating the full set of onboarding data.
2. **Backend** API contract for submitting the form payload to the account-creation service.
3. Validation rules, field behaviour, and UI/UX interactions.

Out-of-scope: actual account creation logic on Newsbreak’s side.

---

## 4. User Roles & Flows
| Role | Goal | Flow |
|------|------|------|
| Sales / AM | Create a new advertiser account request | ➊ Select "Create Advertiser" → ➋ Choose **E-commerce** or **App** template → ➌ Fill the form → ➍ Preview card → ➎ Submit → ➏ Success toast & redirect to list |
| Ops Reviewer | Check submitted info | ➊ Open request details (card view) → ➋ Approve / Reject |

---

## 5. Field Definitions
Two templates share some **common** fields and some **type-specific** fields. All labels appear in **Chinese** (backend stores English keys). Validation fires on blur and on submit.

### 5.1 Common Fields (Both Templates)
| # | Field Key | Label (ZH) | Type | Required | Validation & Notes |
|---|-----------|------------|------|----------|--------------------|
| C1 | advertiserName | 账户名称 | text | ✓ | 2-50 chars, unique among pending requests |
| C2 | companyName | 公司名称 | text | ✓ | 2-100 chars |
| C3 | productIndustry | 产品行业 | select | ✓ | Option list maintained in `/industries` endpoint |
| C4 | accountWebsite | 开户链接 | url | ✓ | Must start with http/https |
| C5 | adminEmail | 管理邮箱 | email | ✓ | RFC-5322 compliant |
| C6 | performanceGoal | 考核目标 | textarea | ✓ | ≤ 500 chars |

### 5.2 E-commerce-Only Fields
| # | Field Key | Label | Type | Required | Validation |
|---|-----------|-------|------|----------|-----------|
| E1 | audienceProfile | Audience（人群画像） | textarea | ✓ | Provide age + gender at minimum |
| E2 | kpi | 考核 KPI | text | ✓ | e.g. ROAS ≥ 2 |
| E3 | otherChannels | 其它已建或投放情况 | textarea | ✕ | ≤ 500 chars |
| E4 | pixelIntegration | Pixel / Postback 对接方式 | radio | ✓ | Values: `pixel`, `postback`, `both`, `none` |
| E5 | productUrl | 产品链接 | url | ✓ | Landing page |
| E6 | trustPackage | 开户所需的信任包信息 | textarea | ✓ | Attachment upload supported |

### 5.3 App-Only Fields
| # | Field Key | Label | Type | Required | Validation |
|---|-----------|-------|------|----------|-----------|
| A1 | audienceProfile | 同上 | textarea | ✓ | Provide age + gender |
| A2 | kpi | 考核 KPI：D0 ROI指标 | text | ✓ | Numeric or formula |
| A3 | appRealisation | App 实现方式 | textarea | ✓ | Include expected ratio |
| A4 | otherChannels | 其它渠道投放情况 | textarea | ✕ | ≤ 500 chars |
| A5 | integration | MMP or Pixel 对接方式 | radio | ✓ | Values: `mmp`, `pixel`, `both`, `none` |
| A6 | productUrl | 产品链接 | url | ✓ | App Store / Google Play URL |
| A7 | purchaseStar | 下载后24h内 purchase 的星级占比情况 | textarea | ✕ | ≤ 300 chars |

---

## 6. UI & Interaction Design
1. **Template Switcher** – First step shows two large buttons "E-commerce" and "App". Choosing one loads its respective form schema.
2. **Sectioning** – Form split into **Basic Info** (common) and **Advanced Info** (template specific). Collapsible accordions.
3. **Real-time Validation** – Inline error messages beneath each field; disabled *Submit* button until all required fields are valid.
4. **Dynamic Visibility** – Radio selection for integration type surfaces an optional "Integration Docs Upload" field when value ≠ `none`.
5. **Card Preview** – Right-side panel renders a live preview card mirroring current inputs using Newsbreak card style (brand colors #E90000, #FFFFFF).
6. **Autosave Draft** – Every 30 s or navigation away saves a draft in localStorage and warns on unsaved changes.
7. **Attachments** – Drag-and-drop zone accepts PDF/PNG/JPG ≤ 10 MB.
8. **Responsive** – 2-column grid ≥ 1280 px; stacked layout on mobile.

---

## 7. API Contract
`POST /api/v1/advertisers`
```json
{
  "type": "ecommerce" | "app",
  "data": {
    "advertiserName": "string",
    "companyName": "string",
    ... // keys as per sections 5.1 + 5.2/5.3
  }
}
```
*Returns* `201 Created` with `{ "id": "uuid", "status": "pending" }`.

---

## 8. Success & Error States
| State | UI Behaviour |
|-------|--------------|
| Submitting | *Submit* button shows spinner, disabled |
| Success | Toast "Submitted!" → Redirect to advertiser list |
| 4xx Error | Inline banner with message, keep data intact |
| 5xx Error | Retry overlay + log to Sentry |

---

## 9. Accessibility
* WCAG 2.1 AA compliant color contrast.
* All interactive controls reachable via keyboard and labelled via `aria-*`.
* Error messages connected with `aria-describedby`.

---

## 10. Internationalisation
All labels fetched from `i18n` dictionary; ZH and EN locales supported.

---

## 11. Analytics & Tracking
* Event `nb_open_form_submit` fired on successful submit.
* Field-level blur logs for completion funnel.

---

## 12. Security & Privacy
* HTTPS only.
* Server-side validation replicates frontend rules.
* Uploaded files scanned by antivirus service.
* PII stored encrypted at rest.

---

## 13. Non-Functional Requirements
| Metric | Target |
|--------|--------|
| First Contentful Paint | ≤ 2 s on 4G |
| Time to Interactive | ≤ 4 s |
| Uptime | 99.9 % per month |

---

## 14. Open Questions
1. SLA for account approval response?
2. Do we need multi-account bulk upload?

---

## 15. Appendix
* Mock-ups link: Figma *NB-Onboarding-v1*
* Industry taxonomy JSON example