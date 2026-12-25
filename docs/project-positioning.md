# IndoorLocateForge project positioning

## One-sentence description

IndoorLocateForge is an exploratory industrial indoor-positioning product concept for locating people, vehicles, and assets where GNSS is unavailable or unreliable, supporting facility awareness, operational coordination, and safety-related workflows.

## Problem context

Industrial facilities may need to understand the approximate location of people, vehicles, and assets inside buildings or other environments where satellite positioning cannot be relied upon. Relevant location observations may need to be interpreted in the context of facility areas, operational zones, and time-sensitive workflows.

The value of a location observation depends on its accuracy, coverage, freshness, uncertainty, source, and the purpose for which it is used. A location estimate must not be confused with proof of presence, intent, or safety.

## Product concept

The concept is an application, analytics, and workflow layer that organizes indoor-location context for authorized facility users. It may help operators interpret location observations, facility zones, and operational events. The relationship to existing positioning infrastructure and facility systems remains open for discovery.

See the [product overview](product/overview.md), [scope and boundaries](product/scope.md), and [discovery questions](product/discovery-questions.md).

## Potential audience hypotheses

Potential users may include industrial facility operators, operations managers, asset managers, safety teams, and personnel responsible for coordinating people and vehicles across facilities. Potential environments include manufacturing, warehousing, logistics, and other industrial sites.

These are hypotheses rather than validated customer segments. The primary buyer, daily user, initial facility type, deployment scale, and first operational workflow remain unresolved.

## Positioning boundaries

- The concept is not described as an RTLS hardware or positioning-infrastructure provider.
- The relationship to existing indoor-positioning systems and facility platforms remains unresolved.
- No positioning technology or hardware vendor is selected.
- Location estimates are not proof of presence, intent, or compliance.
- Location data must not be the sole basis for emergency or other safety-critical decisions.
- Privacy, employee monitoring, purpose limitation, access, and retention require validation.
- No architecture, implementation, provider, data model, deployment, or release decision is implied.

## Adjacent market

The initial competitive landscape includes Sewio, Quuppa, and Zebra MotionWorks. These offerings have overlapping real-time location and industrial tracking capabilities, but their infrastructure, platform, and application boundaries differ. The comparison is directional and should be validated against current first-party documentation and customer workflows.

## GitHub repository metadata

The repository description currently identifies an industrial indoor-positioning product for locating people, vehicles, and assets where GNSS is unavailable or unreliable, supporting facility awareness, operational coordination, and safety workflows.

Suggested topics:
- `indoor-positioning`
- `industrial-iot`
- `asset-tracking`
- `personnel-safety`
- `location-intelligence`
- `rtls`
- `geofencing`

The name remains provisional and has not been legally cleared. Public metadata should not imply validated accuracy, coverage, safety outcomes, customer adoption, or a settled technical approach.
