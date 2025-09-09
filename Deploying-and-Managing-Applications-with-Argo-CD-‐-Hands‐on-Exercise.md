## Introduction
This exercise will guide you through the process of deploying and managing applications using Argo CD, a declarative GitOps continuous delivery tool for Kubernetes. You'll learn how Argo CD ensures that your application's desired state matches the actual state in the cluster.

## Prerequisites
- A running Kubernetes cluster (minikube, kind, or any other Kubernetes cluster)
- Argo CD installed on your cluster (v2.0 or later)
- Access to the Argo CD UI (typically accessed via port-forward or ingress)
- `kubectl` CLI tool installed and configured to access your cluster
- Git repository access (for tracking application configurations)

## Key Concepts
Before starting the exercise, understand these key concepts:
- **Application**: In Argo CD, an Application defines what you want to deploy and where
- **Sync Status**: Shows whether the live state matches the desired state
- **Health Status**: Indicates if your application is operating correctly
- **Sync Policy**: Determines how Argo CD should handle changes in your Git repository
- **Self-Heal**: Automatically corrects any manual changes made to the cluster

## Exercise Steps

### 1. Creating an Application in Argo CD

#### Purpose
Creating an application in Argo CD establishes the connection between your Git repository (source of truth) and your Kubernetes cluster. This defines what you want to deploy and where it should be deployed.

#### Detailed Steps
1. Log into the Argo CD UI
   - Access your Argo CD UI (typically at `https://localhost:8080` if port-forwarding)
   - Use your credentials (default admin password can be retrieved using `kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d`)

2. Click on '+ New App' button
   - Located in the top left corner of the UI
   - This starts the application creation wizard

3. Fill in the application details:
   ```yaml
   GENERAL:
   - Application Name: guestbook
     # A unique name for your application in Argo CD
   - Project: default
     # The Argo CD project to organize applications (default is fine for testing)
   - Sync Policy: Manual
     # Determines if Argo CD should automatically sync changes from Git

   SOURCE:
   - Repository URL: https://github.com/argoproj/argocd-example-apps.git
     # The Git repository containing your application manifests
   - Path: guestbook
     # The directory in the repository containing your Kubernetes manifests
   
   DESTINATION:
   - Cluster: https://kubernetes.default.svc
     # The target Kubernetes cluster (default is the same cluster where Argo CD runs)
   - Namespace: default
     # The target namespace for your application
   ```

4. Advanced Settings (Optional but Important):
   - Directory Recurse: Enable if your manifests are in nested directories
   - Auto-Sync: Leave disabled for now (we'll enable it later)
   - Self-Heal: Leave disabled for now (we'll enable it later)

5. Click 'Create' to create the application
   - This only creates the application definition
   - No resources are deployed yet (that happens during sync)

### 2. Syncing the Application

#### Purpose
Syncing is the process where Argo CD applies the desired state (defined in Git) to your cluster. This is a key GitOps operation that ensures your cluster matches what's in your Git repository.

#### Detailed Steps
1. Find your application on the Applications dashboard
   - Applications are displayed as tiles showing sync and health status
   - Look for the `guestbook` application we just created
   - The app should show as 'OutOfSync' (yellow) since we haven't deployed anything yet

2. Click on the application tile to view details
   - This opens the application details page
   - You'll see a visualization of all resources defined in your Git repository
   - Resources will be shown in yellow (OutOfSync) as they don't exist in the cluster yet

3. Understanding the Sync Operation
   - Sync compares the manifests in Git (desired state) with the live state in your cluster
   - It then creates/updates/deletes resources to match the Git state
   - This is a declarative approach - you declare what you want, Argo CD makes it happen

4. Click 'Sync' button
   - Located in the top left of the application details page
   - This opens the sync operation panel

5. Review the resources to be created
   - You should see:
     * Deployment: `guestbook-ui`
     * Service: `guestbook-ui`
   - Each resource will show what changes will be made
   - This is your chance to verify the changes before applying them

6. Sync Options:
   - Prune: Deletes resources that are no longer in Git (leave checked)
   - Replace: Forces resource recreation (leave unchecked for now)
   - Auto-Create Namespace: Creates namespace if it doesn't exist (optional)

7. Click 'Synchronize' to deploy the application
   - Watch the sync process in real-time
   - Resources will turn green as they are successfully created
   - The sync is complete when all resources are green

### 3. Verifying the Deployment

#### Purpose
After syncing, it's important to verify that your application was deployed correctly and is running as expected. We'll check this both through the Argo CD UI and directly in the cluster.

#### Detailed Steps
1. Check the application status in Argo CD UI
   - Look at the overall application health status (should be green)
   - Check individual resource statuses:
     * Deployment: Should show desired pod count and ready pod count
     * Service: Should show the service type and port
     * Pods: Should show as running with no crash loops

2. Understanding the Status Indicators
   - Sync Status (Left icon):
     * Green: In sync with Git
     * Yellow: Out of sync
     * Red: Sync failed
   - Health Status (Right icon):
     * Green: Healthy
     * Yellow: Progressing
     * Red: Degraded

3. Verify resources in your cluster:
   ```bash
   # Check the deployment status
   kubectl get deployments -n default
   # Should show guestbook-ui with desired replicas matching available replicas

   # Check the service configuration
   kubectl get services -n default
   # Should show guestbook-ui service with correct port mappings

   # Check pod status and health
   kubectl get pods -n default
   # Should show guestbook pods in Running state
   
   # Get detailed information about the deployment
   kubectl describe deployment guestbook-ui -n default
   # Reviews events and conditions for troubleshooting if needed
   ```

4. Access the Application (Optional)
   ```bash
   # Port forward the service to test
   kubectl port-forward svc/guestbook-ui 8081:80
   # Access http://localhost:8081 in your browser
   ```

5. Check Application Logs
   ```bash
   # Get pod name first
   kubectl get pods -n default
   # Check logs
   kubectl logs <pod-name> -n default
   ```

### 4. Making Changes and Auto-Sync

#### Purpose
Auto-sync and self-heal are powerful features in Argo CD that automate the maintenance of your desired state. Auto-sync automatically applies changes from Git, while self-heal prevents and corrects manual changes in the cluster.

#### Understanding the Features
- **Auto-Sync**: 
  * Automatically syncs when Git repository changes
  * Eliminates need for manual sync operations
  * Ensures faster deployment of changes
  
- **Self-Heal**:
  * Monitors for unauthorized cluster changes
  * Automatically reverts manual cluster changes
  * Maintains consistency with Git source of truth

#### Detailed Steps

1. Enable auto-sync:
   - Go to Application details page
   - Click on 'App Details' button (top right)
   - In the Sync Policy section:
     * Enable 'Auto-Sync'
     * Choose sync options:
       - Prune Resources: Remove resources that are no longer in Git
       - Self Heal: Revert manual cluster changes
     * Understand the implications:
       - Any Git changes will be automatically deployed
       - Great for development, but be careful in production
   - Click 'Save' to apply changes

2. Configure self-heal:
   - In App Details (same screen)
   - Under Sync Policy:
     * Enable 'Self Heal'
     * This protects against direct cluster changes
     * Useful for enforcing GitOps practices
   - Additional Options:
     * Allow Empty Values: Handles null/empty fields
     * Apply Out of Sync Only: Only sync resources that differ
   - Click 'Save' to apply changes

3. Understanding Sync Options:
   ```yaml
   syncPolicy:
     automated:
       prune: true      # Deletes resources removed from Git
       selfHeal: true   # Reverts manual cluster changes
     syncOptions:
       - CreateNamespace=true    # Creates namespace if missing
       - PrunePropagationPolicy=foreground  # Careful deletion
       - PruneLast=true         # Delete resources last
   ```

### 5. Testing Sync and Self-Heal

#### Purpose
This section demonstrates how Argo CD maintains the desired state by automatically detecting and correcting differences between the Git configuration and the cluster state.

#### Understanding State Management
- **Desired State**: Defined in Git repository
- **Actual State**: Current state in the Kubernetes cluster
- **Drift**: When actual state differs from desired state
- **Reconciliation**: Process of bringing actual state back to desired state

#### Detailed Steps

1. Make a manual change to deployment:
   ```bash
   # Scale the deployment to 5 replicas (different from Git config)
   kubectl scale deployment guestbook-ui --replicas=5
   
   # Verify the change
   kubectl get deployment guestbook-ui
   # You should temporarily see 5 replicas
   ```

2. Observe Argo CD's response:
   - Watch the application in Argo CD UI
   - Notice the following sequence:
     1. Detection Phase:
        * Argo CD detects the unauthorized change
        * Application shows "Out of Sync" status
        * The changed resource is highlighted
     
     2. Reconciliation Phase:
        * If auto-sync and self-heal are enabled:
          - Argo CD automatically reverts the change
          - Replicas return to the number specified in Git
        * If auto-sync is disabled:
          - The application remains "Out of Sync"
          - Manual sync required
     
     3. Final State:
        * Deployment returns to desired state
        * Sync status returns to "Synced"
        * Health status remains "Healthy"

3. Verify the reconciliation:
   ```bash
   # Check the deployment again
   kubectl get deployment guestbook-ui
   # Should show original replica count from Git
   
   # Check the events
   kubectl describe deployment guestbook-ui
   # Look for scaling events in the output
   ```

4. Understanding the Logs:
   - Check Argo CD logs for reconciliation events:
     ```bash
     kubectl logs -n argocd \
       -l app.kubernetes.io/name=argocd-application-controller
     ```
   - Look for messages about:
     * Drift detection
     * Reconciliation actions
     * Sync operations

### 6. Application Health Assessment

#### Purpose
Understanding application health in Argo CD is crucial for maintaining reliable applications. This section teaches you how health assessment works and how to interpret different health states.

#### Understanding Health Assessment
- **Health Status Types**:
  * Healthy: Application is fully operational
  * Progressing: Application is working towards healthy state
  * Degraded: Application has issues requiring attention
  * Missing: Resources are not found
  * Unknown: Health cannot be determined

- **Health Checks**:
  * Kubernetes resources: Based on resource-specific criteria
  * Custom health checks: Can be defined for specific needs
  * Aggregate health: Combines health of all resources

#### Detailed Steps

1. View application health:
   a. Overall Health Status:
      - Look at the health indicator in the applications list
      - Green check: Healthy
      - Yellow triangle: Progressing
      - Red exclamation: Degraded
   
   b. Resource-specific Health:
      - Click on individual resources in the tree view
      - Review resource-specific health criteria:
        * Deployments: Ready replicas vs desired replicas
        * Services: Endpoint availability
        * Pods: Running status and container health
   
   c. Review the Conditions section:
      - Click on resources to see conditions
      - Common conditions:
        * Available
        * Progressing
        * ReplicaFailure

2. Understanding Different Resource Health Criteria:
   ```yaml
   Deployment Health:
   - Healthy: Available replicas = desired replicas
   - Progressing: Rolling update in progress
   - Degraded: Available replicas < desired replicas

   Service Health:
   - Healthy: Service has endpoints
   - Degraded: No endpoints available

   Pod Health:
   - Healthy: Running and ready
   - Progressing: Being scheduled or starting
   - Degraded: CrashLoopBackOff or other errors
   ```

3. Intentionally break the application:
   ```bash
   # Delete the service to simulate a problem
   kubectl delete service guestbook-ui
   
   # Verify service is gone
   kubectl get service guestbook-ui
   ```

4. Observe health status change and recovery:
   a. Watch the UI:
      - Service shows as missing/degraded
      - Overall health may change
      - Auto-sync may trigger recovery
   
   b. Monitor recovery:
      - If auto-sync enabled:
        * Service automatically recreates
        * Health returns to normal
      - If manual sync:
        * Need to click sync to recover
   
   c. Check recovery status:
      ```bash
      # Verify service recreation
      kubectl get service guestbook-ui
      
      # Check service details
      kubectl describe service guestbook-ui
      ```

5. Advanced Health Checks:
   - Custom health checks can be added in resource manifests
   - Health assessment can be customized using Lua scripts
   - Resource hooks can perform complex health checks

### 7. Rolling Back

#### Purpose
Rollbacks are a critical feature for maintaining application reliability. This section teaches you how to safely return to a previous known-good state when issues arise.

#### Understanding Rollbacks
- **Revision History**: 
  * Each sync operation creates a new revision
  * Revisions store the complete state at that point
  * Includes manifest details and sync results

- **Rollback Process**:
  * Reverts to a previous known-good state
  * Creates a new revision (doesn't delete history)
  * Can be automated or manual

#### Detailed Steps

1. View application history:
   a. Access History:
      - Go to Application details
      - Click on 'History and Rollback'
      - Each entry represents a sync operation
   
   b. Understanding Revision Information:
      - Revision number: Incremental ID
      - Deployment time: When sync occurred
      - Source: Git commit information
      - Status: Success/Failed
      - Manifest details: Complete configuration at that point

2. Analyzing Revisions:
   ```yaml
   Revision Details:
   - ID: Unique identifier
   - Author: Who made the change
   - Message: Git commit message
   - Changes: Resources modified
   - Status: Success/Failed/Progressing
   ```

3. Prepare for Rollback:
   - Identify the target revision
   - Review the changes between current and target
   - Understand the impact of rollback
   - Consider database migrations or stateful components

4. Perform a rollback:
   a. Select Revision:
      - Choose the desired revision from history
      - Review the manifest differences
      - Understand what will change
   
   b. Initiate Rollback:
      - Click 'Rollback' button
      - Review the rollback preview
      - Confirm the operation
   
   c. Monitor Progress:
      - Watch the sync process
      - Check resource health
      - Verify application functionality

5. Post-Rollback Actions:
   ```bash
   # Verify deployment state
   kubectl get deployments,services,pods
   
   # Check application logs
   kubectl logs -l app=guestbook-ui
   
   # Verify application functionality
   kubectl port-forward svc/guestbook-ui 8080:80
   ```

6. Rollback Best Practices:
   - Always review changes before rolling back
   - Test rollbacks in non-production first
   - Document rollback procedures
   - Keep important revisions tagged
   - Monitor application after rollback

## Success Criteria
- ✅ Successfully created an Argo CD application
- ✅ Deployed the application to your cluster
- ✅ Verified the deployment status
- ✅ Tested auto-sync and self-heal capabilities
- ✅ Performed and verified a rollback operation

## Cleanup
```bash
# Delete the application from Argo CD UI or use:
argocd app delete guestbook
```

## Additional Challenges
1. Try deploying a different application from the example repository
2. Experiment with different sync policies
3. Test different health check mechanisms
4. Try deploying to a different namespace
5. Explore application pruning options
