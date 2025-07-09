-----

## Incident Post-Mortem: Klamm Redis cache failure

* **Incident ID**: [Unique Incident ID, e.g., INC-YYYY-MM-DD-XXX]
* **Date of Incident**: [YYYY-MM-DD]
* **Time of Incident (Start - End)**: [HH:MM UTC/PDT] - [HH:MM UTC/PDT]
* **Affected Systems/Services**: Redis Cluster on OpenShift, Klamm application
* **Incident Lead/Responder(s)**: Klamm team
* **Severity Level**: Critical

-----

## Incident Summary

**Brief Description**: On 09 Jul 2025, the Klamm cache Redis cluster on OCP experienced an `# Fail to fsync the AOF file: No space left on device` in your Redis AOF on OpenShift means the append-only file, which Redis uses for persistence, became corrupted, likely due to an abrupt shutdown. When Redis tried to load this corrupted file, it failed to parse it, causing the container to crash. The solution typically involves using redis-check-aof --fix to repair the file, which comes with the trade-off of potential data loss. A secondary error was that the Redis cache AOF had an invalid byte sequence which caused the pod deployment to fail, which then caused the queue worker to time out. 

**Business/User Impact**: Klamm prod was completely unavailable for about 30 minutes during non-working hours. Data loss resulted from reinstallation of PVC.

-----

## Timeline of Events

Provide a chronological list of events with precise timestamps.

  * **[YYYY-MM-DD HH:MM UTC/PDT]** - [Event Description, e.g., Automated alert triggered, etc.]

-----

## Root Cause Analysis (RCA)

**What Happened?** 

The Append Only File (AOF) in Klamm application's Redis cache is a persistence mechanism that logs every write operation received by the server exhausted the available memory on the mounted volume. For a Redis AOF file to grow beyond 50MiB, it means a significant number of write operations have been recorded without sufficient compaction or "rewriting."

**Why Did it Happen?** 

  * **Why 1**: A spike of I/O operations from Klamm Lavarvel worker led to a spike in Redis cache requests.
  * **Why 2**: AOF attempted to append operations, but the underlying PVC was at capacity. Redis encounters errors when trying to write to the AOF. A full disk prevents Redis from properly executing BGREWRITEAOF (as it needs space for the temporary rewritten file).
  * **Why 3**: 
  * **Why 4**: 

**Contributing Factors**:

  * Under-resourcing of Klamm Redis cache volume storage (50Mi) in storage limit request.

-----

## Remediation Steps

**Actions Taken During Incident (for immediate resolution)**:

  * Backed off the stateful set and deployment.
  * Deleted the corrupted PVC and rebuilt it.
  * Restarted the stateful set and deployment.
 
**Future Actions / Preventative Measures**:

  * **Task**: Increase Klamm Redis cache volume to 100Mi
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: Open
  * **Task**: Integrate sysdig monitoring on namespace.
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: Open
  * **Task**: Enable replica pods on Redis cluster
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: Open

-----

## Lessons Learned

**What Could Be Improved?**

TBA

**Knowledge Gaps Identified**

TBA

-----

## Supporting Information / Links

**Relevant Logs**:

  * Kibana query `kubernetes.pod_name:"klamm-cache-redis-master-0" AND kubernetes.namespace_name:"ed84ea-prod" AND kubernetes.container_name.raw:"redis"`

**Monitoring Dashboards**:

  * See Kibana query.

**OpenShift Events**:

  * OCP events not retained.

**Configuration Files**:

  * Helm chart updates

**Related Tickets/Issues**:

  * N/A

**Communication**:

  * Teams
  * OCP Notifications

