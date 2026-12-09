# Rolling Update Deployment Strategy
A Rolling Update deployment strategy is used when we want to deploy a new application version gradually by replacing old application instances with new ones, without taking the entire application offline.
- Instead of stopping all existing instances and deploying the new version at once, we update instances in small batches.

# When to Choose & When to Avoid

How to explain when you would choose Rolling Update**

Remember these five keywords:

- **High availability:** Application should remain accessible.
- **Minimal downtime:** Avoid stopping the entire application.
- **Gradual deployment:** Update instances or pods in batches.
- **Resource efficiency:** No requirement for a complete duplicate environment.
- **Health checks:** Verify each updated instance before proceeding.

How to explain when you would Avoid Rolling Update :

- Old and new versions cannot coexist.
- Database changes are not backward compatible.
- You need instant traffic switching or rollback.
- You need controlled testing with a small percentage of users.
- Your application cannot tolerate instance replacement.
- You don't have sufficient deployment capacity.

**Important:** Rolling updates can still work with database migrations and stateful applications if you design backward-compatible migrations, graceful shutdown, connection draining, and appropriate readiness checks. The issue is not the deployment strategy itself, but whether the application supports gradual replacement.


1\. **Breaking database schema changes**

- When the new application version is incompatible with the existing database schema.
- Old and new application versions may fail while accessing the database.

2\. **Major application architecture changes**

- When the new version requires significant architectural changes that cannot coexist with the old version.

3\. **Version compatibility issues**

- When old and new application versions cannot run simultaneously.
- For example, incompatible API contracts or shared data formats.

4\. **Single-instance applications**

- When an application runs on only one instance and cannot tolerate downtime during replacement.

5\. **Strict version consistency requirements**

- When all application instances must run exactly the same version at the same time.

6\. **High-risk production releases**

- When you want to test a new version with a small percentage of real production traffic before deploying it everywhere. Canary deployment is more suitable.

7\. **Instant rollback requirements**

- When you need to switch immediately back to the previous version. Blue-Green deployment may be more suitable.

8\. **Insufficient infrastructure capacity**

- When the infrastructure cannot accommodate the temporary additional capacity required by rolling updates, depending on the deployment configuration.

9\. **Applications requiring complete shutdown**

- When deployment requires stopping all existing processes before starting the new version.

10\. **Long-running or stateful workloads**

- When instances maintain local sessions, in-memory state, or active jobs that cannot safely move or drain during replacement.


# Real-life use cases of Rolling Update Deployment


**Practical example to remember:** If I have 10 application pods running in Kubernetes and need to deploy a new version, I can use Rolling Update to replace old pods gradually while maintaining application availability.

You can use these examples in DevOps interviews and real project discussions.

1\. **E-commerce application releases**

- Deploy new features such as payment updates, product search, or checkout improvements.
- Update application instances gradually while customers continue shopping.

2\. **Production bug fixes**

- Deploy a critical bug fix without stopping the entire application.
- Replace old instances in batches and verify application health after each batch.

3\. **Microservices deployment**

- Update individual microservices such as User, Order, and Payment services.
- Replace old containers or Kubernetes pods gradually.

4\. **Kubernetes application upgrades**

- Deploy a new Docker image version using Kubernetes Deployments.
- Kubernetes gradually terminates old pods and creates new pods based on `maxSurge` and `maxUnavailable`.

5\. **ECS service deployment**

- Deploy a new task definition revision.
- ECS gradually replaces old tasks with new tasks while maintaining the desired number of healthy tasks.

6\. **Backend API updates**

- Deploy changes to REST APIs without interrupting requests from frontend applications.
- Keep old instances serving traffic while new instances are updated.

7\. **Application security patches**

- Deploy updated application versions containing security fixes.
- Update instances gradually instead of shutting down the entire application.

8\. **Regular production releases**

- Deploy weekly or daily application updates.
- Avoid full application downtime during frequent releases.

9\. **Application configuration updates**

- Update application configurations or runtime settings across multiple instances.
- Gradually replace instances to ensure the new configuration works correctly.

10\. **High-availability applications**

- Update applications running across multiple availability zones.
- Maintain sufficient healthy instances to serve traffic during deployment.


# Rolling Deployment Strategy – Application-Based Explanation


A Rolling Deployment is a deployment strategy in which we gradually replace the old application version with the new version in small batches instead of replacing all instances at once.

**Main objective:**

- Minimize application downtime.
- Maintain application availability during deployment.
- Deploy application updates gradually.
- Reduce deployment risk by validating updated instances before proceeding.

**Example:**

An application is running on 4 instances with version V1. We need to deploy version V2.

Instead of stopping all 4 instances, we update them gradually while the remaining healthy instances continue serving application traffic.

---

## 1. Single Instance Application

**Scenario:** Application running on only one EC2 instance.

- One EC2 instance is running Application V1.
- We need to deploy Application V2.
- The existing application may need to stop before the new version starts.
- During deployment, users may experience downtime because no other instance is available to handle requests.

**Example:** A small internal application running on a single EC2 instance.

**Rolling Deployment suitability:** Not ideal for zero-downtime deployment.

**Alternative:**

- Recreate deployment if downtime is acceptable.
- Add another instance and configure a load balancer.
- Consider Blue-Green deployment if traffic switching is required.

---

## 2. Multiple EC2 Instances Application

**Scenario:** Application running on 4 EC2 instances behind an Application Load Balancer (ALB).

Initial state:

- Instance 1 → V1
- Instance 2 → V1
- Instance 3 → V1
- Instance 4 → V1

Deployment process:

1. Take one instance out of service or drain its connections.
2. Deploy the new application version.
3. Perform health checks.
4. Add the updated instance back into service.
5. Repeat the process for the remaining instances.

**Deployment progression:**

| Stage   | Instance 1 | Instance 2 | Instance 3 | Instance 4 |
| ------- | ---------- | ---------- | ---------- | ---------- |
| Initial | V1         | V1         | V1         | V1         |
| Step 1  | V2         | V1         | V1         | V1         |
| Step 2  | V2         | V2         | V1         | V1         |
| Step 3  | V2         | V2         | V2         | V1         |
| Final   | V2         | V2         | V2         | V2         |

**Example:** E-commerce application handling customer requests.

**Why use Rolling Deployment?**

- Remaining healthy instances continue serving traffic.
- No need to stop the entire application.
- Application updates happen gradually.
- Health checks help identify deployment issues.

---

## 3. EC2 Auto Scaling Group (ASG)

**Scenario:** Application running on EC2 instances managed by an Auto Scaling Group.

Example configuration:

- Desired capacity = 4 instances.
- Minimum capacity = 2 instances.
- Maximum capacity = 6 instances.
- Current version = V1.
- New version = V2.

**Deployment process:**

1. Initially, 4 instances are running V1.
2. Start an Instance Refresh with the updated launch template or AMI.
3. ASG launches replacement instances with V2, subject to configured capacity limits.
4. Wait for new instances to pass health checks.
5. Gradually terminate old V1 instances.
6. Continue until all instances are running V2.

**Example:** E-commerce application where traffic changes throughout the day.

**AWS feature:** EC2 Auto Scaling Instance Refresh.

**Important configurations:**

- Minimum healthy percentage.
- Maximum healthy percentage.
- Instance warm-up.
- Health check type.
- Skip matching.

---

## 4. ECS Application – Rolling Deployment

**Scenario:** Application running as an ECS service with multiple tasks.

- Initially, 4 ECS tasks are running Application V1.
- We update the ECS task definition to use V2.
- ECS gradually starts new tasks.
- New tasks must pass health checks.
- Old tasks are gradually stopped.
- Remaining healthy tasks continue serving traffic.

**Example:** Microservices application running on ECS Fargate.

**Important configurations:**

| Configuration           | Meaning                                                                         |
| ----------------------- | ------------------------------------------------------------------------------- |
| Desired count           | Number of tasks we want running.                                                |
| Minimum healthy percent | Minimum percentage of desired tasks that must remain healthy during deployment. |
| Maximum percent         | Maximum percentage of desired tasks that can run during deployment.             |
| Health checks           | Validate new tasks before accepting traffic.                                    |

**AWS feature:** ECS rolling deployment using the ECS deployment controller.

---

## 5. Kubernetes Application – Rolling Update

**Scenario:** Application running on a Kubernetes cluster with 4 replicas (Pods).

- Initially, all 4 Pods are running Application V1.
- We update the Deployment with a new Docker image V2.
- Kubernetes gradually creates new Pods.
- It waits for new Pods to become Ready.
- Old Pods are gradually terminated.
- Remaining healthy Pods continue serving traffic through the Kubernetes Service.

**Example:** E-commerce application with Order Service running on 4 replicas.

### 5.1 Kubernetes Rolling Update Configuration

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-service
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
  selector:
    matchLabels:
      app: order-service
  template:
    metadata:
      labels:
        app: order-service
    spec:
      containers:
        - name: order-service
          image: order-service:v2
          ports:
            - containerPort: 5000
```

### 5.2 Important Kubernetes Parameters

| Parameter         | Meaning                                                                   |
| ----------------- | ------------------------------------------------------------------------- |
| replicas: 4       | Maintain 4 desired Pods.                                                  |
| maxSurge: 1       | Allow 1 additional Pod above the desired replica count during deployment. |
| maxUnavailable: 1 | Allow up to 1 Pod to be unavailable during deployment.                    |
| readinessProbe    | Checks whether the application is ready to receive traffic.               |
| livenessProbe     | Checks whether the container should be restarted.                         |

### 5.3 Deployment Progression

| Stage   | V1 Pods | V2 Pods | Total |
| ------- | ------: | ------: | ----: |
| Initial |       4 |       0 |     4 |
| Step 1  |       3 |       1 |     4 |
| Step 2  |       2 |       2 |     4 |
| Step 3  |       1 |       3 |     4 |
| Final   |       0 |       4 |     4 |

*Illustrative progression. Kubernetes may temporarily run 5 Pods because maxSurge is 1.*

### 5.4 Kubernetes Deployment Commands

**Check deployment:**

```bash
kubectl get deployments
```

**Update application image:**

```bash
kubectl set image deployment/order-service \
  order-service=order-service:v2
```

**Monitor deployment:**

```bash
kubectl rollout status deployment/order-service
```

**Check Pods:**

```bash
kubectl get pods -o wide
```

**Check deployment history:**

```bash
kubectl rollout history deployment/order-service
```

**Rollback deployment:**

```bash
kubectl rollout undo deployment/order-service
```

**Check rollout details:**

```bash
kubectl describe deployment order-service
```


## 6. Advantages and Disadvantages

| Advantages                                                                | Disadvantages                                     |
| ------------------------------------------------------------------------- | ------------------------------------------------- |
| Minimal or no downtime                                                    | Old and new versions coexist temporarily.         |
| Gradual deployment                                                        | Deployment can take longer.                       |
| Better resource utilization than maintaining a full duplicate environment | Requires proper capacity planning.                |
| Health checks help identify failures                                      | Rollback may take time.                           |
| Suitable for frequent releases                                            | Requires backward-compatible application changes. |

---

## 7. Comparison of Deployment Strategies

| Strategy       | How it works                                                  | Best use case                              |
| -------------- | ------------------------------------------------------------- | ------------------------------------------ |
| Rolling Update | Gradually replaces old instances with new ones.               | High-availability applications.            |
| Recreate       | Stops old version and deploys new version.                    | Applications where downtime is acceptable. |
| Blue-Green     | Maintains two environments and switches traffic.              | Quick traffic switching and rollback.      |
| Canary         | Releases to a small percentage of users before wider rollout. | High-risk production releases and testing. |

---

## 8. Important DevOps Interview Questions

1. What is Rolling Deployment?
2. When would you choose Rolling Deployment?
3. What is the difference between Rolling and Blue-Green deployment?
4. How does Kubernetes perform a Rolling Update?
5. What are `maxSurge` and `maxUnavailable`?
6. What happens if a new Pod fails its readiness probe?
7. How do you roll back a failed Kubernetes deployment?
8. How do you perform rolling deployment in an EC2 Auto Scaling Group?
9. How does ECS replace old tasks with new tasks?
10. How do you ensure zero downtime during rolling deployment?
11. What happens if the deployment fails halfway?
12. How do you handle database schema changes during rolling deployment?


## 9. Quick Revision

- **Rolling Deployment:** Replace old instances gradually.
- **Single Instance:** Not ideal for zero-downtime rolling deployment.
- **Multiple Instances:** Update instances in batches.
- **EC2 Auto Scaling:** Use Instance Refresh.
- **ECS:** Use rolling service deployment.
- **Kubernetes:** Use Deployment RollingUpdate.
- **maxSurge:** Maximum additional Pods during deployment.
- **maxUnavailable:** Maximum Pods allowed to be unavailable.
- **Readiness Probe:** Determines whether a Pod can receive traffic.
- **Rollback:** Restore the previous application version.

**Key takeaway:** Rolling Deployment is useful when application availability is important and old and new application versions can coexist during the deployment process.
