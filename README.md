<div align="center">

![Awesome Containerized Application Server Banner](assets/banner.svg)

# 🚀 Awesome Containerized Application Server

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects for Containerized Application Servers, Jakarta EE Runtimes, and Kubernetes-Native Platforms**

<p>
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Containerized-Application-Server/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Containerized-Application-Server?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Containerized-Application-Server/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

*Focused on Jakarta EE Runtimes, Kubernetes-Native Platforms & Self-Hosted Application Servers*  
**Last updated: December 2026**

</div>

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Containerized Application Servers**. These tools help platform engineering and DevOps teams run enterprise Java workloads, microservices, and modern cloud-native applications on Kubernetes—covering everything from lightweight servlet containers and full Jakarta EE runtimes to managed Kubernetes platforms and hardened distributions.

**Examples** include **Amazon EKS**, **Google GKE**, **Azure AKS**, **Red Hat OpenShift**, **K3s**, **Rancher**, **Quarkus**, **Apache Tomcat**, **WildFly**, **Open Liberty**, and **Payara**.

**Open-source emphasis**: This section highlights major active projects for self-hosted application runtimes, open-source Kubernetes distributions, and community-driven container platforms—ideal for organizations seeking to avoid per-core commercial licensing and vendor lock-in while maintaining full control over their deployment architecture.

Contributions welcome! Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global application server market is valued at approximately **$29.1B–$30.6B in 2025** (projected to reach **$32.1B–$33.0B in 2026** at ~13–14% CAGR), while the dedicated Kubernetes and container orchestration software market adds another **$2.6B–$3.0B** (growing at >21% CAGR). Rather than being a winner-take-all market, the sector is **moderately fragmented**: hyperscalers (**AWS, Google, Microsoft**) dominate managed Kubernetes control planes, while enterprise vendors (**Broadcom/VMware, IBM/Red Hat**) and open-source runtimes (**Tomcat, WildFly, Quarkus, K3s**) compete across hybrid-cloud, edge, and Jakarta EE workloads.

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Amazon EKS](https://aws.amazon.com/eks/)** | Managed Kubernetes on AWS with serverless container deployment via Fargate and EKS Auto Mode, plus a 99.95% control-plane SLA. | $0.10/cluster/hour (~$73/mo) for standard support; $0.60/cluster/hour for extended support (+ EC2/Fargate compute). | No free-forever tier; $0.10/hr control-plane fee applies immediately (promotional/startup AWS credits can offset costs). | Amazon: $716.9B (FY 2025) |
| **[Google GKE](https://cloud.google.com/kubernetes-engine)** | Managed Kubernetes on Google Cloud with Standard and Autopilot modes and hybrid management-plane support. | $0.10/cluster/hour (~$74.40/mo) management fee (+ Compute Engine VMs or Autopilot pod resources). | Free-forever tier: $74.40/month credit per billing account (covers 1 zonal Standard or Autopilot cluster control plane; compute/storage billed separately). | Alphabet (Google): $402.8B (FY 2025) |
| **[Azure AKS](https://azure.microsoft.com/en-us/products/kubernetes-service)** | Managed Kubernetes on Azure for Azure-native organizations, offering Standard (99.95% AZ SLA) and Premium tiers. | $0.10/cluster/hour (~$73/mo) for Standard tier; $0.60/cluster/hour for Premium tier (+ VM/storage costs). | Free-forever tier: $0.00/cluster/hour control plane (no financially backed SLA; recommended <10 nodes, ~1,000-node ceiling; underlying VMs billed separately). | Microsoft: $331.8B (FY 2026) |
| **[VMware Tanzu](https://tanzu.vmware.com/)** | Enterprise Kubernetes platform with application modernization tooling, bundled under Broadcom's VMware Cloud Foundation / core-based licensing. | ~$995/feature/year starting commercial tier (scales by core count and feature tier). | No permanent free tier; 7-day free trial on cloud marketplaces (e.g., AWS Marketplace) or 90-day non-production evaluation via Broadcom portal. | Broadcom (VMware): $106.53B (FY 2026) |
| **[Red Hat OpenShift](https://www.redhat.com/en/technologies/cloud-computing/openshift)** | Commercially integrated Kubernetes application platform bundling CRI-O, RHEL CoreOS, GitOps, and observability (ROSA/ARO/self-managed). | ~$0.171/hour per 4 worker vCPUs on ROSA/ARO (+ cloud infra), or ~€2,600+/core-pair/year for self-managed subscriptions. | 60-day free trial for self-managed/dedicated OpenShift (bring your own infra); free-forever Developer Sandbox with minimal preconfigured resources. | IBM (Red Hat): $67.5B (FY 2025) |
| **[Platform9](https://platform9.com/)** | Managed Kubernetes and open-source cloud platform for teams wanting managed Kubernetes without self-hosting overhead. | $160/node/month on Growth tier (historically <$500/mo minimum; up to 50 nodes / 2,000 vCPUs, 99.9% SLA). | Free-forever "Freedom" tier: $0/month for up to 20 nodes and 800 vCPUs (community/self-service support). | Platform9: ~$14.5M–$20.5M est. (~$104M valuation) |

---

## 🔓 Open-Source GitHub Projects

Sorted by GitHub_Stars_Count (descending):

- **[K3s](https://github.com/k3s-io/k3s)** [![GitHub_Stars](https://img.shields.io/github/stars/k3s-io/k3s?style=social&color=white)](https://github.com/k3s-io/k3s/stargazers)  
  **The lightweight Kubernetes distribution for edge, IoT, and CI/CD.** CNCF-certified, ~50 MB binary, minimum 512 MB RAM, single-command installation with embedded etcd for native HA, and SUSE/Rancher backing.

- **[Rancher](https://github.com/rancher/rancher)** [![GitHub_Stars](https://img.shields.io/github/stars/rancher/rancher?style=social&color=white)](https://github.com/rancher/rancher/stargazers)  
  **The most flexible multi-cluster Kubernetes management platform.** Manages heterogeneous Kubernetes distributions (K3s, RKE2, EKS, GKE, AKS) from a single control plane across on-premises, cloud, and edge.

- **[Quarkus](https://github.com/quarkusio/quarkus)** [![GitHub_Stars](https://img.shields.io/github/stars/quarkusio/quarkus?style=social&color=white)](https://github.com/quarkusio/quarkus/stargazers)  
  **Kubernetes-native Java stack tailored for GraalVM and OpenJDK HotSpot.** Delivers ultra-fast boot times and low memory footprint for containerized microservices and serverless Java workloads.

- **[Apache Tomcat](https://github.com/apache/tomcat)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/tomcat?style=social&color=white)](https://github.com/apache/tomcat/stargazers)  
  **The most widely deployed open-source servlet container (Apache 2.0 licensed).** Implements Jakarta Servlet, JSP, and Expression Language, and serves as the default embedded server for Spring Boot.

- **[Eclipse Jetty](https://github.com/jetty/jetty.project)** [![GitHub_Stars](https://img.shields.io/github/stars/jetty/jetty.project?style=social&color=white)](https://github.com/jetty/jetty.project/stargazers)  
  **Lightweight, embeddable HTTP server and Jakarta Servlet container.** Widely used in containerized microservices, high-concurrency async workloads, and embedded Java applications.

- **[WildFly](https://github.com/wildfly/wildfly)** [![GitHub_Stars](https://img.shields.io/github/stars/wildfly/wildfly?style=social&color=white)](https://github.com/wildfly/wildfly/stargazers)  
  **Container-optimized full Jakarta EE application server.** Red Hat's open community project behind JBoss EAP with modular classloading, fast boot times, and full Jakarta EE 10 support.

- **[RKE2](https://github.com/rancher/rke2)** [![GitHub_Stars](https://img.shields.io/github/stars/rancher/rke2?style=social&color=white)](https://github.com/rancher/rke2/stargazers)  
  **Hardened Kubernetes distribution for regulated datacenters.** Provides CIS hardening by default, FIPS 140-2 compliance options, and seamless integration with Rancher.

- **[OKD](https://github.com/openshift/okd)** [![GitHub_Stars](https://img.shields.io/github/stars/openshift/okd?style=social&color=white)](https://github.com/openshift/okd/stargazers)  
  **The community-supported, free distribution of OpenShift.** Includes native OpenShift primitives (Routes, SCCs, BuildConfigs, ImageStreams) without commercial subscription fees.

- **[Open Liberty](https://github.com/OpenLiberty/open-liberty)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenLiberty/open-liberty?style=social&color=white)](https://github.com/OpenLiberty/open-liberty/stargazers)  
  **IBM's cloud-native Jakarta EE and MicroProfile runtime.** Features composable features, fast container startup, and optional commercial support via IBM WebSphere Liberty.

- **[Payara](https://github.com/payara/Payara)** [![GitHub_Stars](https://img.shields.io/github/stars/payara/Payara?style=social&color=white)](https://github.com/payara/Payara/stargazers)  
  **Cloud-native Jakarta EE runtime with MicroProfile focus.** Offers Payara Micro for lightweight containerized microservices and Payara Server Full for enterprise workloads.

- **[Eclipse GlassFish](https://github.com/eclipse-ee4j/glassfish)** [![GitHub_Stars](https://img.shields.io/github/stars/eclipse-ee4j/glassfish?style=social&color=white)](https://github.com/eclipse-ee4j/glassfish/stargazers)  
  **The reference-compatible open-source Jakarta EE application server.** Provides full Jakarta EE platform compliance for enterprise Java deployments.

### 🧩 Additional Open-Source Infrastructure Options

- **Talos Linux** (MPL-2.0) — Immutable, API-managed Kubernetes OS with no SSH and no shell, minimizing attack surface for containerized nodes.
- **MicroK8s** (Canonical) — Low-ops Kubernetes with built-in HA clustering via Dqlite (~200 MB binary, 540 MB minimum RAM).
- **kubeadm** — The upstream Kubernetes bootstrap tool for teams building custom platforms with full control.

**Architecture guidance**: Choose **Apache Tomcat**, **Eclipse Jetty**, or **Quarkus** for lightweight servlet/microservice workloads; **WildFly**, **Open Liberty**, **Payara Micro**, or **GlassFish** for full Jakarta EE in containers; and **K3s**, **RKE2**, or **OKD** for the Kubernetes layer managed via **Rancher**.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add or edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Containerized application servers and Kubernetes platforms handle production workloads and credentials; enforce RBAC, network policies, and regular security patching.
- **Application server and Kubernetes platform are different layers.** Tomcat and Jetty are servlet containers, not full Jakarta EE servers. WildFly, Open Liberty, Payara, and GlassFish provide full Jakarta EE. K3s and RKE2 are Kubernetes distributions, not Java runtimes. Validate whether you need a Java runtime, a Kubernetes layer, or both before committing.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Containerized-Application-Server&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Containerized-Application-Server&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome-Containerized-Application-Server**! If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with fellow platform engineers and DevOps practitioners
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

---

**Made for platform engineers, DevOps teams, and organizations building containerized application infrastructure.**  
Let's make containerized application servers more open, scalable, and operationally sustainable.
