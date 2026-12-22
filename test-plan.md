# Test Plan: SauceDemo Web Shop

**Application:** https://www.saucedemo.com
**Tester:** Samukelo Sofala
**Version:** 1.0 (draft)
**Dates:** 21 December 2026 to 27 January 2027

## 1. Objective
Check that a shopper can log in, choose products and complete a checkout correctly, and report any defects found.

## 2. Requirements
SauceDemo has no published specification, so these are assumed from how the app is expected to behave.

| ID | Requirement |
|----|-------------|
| REQ-01 | A valid user can log in; invalid or locked-out users see an error. |
| REQ-02 | The product list shows each item's correct name, image, description and price. |
| REQ-03 | Products can be sorted by name and by price. |
| REQ-04 | A product's details page matches the product list. |
| REQ-05 | Items can be added to and removed from the cart, and the cart count is correct. |
| REQ-06 | Checkout requires first name, last name and postal code. |
| REQ-07 | The order summary shows the correct items, tax and total, and the order can be completed. |
| REQ-08 | Menu options (All Items, About, Logout, Reset App State) work. |

## 3. Scope
**In scope:** REQ-01 to REQ-08, plus layout and UI consistency on desktop.

**Out of scope:** real payments, security testing, load testing, API testing, automation, mobile devices, Dynamic Catalog pages (Lazy Load, Spinner, Slider).

## 4. Approach
- **Test types:** functional, UI and regression.
- **Design techniques:** equivalence partitioning, boundary value analysis, decision tables (login) and error guessing.
- **Regression:** re-run the core flow (login, add to cart, checkout) with each test user.
- **Test users:** standard_user, locked_out_user, problem_user, performance_glitch_user, error_user, visual_user.
- **Environment:** Google Chrome on a desktop or laptop. Record the browser and operating system versions when testing starts.
- **Tools:** Jira (free plan), Excel or Google Sheets, screenshots, GitHub.

## 5. Risks
| Risk | Mitigation |
|------|------------|
| No official requirements | Record assumptions in section 2. |
| Public demo site may change or be unavailable | Date all results and take screenshots. |
| Only one tester and limited time | Test login and checkout first. |
| Some test users are intentionally faulty | Note the user in every bug report. |

## 6. Entry criteria
- The site is reachable and the test users can be used.
- The test plan and test cases are written.

## 7. Exit criteria
- All planned test cases have been run.
- Every failure has a bug report.
- The traceability matrix covers every requirement.
- The summary of findings is in the README.

## 8. Deliverables
test-plan.md, test-cases.xlsx, bug-reports/, traceability-matrix.xlsx, README with Jira screenshots.
