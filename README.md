# Shreyash Pralhad Lavhate

**Shreyash. I migrate, automate, and observe production.**

DevOps engineer at Tata Consultancy Services, Pune. I move infrastructure between tools, instrument it so it tells the truth, and keep the pipelines that deploy it boring and repeatable. Currently: Puppet→Chef migration, certificate monitoring via Telegraf, and AAA observability on Kubernetes.

[GitHub](https://github.com/shreyashlavhate) 

---

## 01 About. I make infrastructure legible.

I work at the layer where configuration management, observability, and CI/CD meet. At Tata Consultancy Services I've migrated configuration management from Puppet to Chef, built certificate-expiry monitoring through Telegraf, stood up AAA observability on Kubernetes, and wired deployment automation through Jenkins and AWS.

I care about the unglamorous parts: config that converges predictably, metrics that fire before a user notices, certs that never silently expire, and pipelines that fail loudly instead of quietly. My public repos are where I document the mechanics — the working labs behind the production work.

**Current focus:** Configuration management migration (Puppet→Chef), Telegraf-based certificate monitoring, AAA observability, Jenkins CI/CD, AWS, and Kubernetes.

---

## 02 Work. Selected work and repositories.

**Puppet → Chef migration** — *Configuration management.* Migrated infrastructure configuration from Puppet manifests to Chef cookbooks and recipes — attribute handling, resource convergence, and recipe structure carried across without drift. The work was as much about parity testing as it was about translation.

**Certificate monitoring with Telegraf** — *Observability / Metrics.* Built cert-expiry monitoring using the Telegraf `x509_cert` input plugin — scraping endpoints, extracting validity windows, and surfacing expiry as a metric so renewals happen before breakage, not after.

**AAA observability on Kubernetes** — *Observability / K8s.* Instrumented AAA (authentication, authorization, accounting) workloads running on Kubernetes — collecting logs and metrics from pods and wiring the view layer that makes system behaviour legible. Tracked in [`aaa-observability`](https://github.com/shreyashlavhate/aaa-observability).

**Jenkins CI/CD + AWS** — *Delivery.* Built and maintained Jenkins pipelines for build, test, and deploy, with AWS as the deployment target. Credential handling, build agents, and job configuration kept reproducible.

**javadocker** — *Containers / Java.* A fork and working lab for packaging Java applications into Docker images. Multi-stage builds, image slimming, and running the same artifact identically on my machine and in the pipeline.

**git_basics** — *Foundations / Git.* Working notes and exercises from the TCS DevOps Batch 14 programme — branching models, merge strategies, conflict resolution, and the Git habits that keep a team sane.

---

## 03 The loop. Migrate, instrument, automate, observe.

**Configure → Migrate → Instrument → Deploy → Observe → Break → Fix → Repeat.**

Every migration and every dashboard is a lap around that loop. A config change isn't done when it converges — it's done when the metric proves it, the cert hasn't expired, and the pipeline that shipped it can ship it again.

---

## 04 Toolkit. What I reach for.

**Configuration management:** Puppet, Chef
**Observability:** Telegraf, certificate monitoring (x509), metrics, logging, dashboards
**Orchestration:** Kubernetes, Docker
**CI/CD:** Jenkins, Git, GitHub Actions
**Cloud:** AWS
**Languages:** Java, Bash, HTML/CSS, JavaScript (learning)
**Systems:** Linux, Git workflows
**Learning next:** Terraform, advanced Kubernetes, Azure DevOps

---

## 05 Experience. Where I've worked.

**Tata Consultancy Services — Pune.** Migrated configuration management from Puppet to Chef, built Telegraf-based certificate monitoring, instrumented AAA observability on Kubernetes, and worked Jenkins + AWS deployment pipelines. Hands-on across the full config→deploy→observe chain.

**Open source & self-directed.** Forking, extending, and documenting tools — including `javadocker` (upstream: `amitopenwriteup/javadocker`) — to understand how production packaging really works.

---

## 06 Recognition. Progress, in public.

**Puppet → Chef migration** — delivered as production configuration-management work.
**Certificate monitoring via Telegraf** — built and instrumented for early expiry detection.
**AAA observability on Kubernetes** — instrumented and visualised in [`aaa-observability`](https://github.com/shreyashlavhate/aaa-observability).
**Building in public** — four public repositories covering Git, Docker/Java, observability, and repo experimentation.

---
## 07 Connect. Let's build something reliable.

[GitHub](https://github.com/shreyashlavhate) 

**Shreyash. Migrate. Instrument. Observe. Repeat.**

Open to conversations about configuration management, observability, CI/CD, Kubernetes, and AWS.
