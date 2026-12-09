Here are the rollback questions an interviewer is likely to ask on Recreate, with short model answers.

**1. How do you roll back a Recreate deployment?**
Rollback is itself another Recreate. We stop the faulty new version and deploy the previous version, so there is downtime again. In Kubernetes: `kubectl rollout undo deployment/<name>`, which redeploys the previous ReplicaSet.

**2. Why is rollback slower or riskier than in Rolling or Blue-Green?**
In Rolling, old pods keep serving until the new ones are healthy, so a bad release can be halted early. In Blue-Green, the old environment is still running, so rollback is just a traffic switch. In Recreate, the old version is already gone, so we have to start it again, and users see an outage during that time.

**3. What if the new version is broken and the old one is already stopped?**
The whole app is down until we either fix forward or redeploy the old version. This is the main risk of Recreate, which is why it's not suited for critical production systems.

**4. How do you make rollback safer?**
- Keep previous image versions tagged and available in the registry (never rely only on `latest`).
- Use readiness and liveness probes so a bad version is detected quickly.
- Take a backup or snapshot before deployment.
- Deploy during a maintenance window.
- Keep `revisionHistoryLimit` set so old ReplicaSets are retained for `rollout undo`.

**5. What about database changes during rollback?**
This is a common follow-up. If the new version ran a schema migration, rolling back the app alone may break it because the old code doesn't understand the new schema. Answer: use backward-compatible migrations (expand/contract pattern), or have a tested down-migration or a DB backup to restore.

**6. How do you reduce the downtime of a rollback?**
Keep the old image cached on the node, keep startup time low, use health checks, and automate the rollback so it triggers on failed readiness instead of waiting for manual action.

**7. When would you choose another strategy because of rollback concerns?**
If the app needs fast rollback or zero downtime, I'd use Blue-Green (instant switch back) or Canary (limited blast radius), assuming the versions can coexist.

**Short answer you can memorize:**

> "Rollback in Recreate means redeploying the previous version, which causes another downtime window. It's slower and riskier than Blue-Green or Rolling, so we mitigate it with versioned images, health probes, backups before release, backward-compatible DB changes, and deploying in a maintenance window."

I