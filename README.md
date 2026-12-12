# Awesome-Containerized-Application-Server

## Top Containerized Application Server Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Jakarta EE Runtimes, Kubernetes-Native Platforms & Self-Hosted Application Servers*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Containerized Application Servers**. These tools help teams run enterprise Java workloads and modern applications on Kubernetes—covering everything from lightweight servlet containers and full Jakarta EE runtimes to managed Kubernetes platforms and hardened distributions that provide the orchestration layer beneath.

**Examples** include Red Hat OpenShift, WildFly, Open Liberty, Payara, Apache Tomcat, Rancher (K3s/RKE2), and upstream Kubernetes (the category leaders).

**Open-source emphasis**: This section highlights every major active project for self-hosted application runtimes, open-source Kubernetes distributions, and community-driven container platforms—ideal for organizations seeking to avoid per-core commercial licensing and vendor lock-in while maintaining control over their deployment architecture. The open-source landscape is genuinely mature: **Apache Tomcat** holds 66% market share as the lightweight servlet container of choice , **WildFly** provides full Jakarta EE 10 support with fast container startup , and **K3s** delivers certified Kubernetes in under 512 MB of RAM for edge and CI workloads .

Contributions welcome! Open an PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-products)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon EKS](https://aws.amazon.com/eks/)** | Managed Kubernetes on AWS with serverless container deployment via Fargate and EKS Auto Mode, plus a 99.95% control-plane SLA. | $0.10/cluster/hour (~$73/mo) for standard support; $0.60/cluster/hour for extended support (+ EC2/Fargate compute). | No free-forever tier; $0.10/hr control-plane fee applies immediately (promotional/startup AWS credits can offset costs). | Amazon: $716.9B (FY 2025) |
| **[Google GKE](https://cloud.google.com/kubernetes-engine)** | Managed Kubernetes on Google Cloud with Standard and Autopilot modes and hybrid management-plane support. | $0.10/cluster/hour (~$74.40/mo) management fee (+ Compute Engine VMs or Autopilot pod resources). | Free-forever tier: $74.40/month credit per billing account (covers 1 zonal Standard or Autopilot cluster control plane; compute/storage billed separately). | Alphabet (Google): $402.8B (FY 2025) |
| **[Azure AKS](https://azure.microsoft.com/en-us/products/kubernetes-service)** | Managed Kubernetes on Azure for Azure-native organizations, offering Standard (99.95% AZ SLA) and Premium tiers. | $0.10/cluster/hour (~$73/mo) for Standard tier; $0.60/cluster/hour for Premium tier (+ VM/storage costs). | Free-forever tier: $0.00/cluster/hour control plane (no financially backed SLA; recommended <10 nodes, ~1,000-node ceiling; underlying VMs billed separately). | Microsoft: $331.8B (FY 2026) |
| **[VMware Tanzu](https://tanzu.vmware.com/)** | Enterprise Kubernetes platform with application modernization tooling, bundled under Broadcom's VMware Cloud Foundation / core-based licensing. | ~$995/feature/year starting commercial tier (scales by core count and feature tier). | No permanent free tier; 7-day free trial on cloud marketplaces (e.g., AWS Marketplace) or 90-day non-production evaluation via Broadcom portal. | Broadcom (VMware): $106.53B (FY 2026) |
| **[Red Hat OpenShift](https://www.redhat.com/en/technologies/cloud-computing/openshift)** | Commercially integrated Kubernetes application platform bundling CRI-O, RHEL CoreOS, GitOps, and observability (ROSA/ARO/self-managed). | ~$0.171/hour per 4 worker vCPUs on ROSA/ARO (+ cloud infra), or ~€2,600+/core-pair/year for self-managed subscriptions. | 60-day free trial for self-managed/dedicated OpenShift (bring your own infra); free-forever Developer Sandbox with minimal preconfigured resources. | IBM (Red Hat): $67.5B (FY 2025) |
| **[Platform9](https://platform9.com/)** | Managed Kubernetes and open-source cloud platform for teams wanting managed Kubernetes without self-hosting overhead. | $160/node/month on Growth tier (historically <$500/mo minimum; up to 50 nodes / 2,000 vCPUs, 99.9% SLA). | Free-forever "Freedom" tier: $0/month for up to 20 nodes and 800 vCPUs (community/self-service support). | Platform9: ~$14.5M–$20.5M est. (~$104M valuation) |

## Open-Source GitHub Projects

- **[Apache Tomcat](https://github.com/apache/tomcat)**  
  **The most widely deployed open-source servlet container with 66% market share.** **Apache 2.0 licensed**—no per-core, per-user, or per-processor fees [citation:7]. **Implements Jakarta Servlet, JSP, and Expression Language**—a subset of Jakarta EE, not the full platform [citation:7]. **Default embedded server for Spring Boot** [citation:5]. **Lightweight, fast, and easy to deploy**—ideal for containerized microservices [citation:7]. **Trade-off**: does not natively support EJB, JMS, JTA, or JCA—applications needing full Jakarta EE must add and manage those dependencies [citation:7]. **Best for teams building modern Spring-based applications or microservices** where the full Jakarta EE feature set is unnecessary [citation:7].

- **[WildFly](https://github.com/wildfly/wildfly)**  
  **The most container-optimized full Jakarta EE application server.** **Red Hat's open community project** behind JBoss Enterprise Application Platform [citation:11]. **Supports Jakarta EE 10 Full Profile**—EJB, JMS, JCA, CDI, JPA, and more [citation:5]. **Modular architecture loads only the parts your app needs**—keeping memory use low and boot times fast [citation:11]. **Second most widely deployed open-source WAS at 14% market share** [citation:5]. **Best for teams needing full Jakarta EE capabilities in containers** without the overhead of a monolithic application server [citation:11].

- **[Open Liberty](https://github.com/OpenLiberty/open-liberty)**  
  **IBM's cloud-native Jakarta EE runtime with excellent Kubernetes fit.** **Supports Jakarta EE 10 Full and Web Profiles** [citation:5]. **~5% market share** [citation:5]. **Commercial support via IBM WebSphere Liberty** for enterprises requiring SLAs [citation:5]. **Best for teams wanting a full-featured Jakarta EE runtime** with IBM backing and container-optimized startup.

- **[Payara](https://github.com/payara/Payara)**  
  **Cloud-native Jakarta EE runtime with MicroProfile focus.** **Payara Micro** is a lightweight, container-optimized runtime designed for MicroProfile applications with rapid startup and low configuration overhead [citation:9]. **Payara Server Full** provides complete Jakarta EE capabilities for legacy workload migration [citation:9]. **Best for teams wanting a Jakarta EE runtime purpose-built for microservices and auto-scaling Kubernetes pods** [citation:9].

- **[K3s](https://github.com/k3s-io/k3s)**  
  **The lightweight Kubernetes distribution for edge, IoT, and CI/CD.** **CNCF-certified**, **~50 MB binary**, **minimum 512 MB RAM** [citation:12]. **Single-command installation** with embedded etcd for native HA [citation:12]. **SUSE/Rancher-backed**—the most commercially supported lightweight distribution [citation:1]. **Best for edge computing, homelabs, and resource-constrained environments** where full Kubernetes overhead is prohibitive [citation:12].

- **[RKE2](https://github.com/rancher/rke2)**  
  **The hardened Kubernetes distribution for regulated datacenters.** **Free community stream** with Prime-only maintenance releases via SUSE Rancher Prime [citation:1]. **CIS hardening by default**—unlike kubeadm which requires manual configuration [citation:12]. **Minimum 4 GB RAM** [citation:12]. **Best for security-focused datacenter deployments** where compliance and hardening are non-negotiable [citation:1].

- **[Rancher](https://github.com/rancher/rancher)**  
  **The most flexible multi-cluster Kubernetes management platform.** **A Leader in Gartner's 2026 Container Management Magic Quadrant** [citation:6]. **Manages heterogeneous Kubernetes distributions**—K3s, RKE2, EKS, GKE, AKS—from a single control plane [citation:6]. **SUSE-backed with European ownership** for sovereign requirements [citation:6]. **Trade-off**: breadth of choice can lead to configuration sprawl without mature platform engineering [citation:6]. **Best for enterprises managing diverse Kubernetes estates** across on-premises, cloud, and edge [citation:6].

- **[OKD](https://github.com/openshift/okd)**  
  **The community-supported, free version of OpenShift.** **Open source and free** with native OpenShift primitives: Routes, SCCs, BuildConfigs, ImageStreams [citation:15]. **Compliance Operator available**; disconnected install documented for air-gap [citation:15]. **Trade-off**: no Red Hat support—community only; upgrades, CVE patching, and compliance evidence land on your team [citation:15]. **Best for teams wanting OpenShift's developer experience** without the subscription cost, accepting the support burden [citation:15].

### Additional Strong Open-Source Options

- **Talos Linux** (MPL-2.0) — **Immutable, API-managed Kubernetes OS** with no SSH and no shell. **Free under MPL-2.0**; Talos Enterprise Linux adds paid compliance and support [citation:1]. **Best for teams treating nodes as disposable** and wanting minimal attack surface [citation:1].
- **MicroK8s** (Canonical) — **Low-ops Kubernetes with built-in HA clustering** via Dqlite. **Minimum 540 MB RAM**, **~200 MB binary**, Snap installation [citation:12]. **Best for developer workstations and small appliances** needing built-in addons [citation:12].
- **kubeadm** — **The upstream Kubernetes bootstrap tool**. **Free, 2 GB minimum RAM**, manual installation [citation:12]. **Best for teams building their own platform** with full control and no vendor abstraction.

**Frameworks for building custom systems**: Choose **Apache Tomcat** for lightweight servlet workloads, **WildFly** or **Payara Micro** for full Jakarta EE in containers, and **K3s** or **RKE2** for the Kubernetes layer. Use **Rancher** to manage heterogeneous clusters from a single control plane.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Containerized application servers and Kubernetes platforms handle production workloads and credentials; enforce RBAC, network policies, and regular security patching. **A misconfigured application server or cluster is a common breach vector.**
- **Application server and Kubernetes platform are different layers.** **Tomcat is a servlet container, not a full Jakarta EE server**—it lacks EJB, JMS, JTA, and JCA [citation:7]. **WildFly and Payara provide full Jakarta EE** but require more memory and configuration [citation:5][citation:9]. **K3s is Kubernetes, not an application server**—it provides orchestration, not Java runtime [citation:12]. **OpenShift is a commercial platform** with no public list price; **OKD is the free community version** without Red Hat support [citation:1][citation:15]. **Rancher's breadth is also its complexity**—managing heterogeneous clusters requires mature platform engineering [citation:6]. Validate whether you need a Java runtime (Tomcat, WildFly), a Kubernetes layer (K3s, RKE2), or both before committing.

---

**Made for platform engineers, DevOps teams, and organizations building containerized application infrastructure.**  
Let's make containerized application servers more open, scalable, and operationally sustainable.
