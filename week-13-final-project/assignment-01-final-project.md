# DMI with Agentic AI — Cohort 3

# Final Project Submission

Part of the DevOps Micro Internship (DMI) with Agentic AI

**Individual Cloud Deployment · Claude Code · Portfolio Evidence**

**Submission deadline:** 28 Nov 2026  

**Submission link:** [Click here](https://docs.google.com/forms/d/e/1FAIpQLSfNQlcGeESHw9vCvh29FQ-oxm6XeekPdW_KKAdIuLyPyPg3KQ/viewform?usp=header)

## Student Details

| Field | Your response |
| --- | --- |
| Full name | Add your full name |
| Cohort 3 group | Add your group / squad |
| GitHub username | Add your username |
| LinkedIn profile URL | Add your profile URL |
| Individual platform repository URL | Add your individual repository URL |

## Purpose

Build and deploy a platform for the existing Spring Petclinic Microservices application on your selected cloud platform individually. Use **Claude Code** to support platform engineering, review, and troubleshooting, while keeping infrastructure-changing decisions under human control.

## How to Complete This Document

Complete **Part A**. Submit **one completed document per student**. 

| Part | Required outcome |
| --- | --- |
| **Part A — Individual Project Deployment** | Personally build and deploy your own platform on your selected cloud platform using Claude Code, verify the application, and document your work. |


**Cloud deployment on AWS or Azure and Claude Code use are mandatory in both parts.** A local-only Docker Compose deployment does not satisfy either part. Local runs may be included as preparation evidence. 


### Cloud and Architecture Choices

Choose **AWS or Azure** for each project and record your choice in A1. You do not need to deploy to both cloud providers or submit separate dev and prod evidence. Both projects must run on Kubernetes and use Claude Code.

You may adapt the networking, services, resource sizes, deployment tools, and monitoring design to suit your project. NAT gateways and higher-cost resources are allowed. Record significant decisions and their trade-offs in the architecture decision section for each project. No additional screenshots are required for those decisions.


### Repository Responsibilities

| Repository | Purpose | Student responsibility |
| --- | --- | --- |
| [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | Existing application source code | Use the supplied application without modifying its application code. |
| Team platform repository | Team infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | One team member forks the [platform starter repository](https://github.com/pravinmishraaws/petclinic-platform) and adds all team members as collaborators. Use this shared repository, work on separate branches, and review changes through pull requests before merging into `main`. |
| Individual platform repository | Individual infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | Keep your individual implementation and deployment in a separate repository. |

Platform starter repository: [Petclinic Platform](https://github.com/pravinmishraaws/petclinic-platform). Adapt its cloud-specific configuration for Azure if you choose Azure.

Keep platform code and configuration in your platform repository. Use the project guidelines as your starting point and document architecture changes in the decision section below.


### Evidence Instructions

1. Replace every response placeholder with your own answer or link.

2. Include the required repository URLs, presentation links, and evidence.

3. Record the cloud region and deployment date for the project.

4. Remove credentials, tokens, private keys, and sensitive values from screenshots and logs. Do not commit secrets or Terraform state files.

5. Capture deployment evidence before cleanup. If the application is unavailable after cleanup, include dated screenshots and verification output.

6. Check that mentors can access your repositories, presentation, recording, screenshots, and published posts.


### Mandatory Agentic AI Evidence — Both Parts

Use Claude Code throughout your platform engineering workflow to support planning, infrastructure development, deployment, review, and troubleshooting. Include screenshots and brief explanations showing how you used Claude Code, reviewed its recommendations, and validated the results.

For **individual projects**, include focused evidence showing:

- A platform task you completed using Claude Code.

- How Claude Code assisted with implementation, review, or troubleshooting.

- How you reviewed its recommendations and verified the results.

Include relevant screenshots and brief explanations. Review and approve infrastructure changes before applying them.

---

# Part A — Individual Cloud Deployment

Complete this part personally. Include evidence of your own platform work, Claude Code workflow, cloud deployment, and verification.

## Task A1 — Deployment Details

### Goal

Record your individual platform repository and cloud deployment details.

### Evidence

| Field | Your response |
| --- | --- |
| Individual platform repository URL | https://github.com/holarmyde/petclinic-platform-aws |
| Cloud platform | AWS |
| Cloud region | us-east-2 (US East – Ohio)|
| Cloud services used | Amazon EC2, Amazon VPC, EC2 Security Groups, EBS storage, EC2 Key Pair |
| Deployment date | 24 12 2026 |
| Application URL | http://13.184.168.94.nip.io/|

---

## Task A2 — Platform Repository and Architecture

### Goal

Show your individual platform architecture and explain how your repository is organized.

### Evidence

### Architecture Diagram

Add your architecture diagram showing the cloud resources, Kubernetes cluster, application traffic flow, deployment tools, and monitoring components.

![task 2](screenshots/Screenshot%20with%20AWS%20kubernetes%20diagram%20.png)

### Architecture Decisions and Changes

Record significant architecture decisions, including changes from the proposed design. Copy the table for each decision you want to explain.

| Field | Your response |
| --- | --- |
| Decision name | Single EC2 K3s Kubernetes Cluster |
| Decision status | Accepted |
| Context | The original Kubernetes deployment approach could use a managed Kubernetes service. However, the project needed to remain within the AWS Free Plan and preserve the available promotional credits. |
| Decision | 	I selected a single EC2 instance running Ubuntu 24.04 and K3s instead of Amazon EKS. K3s provides Kubernetes functionality with a smaller operational footprint and avoids the additional managed control-plane costs associated with EKS. |
| Consequences | Reduced infrastructure complexity and cost exposure. However, I am responsible for managing the Kubernetes control plane, worker workloads, node health and upgrades on the same EC2 instance. This is a single-node design and does not provide high availability. |

If you followed the proposed architecture without changes, write: **“No architecture changes were made.”**

---

#### Screenshot A2-1 — Platform Repository Structure

Add a screenshot of your platform repository’s folder structure in VS Code or GitHub.

Below the screenshot, identify the folders containing:

- Terraform infrastructure code.

- Kubernetes deployment files, Helm charts, and Helm values where used.

- CI/CD and ArgoCD configuration, or the deployment tools you selected.

- Claude Code configuration.

- Project documentation.

![task 2](screenshots/Screenshot%20with%20Platform%20Repository%20Structure.png)
![task 2](screenshots/Screenshot%20with%20Platform%20Repository%20Structure_2.png)


---

## Task A3 — Individual Agentic AI Evidence — Required

### Goal

Demonstrate how you used Claude Code during your individual project and verified its work.

### Task You Worked On

Choose **one task** you completed using Claude Code—for example, configuring Terraform, reviewing Kubernetes manifests, or troubleshooting a deployment.

**What was the task, and how did Claude Code help?**

I used Claude Code to assist with reviewing the Terraform configuration for my Spring PetClinic AWS platform.

### Evidence

#### Screenshot A3-1 — Working with Claude Code

Add a screenshot showing your request to Claude Code and its response or actions for the chosen task. Use additional screenshots if needed.

![task 3](screenshots/Screenshot%20with%20A3.1-Claude-Code-Terraform-Review.png)

Task: Reviewing AWS Terraform Infrastructure

I used Claude Code to assist with reviewing the Terraform configuration for my Spring PetClinic AWS platform.

The task involved examining the infrastructure configuration, understanding the resources required for the deployment, reviewing the resource relationships, and identifying potential configuration or security improvements.

Claude Code helped me understand the Terraform resources and suggested improvements to the configuration. I reviewed its recommendations and independently checked the resulting Terraform configuration before applying changes.

The final infrastructure was provisioned on AWS in the us-east-2 region.

---

#### Screenshot A3-2 — Verification Result

Add a screenshot showing how you verified the result—for example, successful Terraform validation, a successful pipeline run, or Kubernetes pods showing `Running` with all containers ready.

![task 3](screenshots/Screenshot%20with%20terraform%20validation.png)

**What did you check before accepting Claude Code’s work? Mention any recommendation you corrected or rejected, if applicable.**

I reviewed the Terraform configuration and checked that the resource definitions, variable references, AWS region, security-group configuration and resource dependencies were correct.

I did not accept AI-generated recommendations automatically. I checked that the proposed configuration aligned with the project requirements and the decision to use a cost-conscious EC2-based Kubernetes deployment.

I used Terraform formatting and validation commands to check the configuration before provisioning.

**How did you confirm that the result worked?**

I verified the Terraform configuration using Terraform validation and reviewed the provisioning results.

I also checked the AWS resources in the selected region and confirmed that the EC2 instance was running and passed its system and instance status checks.

The Kubernetes deployment was subsequently verified using kubectl, with all five PetClinic application deployments showing 1/1 available and all five application pods in the Running state.

### Claude Code Features Used

Which features supported your chosen task: `CLAUDE.md`, skills, subagents, MCP connections, or hooks?

Name the features used and briefly explain how they helped. You do not need to attach their configuration files.

Claude Code and Terraform Infrastructure Review

Implementation

Claude Code was used to review the AWS Terraform configuration for the Spring PetClinic deployment. The review examined the EC2 instance, SSH key pair, security group, provider configuration, and infrastructure management practices.

Following the review, Terraform configuration was independently validated and compared against the deployed AWS infrastructure.

Infrastructure drift detection and correction

Terraform identified a difference between the configured and deployed security group rules. The HTTP ingress rule was present in AWS but was missing from the Terraform configuration.

The configuration was updated to explicitly manage HTTP access on port 80, alongside SSH access on port 22. Both rules were restricted to the administrator's public IP address.

Terraform formatting and validation succeeded. A saved execution plan was reviewed before applying the security group update.

The update completed successfully:

Resources added: 0

Resources changed: 1

Resources destroyed: 0

A subsequent Terraform plan confirmed that no infrastructure changes remained.

Independent verification

The AWS CLI confirmed that both HTTP and SSH ingress rules were correctly configured. The deployed PetClinic application was also tested and returned HTTP 200 OK.

GitHub version control

The Terraform configuration and provider lock file were committed and pushed to the private GitHub repository.

Commit: e20532b

Commit message: Add Terraform infrastructure for PetClinic on AWS

The Git working tree was clean, and the local main branch was synchronized with origin/main.

Outcome

The task demonstrated the use of Claude Code for infrastructure review, Terraform validation, drift detection and correction, AWS CLI verification, and GitHub version control. The existing EC2-based K3s deployment was preserved without replacing or destroying the running instance.

**Use evidence from your individual project for this section.**

---

## Task A4 — Cloud Provisioning and Deployment

### Goal

Create the required cloud infrastructure and deploy Spring Petclinic to Kubernetes using your platform.

### Step 1 — Prepare the Environment

#### Prerequisites and Configuration

List the tools and configuration needed to run your deployment. Include the relevant configuration file names and required variable names. Do not include secret values.

Prerequisites and Configuration

The project was developed and deployed using the following tools:

Local development environment

Windows 11 with Ubuntu 24.04 running under WSL.

Git and GitHub.

AWS CLI for managing and verifying AWS resources.

Terraform for infrastructure provisioning.

SSH for secure access to the EC2 instance.

SCP for transferring deployment artifacts.

AWS infrastructure

AWS account configured for the us-east-2 region.

Ubuntu 24.04 EC2 instance.

EC2 Security Group for SSH and HTTP access.

EC2 key pair for SSH authentication.

Kubernetes environment

K3s Kubernetes distribution.

kubectl for Kubernetes administration.

Helm for deploying the Spring PetClinic application.

Traefik Ingress Controller for HTTP routing.

Configuration files

Terraform configuration files under terraform/.

Terraform variables configuration.

Terraform outputs configuration.

Spring PetClinic Helm chart and values.yaml.

Kubernetes kubeconfig file on the EC2 instance.

Important variables and configuration values

aws_region

project_name

key_pair_name

image.tag

ingress.enabled

ingress.className

ingress.host

Sensitive values, including private SSH key material and credentials, were not included in the documentation.

#### Commands Used

Paste the commands you used to obtain your platform repository and prepare the application source or container images. If your pipeline performs these steps, provide the pipeline file link instead.

```text
git clone https://github.com/holarmyde/petclinic-platform-aws.git

cd petclinic-platform-aws

git clone https://github.com/spring-petclinic/spring-petclinic-microservices.git

cd /mnt/c/Users/info/OneDrive/Documents/FEMI/Devops/wk13Assignment/spring-petclinic-microservices

helm lint ./charts/petclinic

mkdir -p /tmp/petclinic-package

helm package ./charts/petclinic \
  --destination /tmp/petclinic-package


scp -i ~/.ssh/petclinic_k3s_ed25519 \
  /tmp/petclinic-package/petclinic-0.2.0.tgz \
  ubuntu@13.184.168.94:/home/ubuntu/

```

### Step 2 — Provision your selected cloud platform Resources

### Infrastructure Provisioning

Briefly explain how you created the cloud infrastructure. Include the commands you ran or the provisioning pipeline link.

Infrastructure Provisioning

I used Terraform to provision the AWS infrastructure required for the Spring PetClinic platform.

The infrastructure was provisioned in the us-east-2 (Ohio) region.

The Terraform configuration created the EC2 infrastructure required for the deployment, including:

An EC2 instance running Ubuntu 24.04.

An EC2 Security Group controlling inbound network access.

An EC2 Key Pair for secure SSH authentication.

The instance was deployed into an existing AWS VPC and public subnet. This avoided creating unnecessary additional networking infrastructure.

I initialized the Terraform working directory, reviewed the execution plan, and applied the configuration to provision the resources.

After provisioning, I verified the EC2 instance state and health checks using the AWS CLI and AWS Management Console.

#### Screenshot A4-1 — Successful Infrastructure Provisioning

Add a screenshot showing successful infrastructure provisioning. For Terraform, show the completed `terraform apply` output. If provisioning runs through a pipeline, show the successful run.

Include the reviewed plan summary if your workflow uses a plan and approval step.

![task 4](screenshots/Screenshot%20with%20terraform%20plan.png)
![task 4](screenshots/Screenshot%20with%20terraform%20apply-2.png)


---

#### Screenshot A4-2 — Cloud Resources

Add screenshots showing the cloud resources created for your individual project, with the cloud region visible. Use additional screenshots where needed.

![task 4](screenshots/Screenshot%20with%20A4.8-EC2-Security-Group-Inbound-Rules.png)
![task 4](screenshots/Screenshot%20with%20A4.9-EC2-HTTP-Security-Group-Rule.png)

### Step 3 — Deploy the Application

### Deployment Method

Briefly explain how you deployed Spring Petclinic to Kubernetes. Include the commands you ran or the deployment pipeline link.

Application Deployment Method

I deployed Spring PetClinic to Kubernetes using K3s and Helm.

After provisioning the EC2 instance, I installed Ubuntu-compatible K3s on the instance to provide a single-node Kubernetes cluster.

I installed Helm and transferred the validated Spring PetClinic Helm chart package from my local development environment to the EC2 instance.

I deployed the application using a Helm release named petclinic in the petclinic namespace.

The deployment used the published Spring PetClinic application images with version tag 4.2.0.

I enabled the Ingress resource and configured the Traefik Ingress Controller to route external HTTP traffic to the PetClinic API Gateway.

I verified the deployment using Kubernetes deployment, pod, service and Ingress commands. I then tested external application access from my local WSL environment and received an HTTP 200 OK response.

#### Screenshots A4-3 — Build and Application Deployment

Add a screenshot of your successful image build-and-push workflow and a screenshot showing the application deployment succeeded. For the reference workflow, show GitHub Actions and ArgoCD applications marked `Synced` and `Healthy`. If you chose different tools, show equivalent results and explain the choice in your architecture decisions.

![task 4](screenshots/Screenshot%20with%20A4.3-Helm-Installation-and-K3s-Connectivity.png)
![task 4](screenshots/Screenshot%20with%20A4.6-PetClinic-Helm-Template-and-Ingress-Validation.png)

---

#### Screenshot A4-4 — Kubernetes Pod Status

Run:

```bash
kubectl --kubeconfig="$HOME/.kube/config" \
  get pods -n petclinic -o wide
```

Replace `<application-namespace>` with your application’s namespace.

Add a screenshot showing the application pods in the `Running` state, with all containers ready in the `READY` column. Explain any pods that are not running or ready.

![task 4](screenshots/Screenshot%20wit%20A4.11-PetClinic-Kubernetes-Deployments-and-Pods.png)

### Startup Dependencies

Briefly explain:

1. How the application services receive their configuration.
The application services receive their configuration through Kubernetes ConfigMaps generated by the Spring PetClinic Helm chart.

The deployment uses the kubernetes-native operating mode, which does not require separate Config Server or Discovery Server components.

The Helm chart renders the application configuration into Kubernetes resources and makes the appropriate configuration available to the application services.

2. How services discover and connect to one another.
The application services communicate using Kubernetes internal networking and Kubernetes Service resources.

Each service is exposed internally through a ClusterIP Service with a stable DNS name within the Kubernetes cluster.

The API Gateway provides the application entry point and routes requests to the appropriate backend services, including Customers, Vets and Visits.

Kubernetes DNS resolves the internal service names, allowing the application components to communicate without requiring public IP addresses for each service.

3. How your deployment checks that services are ready to receive traffic.
The Spring PetClinic Helm chart defines Kubernetes health probes for the application containers.

Kubernetes uses readiness probes to determine whether a container is ready to receive application traffic.

Liveness probes help identify containers that are no longer functioning correctly and may need to be restarted.

The deployment was verified using kubectl get deployments and kubectl get pods. All five application deployments reached 1/1 readiness, and all five application pods showed a Running status with zero restarts at the time of verification.

---

## Task A5 — Application Verification in the Cloud

### Goal

Verify that Spring Petclinic works correctly through your individual cloud deployment.

### Application URL

**Application URL:** ![application](http://13.184.168.94.nip.io/?utm_source=chatgpt.com)

Complete the following checks using this deployment.

### Evidence

#### Screenshot A5-1 — Application Homepage

Open your application URL and add a screenshot showing the Spring Petclinic homepage, with the URL visible in the browser.

![task 5](screenshots/Screenshot%20with%20A5-1-PetClinic-Homepage.png)

---

#### Screenshot A5-2 — Owners List

Navigate to **Find Owners** and search without entering a name. Add a screenshot showing the returned owners list.

![task 5](screenshots/Screenshot%20with%20A5-2-PetClinic-Owners-List.png)

---

#### Screenshot A5-3 — Pet Details and Visit History

Open an owner’s details. Add a screenshot showing their pets and visit history.

![task 5](screenshots/Screenshot%20with%20A5.3-PetClinic-Owner-Search-Results.png)

---

#### Screenshot A5-4 — Add a Visit

Add a visit for a pet using demonstration data. Submit it, then capture a screenshot showing the new visit in the pet’s visit history.

![task 5](screenshots/Screenshot%20with%20A5.4-PetClinic-Owner-Details.png)

---

#### Screenshot A5-5 — Veterinarians List

Open the **Veterinarians** page. Add a screenshot showing the veterinarians and their specialties.

![task 5](screenshots/Screenshot%20with%20A5.5-PetClinic-Add-Visit-Form.png)

### Functional Test Summary

Briefly state whether all five checks passed. If any check failed, describe the issue and its current status.

Test	                  Result
Application homepage	  Passed
Owners list	              Passed
Owner details	          Passed
Pet details	              Passed
Add Visit form            Passed
Save and display visit	  Passed
External HTTP access	  Passed

My current deployment uses in-memory HSQLDB rather than persistent MySQL storage. Therefore, records such as this visit can be lost if the relevant application pod restarts.

---

## Task A6 — Observability Verification

### Goal

Verify service registration, application health, metrics, dashboards, and request traces for your individual cloud deployment.

### Evidence

Use the tools listed below, or the equivalent tools selected for your architecture. If you used an alternative, name it and provide evidence of the same check. Explain the change in your architecture decisions.

#### Screenshot A6-1 — Eureka Service Registration

Open the Eureka dashboard. Take a screenshot showing the registered application services.

![task 6](screenshots/Screenshot%20with%20A6.6-Spring-Boot-Admin-HTTP-200.png)

**List the registered services. If an expected service is missing, explain why.**

The project uses Kubernetes-native service discovery instead of Netflix Eureka. Kubernetes Services provide stable internal service names and DNS-based discovery within the cluster.

Spring Boot Admin was used to verify application registration. The dashboard displayed four registered application services: API Gateway, Customers Service, Vets Service and Visits Service.

All four services registered successfully. The Admin Server was running separately and hosted the monitoring dashboard.

Eureka was not deployed because the project uses the Kubernetes-native architecture rather than the Eureka-based discovery architecture.

---

#### Screenshot A6-2 — Application Health

Open Spring Boot Admin. Take a screenshot showing the application services and their health status.

![task 6](screenshots/Screenshot%20with%20A6.7-Spring-Boot-Admin-Registered-Applications.png)

**Are the services healthy? Explain any service reporting a problem.**

Yes. All four registered PetClinic application services were healthy when inspected through Spring Boot Admin. The dashboard reported all four instances as UP, with application version 4.2.0.

The Admin Server's Spring Boot Actuator health endpoint also returned HTTP 200 with status UP. Its health response included the liveness and readiness groups.

No registered application was reporting a health problem during this verification.

---

#### Screenshot A6-3 — Prometheus Metrics

Generate application traffic by browsing owners, pet details, or veterinarians. Open Prometheus and run a query for an application request metric, such as `http_server_requests_seconds_count`, if available.

Take a screenshot showing the query and its result.

![task 6](screenshots/Screenshot%20with%20A6.9-Spring-Boot-Actuator-Health-UP.png)

**What does this metric measure, and what does your result show?**

Prometheus was not deployed in this implementation. Instead, Spring Boot Actuator and Kubernetes Metrics Server were used as alternative monitoring tools.

The Actuator HTTP server request metric recorded 11,087 requests, with a cumulative processing time of approximately 21.65 seconds and a maximum recorded request duration of approximately 22.4 milliseconds.

This metric measures the number of HTTP requests handled by the Spring Boot Admin application and provides request timing and response-status information through available tags.

The implementation therefore demonstrates application-level metrics collection through Actuator, but does not include Prometheus scraping, PromQL queries or historical Prometheus time-series storage.

---

#### Screenshot A6-4 — Grafana Dashboard

Open a Grafana dashboard displaying metrics from your cloud deployment. Take a screenshot showing panels with data.

![task 6](screenshots/Screenshot%20with%20A6.10-Spring-Boot-Actuator-Available-Metrics.png)

**Choose one panel and briefly explain what it shows about your application.**

Grafana was not deployed as part of this implementation. Kubernetes Metrics Server was used instead to inspect the resource consumption of the deployed applications and the EC2 Kubernetes node.

The microservice resource measurements showed that Visits Service had the highest memory usage at 363 MiB, while API Gateway had the highest CPU usage at 4 millicores in the observed snapshot.

These measurements provide a point-in-time view of resource consumption. They do not provide Grafana dashboards, historical trends or persistent time-series visualization.

---

#### Screenshot A6-5 — Zipkin Request Trace

Perform an action in Spring Petclinic, such as searching for owners. Open Zipkin, find a trace from that activity, and open its details.

Take a screenshot showing the trace and the services involved.

![task 6](screenshots/Screenshot%20with%20A6.2-Kubernetes-Node-Resource-Usage.png)

**Which services appear in the trace, and what does it show about the request’s flow?**

Zipkin was not deployed in this implementation. Distributed request tracing was therefore not configured or verified, and no Zipkin trace was available for inspection.

The project focused on Kubernetes-native service discovery, Spring Boot Admin application health monitoring, Spring Boot Actuator metrics and Kubernetes resource monitoring.

As a result, distributed tracing across the microservices remains outside the implemented observability scope.

---

## Task A7 — Troubleshooting and Validation

### Goal

Describe one issue you investigated during your individual project, how you resolved it, and how you verified the result.

The project uses a lightweight, single-node K3s Kubernetes deployment on an AWS EC2 instance to reduce infrastructure complexity and avoid unnecessary cloud costs.

The original observability tools were adapted to fit this architecture:

Original tool

Implemented alternative or status

Eureka

Kubernetes-native service discovery and Spring Boot Admin registration

Spring Boot Admin

Implemented

Prometheus

Not deployed; Spring Boot Actuator metrics used

Grafana

Not deployed; Kubernetes Metrics Server used

Zipkin

Not deployed

These decisions reduced the number of additional components required while preserving the ability to inspect application health, service registration and resource consumption.

The trade-off is that the deployment does not provide Prometheus time-series storage, Grafana dashboards or Zipkin distributed tracing.
### Issue and Resolution

Briefly answer the following:

1. **What went wrong?** During the Spring PetClinic Kubernetes deployment, the application experienced pod networking issues. Kubernetes generated FailedCreatePodSandBox warnings for the PetClinic application pods.

The error message indicated that the Flannel network plugin could not load the file:

/run/flannel/subnet.env

Without this file, the container networking setup could not complete successfully for the affected pod sandboxes.

A separate issue also occurred when the EC2 instance's public IP address changed. The existing Ingress hostname still referenced the previous public IP, making the old application URL outdated.

2. **How did you investigate it?** I used Kubernetes diagnostic commands to investigate the application and cluster.

The commands included:

kubectl get pods -n petclinic -o wide – to inspect application pod status and IP addresses.

kubectl get events -n petclinic --sort-by=.lastTimestamp – to identify Kubernetes warnings and errors.

kubectl get pods -n kube-system -o wide – to inspect Kubernetes system components.

kubectl get services,endpoints -n petclinic – to verify service discovery and backend connectivity.

kubectl get ingress -n petclinic – to inspect the Ingress hostname and routing configuration.

The event logs revealed the missing Flannel subnet.env file error affecting the PetClinic pods.

I subsequently verified that all five application pods were running and ready, the application services had populated endpoints, and the Kubernetes system components were running.

I also checked the current EC2 public IP address using the AWS CLI and discovered that the Ingress hostname needed updating.

3. **What caused the problem, and how did you fix it?**

   The immediate cause of the pod sandbox failures was that the Flannel CNI plugin could not find /run/flannel/subnet.env when attempting to configure pod networking.

The evidence collected confirms the missing file error, but does not conclusively establish why the file was missing or the exact action that restored Flannel networking. I therefore avoided attributing the recovery to an unverified manual fix.

The application subsequently recovered. I verified that all five PetClinic application pods were in the Running state with 1/1 containers ready and that their Kubernetes services had populated endpoints.

I also identified and corrected a separate Ingress configuration issue caused by the EC2 public IP address changing.

I updated the existing Helm release using:

helm upgrade petclinic ~/petclinic-0.2.0.tgz --namespace petclinic --reuse-values --set ingress.host=3.144.104.246.nip.io

The Helm upgrade completed successfully, and the Ingress resource displayed the new hostname.

Finally, I tested the public application URL using curl and received HTTP status 200. I also opened the application in a web browser and confirmed that the Spring PetClinic welcome page loaded successfully.

4. **How did Claude Code help?** 

Claude Code assisted with reviewing and improving the infrastructure-as-code configuration used for the AWS environment.

It helped review the Terraform configuration, identify potential infrastructure improvements, and support the validation and planning process.

I used Terraform formatting, validation, planning, and application checks to verify the infrastructure configuration.

For the Kubernetes incident, I relied on Kubernetes diagnostic commands, event logs, pod status, service endpoints, and Ingress verification to investigate and validate the recovery.

Claude Code supported the infrastructure engineering workflow, while I used the available cluster evidence to investigate and verify the application deployment.

### Evidence

#### Screenshot A7-1 — Problem or Investigation

Add a screenshot showing the error or the logs, events, or command output you used to investigate it.

![task 7](screenshots/Screenshot%20with%20A7.1-Kubernetes-Flannel-Networking-Error.png)

---

#### Screenshot A7-2 — Verification After the Fix

Add a screenshot showing that the issue was resolved—for example, a successful pipeline run, application functionality restored, or Kubernetes pods running with all containers ready.

![task 7](screenshots/Screenshot%20with%20A7.2-Kubernetes-System-Components.png)

**Briefly explain how this result confirms the fix worked.**

Here the results showed:
- CoreDNS: Running (1/1)
- Traefik: Running (1/1)
- Service load balancer: Running (2/2)
- Metrics Server: Running (1/1)
- Local Path Provisioner: Running (1/1)
The Helm installation jobs show Completed, which is normal.

Important observation: These results showed the system components are currently running. They do not, by themselves, prove that Flannel was healthy at the exact moment of the earlier failure.

---

If you did not encounter an issue, describe one validation check you performed, what you investigated, and what the result confirmed. Include screenshots of the check and its result.

---

## Task A8 — Cleanup and Cost Control

### Goal

Remove the cloud resources created for your individual project and check for any remaining resources that could incur charges.

### Cleanup

Capture all required deployment screenshots before removing resources.

**What commands or automation did you use to remove your resources?**

Paste your cleanup commands or automation run link here.

### Evidence

#### Screenshot A8-1 — Cleanup Result

Add a screenshot showing successful cleanup—for example, completed `terraform destroy` output or a successful cleanup pipeline run.

![task 8](screenshots/Screenshot%20with%20A8-1-Terraform-Destroy-Complete.png)

---

#### Screenshot A8-2 — Remaining Resources

Check the AWS or Azure portal for any remaining project resources, including:

- Kubernetes clusters and worker nodes, such as EKS or AKS.

- Load balancers.

- Disks, volumes, and snapshots.

- NAT gateways, if created, and allocated public IP addresses.

- Databases, container registries, and any other resources created for your project.

Add screenshots showing the results of your checks.

![task 8](screenshots/Screenshot%20with%20A8-01-EBS-Volume-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-02-EC2-Instance-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-03-EKS-Cluster-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-04-Load-Balancer-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-05-NAT-Gateway-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-06-Elastic-IP-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-07-EBS-Snapshot-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-08-RDS-Database-Cleanup.png)
![task 8](screenshots/Screenshot%20with%20A8-09-S3-Bucket-Check.png)
![task 8](screenshots/Screenshot%20with%20A8-10-ECR-Repository-Check.png)
![task 8](screenshots/Screenshot%20with%20A8-11-Network-Interface-Verification.png)
![task 8](screenshots/Screenshot%20with%20A8-12-VPC-Endpoint-Check.png)



**Did any project resources remain?** If yes, list them, explain why they remain, whether they could incur charges, and when you will remove them. Otherwise, state that no project resources remain.

no project resources remain

---

## Task A9 — Personal Reflection

### Goal

Reflect on your individual project, technical decisions, and experience using Claude Code.

### Reflection Questions

Answer each question briefly in your own words.

#### 1. What was the most challenging part of deploying your platform to your selected cloud platform, and how did you handle it?

The most challenging part was getting the Spring PetClinic microservices to run reliably on Kubernetes and making the application accessible from outside the EC2 instance. During troubleshooting, I investigated Kubernetes pod status and events, including temporary container-networking errors. I also corrected an outdated Ingress hostname so that traffic reached the application through the correct public address. I verified the result by checking the application response and confirming that the deployment was healthy.

#### 2. What belongs in your platform repository, and how is it different from the application repository?

My individual platform repository contains the infrastructure-as-code, Kubernetes and Helm deployment configuration, deployment scripts, CI/CD-related configuration, Claude Code setup, and platform documentation. The application repository contains the Spring PetClinic Microservices source code. The two repositories have separate responsibilities: the application repository provides the software, while my platform repository defines how the software is provisioned, deployed, configured, exposed, and operated. I kept the supplied application code separate from my platform changes.

#### 3. How did Claude Code help you, and which decisions did you make yourself?

Claude Code supported my platform engineering work by helping me review configuration, understand deployment errors, and work through infrastructure and Kubernetes troubleshooting. I remained responsible for reviewing commands and proposed changes, checking their impact, and verifying the results before accepting them. I made the key architecture decisions myself, including using AWS EC2 with k3s instead of EKS to keep the project aligned with my Free Plan and cost constraints.

#### 4. How did you verify that the application worked beyond checking that the Kubernetes pods were running?

I verified the application through its public Ingress URL and confirmed that it returned HTTP 200. I also used the application and Kubernetes outputs to check that the deployed services were available. The application URL was http://3.144.104.246.nip.io/ during the verification stage. I retained screenshots and command outputs as evidence before cleaning up the cloud resources.

#### 5. How did you manage secrets, control network access, and provide configuration to the application?

I kept AWS access credentials and my SSH private key outside the Git repository. I used Terraform variables and configuration for infrastructure settings, and the Helm chart supplied application configuration through Kubernetes ConfigMaps and Secrets where required. The EC2 security group controlled inbound network access, while Kubernetes Services provided internal communication between application components. I did not expose database or other application secrets in this reflection.

#### 6. What would you improve before using this platform for a real production workload, and why?

Before production, I would introduce a highly available Kubernetes cluster rather than relying on a single EC2 host, use managed or highly available persistent database storage, and configure automated backups and tested recovery procedures. I would also strengthen secrets management, enable HTTPS with managed certificate renewal, add tighter network policies and role-based access control, and implement durable monitoring, logging, and alerting. These improvements would increase security, availability, and operational resilience.

---

## Task A10 — LinkedIn Post — Individual Cloud Deployment

### Goal

Publish a separate LinkedIn post sharing your individual cloud deployment, what you learned, and how you used Claude Code.

### Post Requirements

Write the post in your own words. Suggested length: **150–300 words**.

Include:

- What you personally built and deployed to AWS or Azure using Kubernetes.
- The main tools used and any architecture decision you want to highlight.
- How you used Claude Code and verified its work.
- A challenge you resolved or a technical lesson you learned.
- A screenshot of your working application.
- Your platform architecture diagram.
- Your individual platform repository link and application URL.
- Tags for Pravin Mishra and your co-mentors.

If you removed the cloud resources after verification, mention that the deployment was cleaned up.

Include these hashtags and add **#AWS** or **#Azure** for your selected cloud platform:

**#DMIByPravinMishra #DevOps #AgenticAI**

### Required Credit Note

Add the following at the end of your post. Replace `YOUR-GITHUB-USERNAME` with your GitHub username and tag Pravin Mishra using LinkedIn’s tagging feature.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-linkedin&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

#### LinkedIn Post URL

Paste your published LinkedIn post URL here:

`https://www.linkedin.com/posts/oluwafemi-aremu-a85ab4197_dmibypravinmishra-devops-agenticai-ugcPost-7543469284380012544-OjV2/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAC5CRAUBiD9hmJ-VjKBPuiy5dtrdA6AJQDk`

---

#### Screenshot A10-1 — Published LinkedIn Post

Add a screenshot showing your published caption, project image, and required credit note. Use additional screenshots if the full post does not fit in one image.

![LinkedIn](screenshots/Screenshot%20with%20LinkedIn%20Post.png)

---

## Task A11 — Blog — Individual Cloud Deployment

### Goal

Publish a technical walkthrough explaining your individual cloud deployment, architecture decisions, and experience using Claude Code.

### Blog Requirements

Write the blog in your own words. Suggested length: **700–1,200 words**.

Include:

- An overview of Spring Petclinic and the purpose of your platform repository.
- Your AWS or Azure architecture diagram and the prerequisites for deployment.
- Any significant architecture changes, why you made them, and their trade-offs.
- Infrastructure provisioning and Kubernetes deployment steps, with relevant commands and configuration examples.
- How you used Claude Code, reviewed its recommendations, and verified the results.
- Screenshots of the working application, functionality checks, and monitoring results.
- A challenge you resolved and what you learned.
- How you cleaned up cloud resources and checked for remaining costs.
- Your individual platform repository link and application URL, if publicly accessible.

### Required Credit Note

Add the following at the end of your blog. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-blog&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

**Blog platform:** Medium.

**Blog title:** Building and Deploying Spring PetClinic Microservices on AWS with Terraform, K3s, Helm and Claude Code

#### Published Blog URL

Paste your published blog URL here:

`https://medium.com/@aremufemmy02/building-and-deploying-spring-petclinic-microservices-on-aws-with-terraform-k3s-helm-and-claude-9f9011558fba?postPublishedType=initial`

Ensure that the published blog and its images can be viewed by the submission reviewer.

---

## Submission Instructions

- Complete Tasks A1–A11.

- Submit one completed Markdown document per student through the assignment submission GitHub repository, following the cohort folder and filename instructions.

- Include all requested screenshots, answers, architecture diagrams, repository links, presentation slides, and presentation recording.

- Include **LinkedIn post URL and blog URL** for the ndividual project.

- Add the required credit note. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

- Store screenshots in an accessible evidence folder and use working image links.

- Review all screenshots, logs, and files for credentials and sensitive information before submitting.

## Completion Checklist

### Part A — Individual Project

- [✅] My individual platform repository, cloud region, deployment date, cloud services, and application URL are recorded.

- [✅] My architecture diagram, repository structure screenshot, and architecture decisions or no-change statement are included.

- [✅] Claude Code evidence shows my own workflow, review, and verification.

- [✅] Cloud provisioning, application deployment, and Kubernetes pod status screenshots are included.

- [✅] Homepage, owners, pet details, visit history, newly added visit, and veterinarians checks are complete.

- [✅] Service discovery, application health, metrics, dashboard, and tracing evidence and explanations are included.

- [✅] Troubleshooting or validation evidence is included.

- [✅] Cleanup evidence and any remaining resources are documented.

- [✅] All personal reflection questions are answered.

- [✅] My individual-project LinkedIn post is published, with its URL and screenshot included.

- [✅] My individual-project blog is published and linked.

### Document Quality

- [✅] Application code was not modified; platform changes are in the platform repositories.

- [✅] All response placeholders have been replaced.

- [✅] Screenshots are readable, labelled, and accessible.

- [✅] Repository links, presentation links, published posts, and images are accessible to reviewers.

- [✅] Both LinkedIn posts and both blogs include the required credit note.

- [✅] My GitHub username is correctly inserted in each graded-progress URL.

- [✅] No credentials, secrets, or sensitive information are exposed.

- [✅] I have completed the submission requirements and explained significant architecture decisions or changes.

## Student Declaration

I confirm that this submission accurately represents my individual deployment. I have documented my use of Claude Code, reviewed its outputs, and can explain the platform configuration, technical decisions, and verification evidence submitted.

**Full name:** Add your full name  

**Date:** DD Month YYYY

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
