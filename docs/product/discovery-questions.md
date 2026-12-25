# Product discovery questions

These questions identify evidence needed to validate IndoorLocateForge. They are intentionally open and do not prescribe architecture, implementation, positioning technology, or an operational model.

## Customer segment and facility context

1. Which facility type has the strongest unmet need: manufacturing, warehousing, logistics, processing, or another industrial environment?
2. Who is the primary buyer and daily user?
3. Which people, vehicles, and asset types are most important to the first workflow?
4. What facility size, layout, density, and operating conditions characterize the target customer?
5. Which location-related problems are frequent, costly, and difficult with current systems?

## Current infrastructure and workflows

6. Which indoor-positioning or RTLS systems are already deployed?
7. Who owns and maintains the existing positioning infrastructure?
8. Which facility, operations, asset, or safety systems need location context?
9. Where do current systems fail to provide the context or workflow operators need?
10. Is the highest-value need an application layer, integration layer, analytics workflow, or another capability?

## Location quality and evidence

11. What accuracy is required for each proposed workflow?
12. What coverage, update frequency, latency, and availability are expected in representative facility conditions?
13. How should confidence and uncertainty be communicated to users?
14. How should stale, missing, conflicting, or out-of-order observations be handled?
15. How should location estimates near zone boundaries be interpreted?
16. What evidence is needed before a location observation can be used in a specific workflow?

## Facility awareness and geofencing

17. Which facility concepts are required: sites, buildings, floors, areas, routes, or zones?
18. Which zone entry, exit, or dwell events have operational meaning?
19. What false-positive and false-negative rates are acceptable for each use case?
20. How should users investigate or correct a disputed geofence event?
21. Which workflows need historical location context, and for what time window?

## Privacy, employee monitoring, and data rights

22. What lawful purpose and notice apply to collecting location information?
23. Which workers, visitors, contractors, and other people may be included?
24. What restrictions should apply to continuous tracking and historical location review?
25. Who may view individual, group, vehicle, and asset location?
26. What access, retention, deletion, correction, and audit requirements apply?
27. How will secondary use for performance evaluation or employee discipline be prevented or governed?
28. What customer, site, tenant, and data-owner boundaries must be preserved?

## Safety and operational authority

29. Which workflows are safety-related, and what existing safety procedures or systems govern them?
30. What actions must remain under accountable human control?
31. How should the system behave when location information is unavailable, stale, or uncertain?
32. What fallback procedures are required when positioning infrastructure or connectivity is degraded?
33. How can the product avoid treating a location estimate as proof of presence, identity, intent, or compliance?
34. What evidence and approval are required before location information can influence access, emergency, or other consequential decisions?

## Validation and adoption

35. Which representative facilities and workflows can be observed and tested with appropriate authorization?
36. What baseline measures should be captured before evaluating value?
37. How should location quality and workflow usefulness be evaluated separately?
38. What measurable operational outcome would justify adoption?
39. What commercial model fits the validated customer segment?

## Evidence needed before stronger claims

Before documenting measured outcomes or product differentiation, obtain:
- Direct interviews and observed workflows from the chosen facility segment.
- Authorized representative facility data and documented measurement conditions.
- A repeatable evaluation method for accuracy, coverage, latency, and uncertainty.
- Evidence of privacy, employee-monitoring, and data-rights requirements.
- Explicit safety review and accountable human decision procedures.

Until then, customer fit, location performance, safety outcomes, and differentiation remain unvalidated.
