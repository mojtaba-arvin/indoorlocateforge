# Product overview

## Summary

IndoorLocateForge is an exploratory industrial indoor-positioning product concept for locating people, vehicles, and assets where GNSS is unavailable or unreliable, supporting facility awareness, operational coordination, and safety-related workflows.

The concept focuses on making indoor-location context useful to authorized facility users while preserving uncertainty, source context, privacy, and human accountability.

## Problem context

Industrial environments can include buildings, enclosed areas, dense structures, and other locations where satellite positioning is unavailable or unreliable. Operators may need to coordinate people, vehicles, and assets across these environments.

Potential workflows include:
- Understanding the approximate location of people, vehicles, or movable assets.
- Relating location observations to facility areas and operational zones.
- Coordinating work where resource location matters.
- Reviewing zone-related events and location history for authorized purposes.
- Providing supporting context to safety teams without replacing established procedures.

The usefulness of these workflows depends on facility conditions, positioning coverage, accuracy, latency, data freshness, and the consequences of an incorrect or missing location observation.

## Product concept

The product concept is an application, analytics, and workflow layer around indoor-location information. It may organize location observations, facility context, zones, and relevant events for authorized users.

The relationship to existing RTLS and positioning infrastructure is not decided. IndoorLocateForge is not currently described as a hardware supplier or owner of positioning infrastructure. It may consume existing location information, but the exact integration boundary must be validated with customers.

## Potential users

The following are hypotheses, not validated buyer or user commitments:

- Industrial facility operators.
- Operations and plant managers.
- Asset and fleet managers.
- Safety and site-coordination teams.
- Facility and security operations personnel.
- System integrators supporting industrial environments.

Potential environments include manufacturing, warehousing, logistics, and other industrial facilities. The first customer segment, facility type, buyer, daily user, and first use case remain open questions.

## Capability areas to explore

- **People, vehicle, and asset context:** organize relevant indoor-location observations for authorized workflows.
- **Facility context:** relate observations to facilities, floors, areas, and operational zones where appropriate.
- **Location history:** help authorized users understand time-bounded movement context without implying continuous or exact tracking.
- **Geofencing concepts:** explore zone entry, exit, and dwell-related events where performance and operational meaning are validated.
- **Operational coordination:** support workflows that need to understand the approximate location of resources.
- **Safety support:** provide additional context to established safety processes while retaining human authority and fallback procedures.
- **Evidence and uncertainty:** expose source, timestamp, freshness, confidence, missing observations, and known coverage limitations.

These are conceptual capability areas. They do not select a positioning technology, hardware vendor, model, protocol, data model, provider, or implementation.

## Expected value hypotheses

Potential value to validate includes better facility awareness, less manual effort locating assets, and more informed operational coordination. No location-performance improvement, reduced incident rate, safety outcome, productivity gain, or return on investment has been measured or established.

## Human and safety boundary

A location estimate is not proof of a person's presence, identity, intent, or compliance. Location information may be stale, unavailable, inaccurate, or ambiguous. It must not be the sole basis for emergency response, access denial, disciplinary action, or other consequential decisions.

Any future safety-related workflow requires validated performance for the actual environment, explicit procedures, accountable human oversight, and a safe response when location information is missing or uncertain.

See [Capability scope and boundaries](scope.md).
