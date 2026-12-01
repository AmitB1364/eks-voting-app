# Cats vs Dogs voting app, running on Amazon EKS

A five-service app deployed on a two-zone Kubernetes cluster in AWS Mumbai. I set up the cluster, IAM, load balancing and manifests by hand, then documented every failure and fix along the way.

- Amazon EKS
- Kubernetes
- IAM and OIDC
- Network Load Balancer
- Helm
- eksctl
- PostgreSQL
- Redis

**5**microservices

**2**Availability Zones

**2**public NLBs

**\~$6.50**per day to run

## Architecture

Public NLBs sit in the tagged public subnets and send traffic straight to pod IPs. Vote writes to Redis, the worker moves votes into Postgres, and the result app reads them back.

Kubernetes view of the same app. Dashed boxes are Deployments, which keep the desired number of pods running. Services give pods a stable address: orange ones are internet-facing NLBs (type LoadBalancer), teal ones are ClusterIP and reachable only inside the cluster. Vote and result run two replicas each. Redis, db and worker run one.

## What this project shows

The skills a platform or DevOps team uses every day, practised on a real cluster.

### Kubernetes on AWS

Managed node groups, add-ons, kubeconfig access, and workloads running in two zones.

### Cloud security basics

Least-privilege IAM roles, an OIDC provider, and IAM roles bound to Kubernetes service accounts.

### Networking and load balancing

Tagged subnets, security groups, and internet-facing NLBs with pod-IP targets.

### Debugging under pressure

Six real failures traced to root cause and fixed, listed below.

### Clear documentation

Every step has the exact command, a screenshot, and the failures I hit, so a teammate can repeat it.

### Cost awareness

A line-by-line daily cost estimate, with the NAT Gateway deliberately avoided.

## Problems I solved

Every one of these broke the build at some point. The root cause and fix are what I would want a teammate to write down.

## Build walkthrough

Eight steps from empty AWS account to a working public app. Open a step to see the commands and screenshots. Account IDs, resource IDs and endpoints are blurred. Click any image to enlarge it.

## Why the Service annotations matter

Annotations tell the AWS Load Balancer Controller how to build the load balancer. Labels select pods. Annotations configure infrastructure.

## Cost breakdown

Estimated for `ap-south-1` while the cluster is running: about **$6.50 a day**, or roughly $195 a month. Excludes data transfer and NLB capacity (LCU) charges.

## What I would change before production

This is a learning deployment. Here is the honest gap between it and a production setup.

- Move the Postgres credentials into Kubernetes Secrets, ideally backed by AWS Secrets Manager.
- Give Postgres a persistent EBS volume. Today it is a single replica with no storage, so data is lost if the pod restarts.
- Serve HTTPS with an ACM certificate behind an Ingress.
- Move nodes to private subnets with a NAT Gateway or VPC endpoints.
- Add resource requests and limits, then autoscale with the Metrics Server already installed.
- Automate deployment with a CI/CD pipeline instead of manual `kubectl create`.

Hands-on AWS EKS project. Screenshots are from the live cluster, with account and resource identifiers blurred.