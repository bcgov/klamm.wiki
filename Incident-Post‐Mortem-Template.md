-----

## Incident Post-Mortem: [Incident Title]

**Incident ID**: [Unique Incident ID, e.g., INC-YYYY-MM-DD-XXX]
**Date of Incident**: [YYYY-MM-DD]
**Time of Incident (Start - End)**: [HH:MM UTC/PDT] - [HH:MM UTC/PDT]
**Affected Systems/Services**: [e.g., Redis Cluster on OpenShift, Application X, Database Y]
**Incident Lead/Responder(s)**: [Name(s) / Team]
**Severity Level**: [e.g., Sev1 - Critical, Sev2 - Major, Sev3 - Minor]

-----

## Incident Summary

**Brief Description**: A concise overview of what happened, its immediate impact, and how it was resolved.

**Example**: On [Date], the Redis cluster on OpenShift experienced an Out-of-Memory (OOM) crash due to an aggressive `maxmemory-policy` in a recent ConfigMap update. This led to application downtime for [X] minutes. The issue was resolved by rolling back the ConfigMap.

**Business/User Impact**: Quantify the impact if possible.

**Example**: Application X was completely unavailable for 30 minutes, affecting approximately 50% of active users. No data loss was observed.

-----

## Timeline of Events

Provide a chronological list of events with precise timestamps.

Include detection, investigation, mitigation, resolution, and communication points.

Mention who performed which actions where relevant.

  * **[YYYY-MM-DD HH:MM UTC/PDT]** - [Event Description, e.g., Automated alert triggered: OpenShift Pod CPU usage \> 90% in Redis namespace]
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - [Engineer Name] acknowledged alert, started investigating Redis cluster pods.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Observed multiple Redis pods in CrashLoopBackOff state.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Ran 'oc describe pod \<redis-pod-name\>' and saw OOMKilled events.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Identified recent configuration change to 'maxmemory-policy' on Redis ConfigMap.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Rolled back Redis ConfigMap to previous working version.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Redis pods recovered, cluster re-synced. Application traffic restored.
  * **[YYYY-MM-DD HH:MM UTC/PDT]** - Incident declared resolved.

-----

## 3\. Root Cause Analysis (RCA)

**What Happened?** Describe the sequence of events that directly led to the failure.

**Example**: A new Redis ConfigMap with an overly aggressive `maxmemory-policy` was deployed. This policy caused Redis to evict keys too slowly or not at all when memory limits were approached, leading to the pods hitting their OpenShift memory limits and being OOMKilled.

**Why Did it Happen?** Dig deeper into the underlying causes. Use the "5 Whys" technique if helpful.

  * **Why 1**: The `maxmemory-policy` was set to 'noeviction' which prevents Redis from evicting keys, even when memory is full.
  * **Why 2**: The change was intended to prevent data loss but was applied without understanding its interaction with OpenShift's memory limits.
  * **Why 3**: The deployment process for ConfigMaps did not include a robust pre-deployment validation step to test memory implications of Redis configuration changes.
  * **Why 4**: Lack of comprehensive testing environment that accurately simulates production memory constraints for Redis.

**Contributing Factors**:

  * [e.g., Insufficient monitoring for Redis memory usage at the pod level.]
  * [e.g., Lack of a clear rollback procedure for Redis ConfigMap changes.]
  * [e.g., Knowledge gap within the team regarding Redis memory management best practices on OpenShift.]

-----

## 4\. Remediation Steps

**Actions Taken During Incident (for immediate resolution)**:

  * [e.g., Rolled back Redis ConfigMap to version X.Y.Z]
  * [e.g., Manually scaled down and up Redis StatefulSet to force new pods]

**Future Actions / Preventative Measures**:

  * **Task**: [Description of action, e.g., Implement a CI/CD pipeline step to validate Redis ConfigMap changes against a memory simulation or test cluster.]
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: [Open/In Progress/Done/Deferred]
  * **Task**: [Description of action, e.g., Increase Redis pod memory limits and requests in OpenShift to provide more buffer.]
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: [Open/In Progress/Done/Deferred]
  * **Task**: [Description of action, e.g., Create new Prometheus alerts for Redis 'used\_memory\_rss' approaching configured limits.]
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: [Open/In Progress/Done/Deferred]
  * **Task**: [Description of action, e.g., Develop a comprehensive runbook for Redis cluster OOM issues on OpenShift.]
    **Owner**: [Team/Individual]
    **Due Date**: [YYYY-MM-DD]
    **Status**: [Open/In Progress/Done/Deferred]

-----

## 5\. Lessons Learned

**What Went Well?**

  * [e.g., Quick identification of the OOMKilled events from OpenShift logs.]
  * [e.g., Effective communication within the incident response team.]

**What Could Be Improved?**

  * [e.g., Our ConfigMap deployment process needs better validation for critical application settings.]
  * [e.g., The monitoring for Redis memory usage could be more proactive and granular.]
  * [e.g., Need a more robust testing environment that mirrors production resource constraints.]

**Knowledge Gaps Identified**:

  * [e.g., Understanding of Redis 'maxmemory-policy' interactions with containerized environments.]

-----

## 6\. Supporting Information / Links

**Relevant Logs**:

  * [Link to OpenShift pod logs for Redis during the incident]
  * [Link to Redis server logs]

**Monitoring Dashboards**:

  * [Link to Grafana/Prometheus dashboard showing Redis metrics (memory, connections, etc.)]
  * [Screenshot of key metrics during the incident]

**OpenShift Events**:

  * [Output of 'oc get events -n \<namespace\>' during the incident timeframe]

**Configuration Files**:

  * [Link to Git commit of the problematic Redis ConfigMap]
  * [Link to Git commit of the rolled-back Redis ConfigMap]

**Related Tickets/Issues**:

  * [Link to JIRA ticket for the incident]
  * [Link to follow-up tasks/issues]

**Communication**:

  * [Link to Slack/Teams channel where incident was discussed]