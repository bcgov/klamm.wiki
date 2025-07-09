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

**Brief Description**: The incident began when the Redis master pod failed to write to its Append-Only File (AOF) due to insufficient disk space on its assigned persistent volume. The `# Fail to fsync the AOF file: No space left on device` error in the Redis logs indicates that the underlying storage was full, preventing Redis from flushing buffered write operations to disk. Redis relies on `fsync` to persist data. When this operation failed, Redis entered an unrecoverable state, leading to its process termination. In OpenShift, this caused the Redis container to crash. Upon restart attempts, the Redis instance tried to load the existing AOF file to recover its dataset, but because the AOF was not cleanly written due to the disk space issue, it became corrupted, which resulted in an "invalid byte sequence" error. Redis could not parse this corrupted file, leading to repeated container crashes and preventing the pod from becoming ready. This continuous failure of the Redis pod disrupted the cache functionality, causing our queue workers to time out as they could not access the required Redis services.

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

