# Capability scope and boundaries

## Scope statement

IndoorLocateForge explores industrial indoor-positioning application and workflow capabilities for locating people, vehicles, and assets where GNSS is unavailable or unreliable.

This document defines capability areas and boundaries to validate. It is not a technical architecture or implementation specification.

## Included capability themes to validate

### People, vehicle, and asset context

- Organize indoor-location observations for people, vehicles, and movable assets where collection is authorized.
- Preserve the distinction between people, vehicles, and assets and the different purposes for which their location may be used.
- Make the time and source of each observation visible.
- Avoid implying that an observation is exact, continuous, current, or independently verified unless that has been established.

### Facility awareness

- Relate location observations to facility context such as sites, buildings, floors, areas, and operational zones where supported by customer needs.
- Help authorized users interpret location context within a facility.
- Make unknown, unmapped, or ambiguous facility context visible.
- Validate how facility changes affect the interpretation of historical location information.

### Operational coordination

- Explore workflows where the approximate location of a person, vehicle, or asset helps an authorized operator coordinate work.
- Preserve the distinction between a location observation and a business event or instruction.
- Identify which roles may view or act on location information.
- Validate the operational cost of stale, missing, or incorrect observations.

### Geofencing and event context

- Explore zone entry, exit, and dwell-related concepts only where location performance and operational semantics support them.
- Make boundary uncertainty and event confidence explicit.
- Avoid treating a geofence event as proof of presence, intent, authorization, or policy compliance.
- Validate alert thresholds, false-positive handling, and human review requirements.

### Safety-related workflows

- Provide supporting context to established safety processes.
- Preserve existing emergency procedures and accountable human decision-making.
- Make missing coverage, stale data, degraded service, and uncertain location visible.
- Never treat the product as a replacement for certified safety systems, emergency communications, or on-site procedures.

## Infrastructure and system boundary

The current concept is an application, analytics, and workflow layer around indoor-location information. It is not described as an RTLS hardware supplier or as the owner of positioning infrastructure.

The relationship to existing positioning systems, facility platforms, and other sources of location observations remains open. No positioning technology, hardware vendor, integration protocol, or technical architecture is selected.

## Explicit exclusions and unresolved boundaries

- **Positioning infrastructure:** no hardware, anchor, tag, beacon, or other positioning infrastructure product is committed by this concept.
- **Guaranteed precision:** no accuracy, coverage, update rate, latency, or availability guarantee is claimed.
- **Proof of presence:** a location estimate is not proof that a person or asset is physically present at a specific point.
- **Identity verification:** location information does not by itself establish identity or authorization.
- **Employee surveillance:** no unrestricted or covert employee-monitoring capability is implied.
- **Safety authority:** the product does not replace emergency response, safety systems, or accountable human decisions.
- **Autonomous enforcement:** geofence observations do not automatically justify access denial, discipline, or other consequential action.
- **Technology selection:** no UWB, BLE, Wi-Fi, GNSS hybrid, sensor, vendor, or other positioning approach is selected.

## Privacy, employee monitoring, and data governance requirements to validate

- Clear purpose and lawful basis for collecting and using location information.
- Notice and transparency for affected workers and other individuals.
- Data minimization and limits on continuous or historical tracking.
- Role-based access and customer/site/tenant separation where relevant.
- Retention, deletion, correction, and access expectations.
- Auditability for access to sensitive location history and consequential actions.
- Appropriate restrictions on secondary use, performance evaluation, and employee monitoring.
- Handling of location data for visitors, contractors, and other non-employees.

These are requirements to investigate, not claims that a particular compliance posture or control has been implemented.

## Location quality and safety requirements to validate

- Accuracy and coverage in representative facility conditions.
- Update frequency, latency, and data freshness for each intended workflow.
- Confidence, uncertainty, and behavior near zone boundaries.
- Missing, stale, conflicting, or out-of-order observations.
- Fail-safe behavior when infrastructure or connectivity is degraded.
- False-positive and false-negative consequences for geofence and safety workflows.
- Human review and escalation paths for safety-relevant decisions.

## Open product boundary questions

The first facility segment, primary buyer, daily user, initial workflow, positioning-infrastructure relationship, location quality requirements, and permitted operational authority remain unresolved. Validate these with actual facility operators and affected users before recording product decisions.
