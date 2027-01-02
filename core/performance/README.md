# Web Performance Foundations

- Status: Proposed
- Maturity: `in-progress` (measurement and optimization baseline documented; workload-specific guidance pending)
- Scope: User-centric performance evaluation and improvement for web experiences
- Last reviewed: 2027-01-02

## 1. Purpose

Performance is part of user experience and system quality. It includes loading, responsiveness, visual stability, resource use, and behavior under real network and device constraints. Do not reduce performance to a single synthetic score.

## 2. Measurement principles

- Define the user journeys and performance objectives that matter.
- Distinguish field data from lab measurements. Field data describes real users and conditions; lab tests provide controlled diagnosis and repeatability.
- Segment results by relevant dimensions such as device class, connection, geography, route, and user journey.
- Record build, environment, test conditions, tool versions, sample size, and limitations.
- Establish a baseline before optimization and compare like-for-like after changes.
- Investigate the bottleneck before applying a technique; optimizations can trade off against maintainability, reliability, or user experience.

## 3. Core Web Vitals

Google's current Core Web Vitals set includes:

| Metric | Measures | Good threshold |
|---|---|---:|
| Largest Contentful Paint (LCP) | Loading performance | ≤ 2.5 s |
| Interaction to Next Paint (INP) | Responsiveness | ≤ 200 ms |
| Cumulative Layout Shift (CLS) | Visual stability | ≤ 0.1 |

The recommended "good" assessment is based on the 75th percentile of page loads, evaluated separately for mobile and desktop. Passing Google's Core Web Vitals assessment requires **all three metrics** (LCP, INP, and CLS) to meet the "good" threshold at the 75th percentile; an aggregate score or partial pass does not satisfy the assessment. Note also that **INP** requires real user interactions and cannot be measured directly in non-interactive lab runs (lab tools typically use proxies such as Total Blocking Time, which do not guarantee field INP), and lab **CLS** captures only load-time shifts rather than full-page-lifespan shifts seen in the field. Thresholds are not universal service-level objectives; choose project-specific targets where business, accessibility, or operational needs differ. Recheck the official metric definitions and thresholds before making current claims because Web Vitals can evolve.

## 4. Optimization sequence

1. Measure real and representative user experience.
2. Identify the largest user-visible bottleneck.
3. Prioritize changes with measurable impact and acceptable risk.
4. Optimize critical resources, images, fonts, scripts, rendering paths, and server responses as relevant.
5. Avoid unnecessary JavaScript and third-party dependencies.
6. Prevent layout shifts by reserving space and stabilizing content dimensions.
7. Keep interactions responsive by controlling long main-thread tasks and unnecessary work.
8. Re-measure field and lab behavior after deployment.

Do not blindly add caching, preloading, code splitting, or image formats without checking the actual bottleneck and compatibility constraints.

## 5. Verification and limitations

Use lab tooling to diagnose and field monitoring to understand actual users. A Lighthouse score or one local run is not proof that all users experience acceptable performance. Report percentile, population, route, device split, date range, and known data gaps for field claims.

## 6. References

- [SRC-WEBDEV-CORE-WEB-VITALS](../../sources/registry.md#src-webdev-core-web-vitals)
- [QA verification evidence policy](../../quality-assurance/verification-evidence-policy.md)
- [ISO/IEC 25010 quality model](../../quality-assurance/quality-model-and-standard-selection.md)
