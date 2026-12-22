## Hi, I'm Oussema

Final-year Cloud Engineering student at **ESPRIT** (Architecture IT & Cloud), Tunis, focused on **DevSecOps** and cloud-native infrastructure.

Before engineering school I spent nearly four years leading a field team and troubleshooting real systems; I now bring that mindset to pipelines and clusters.

**Available full-time from July 2027**, open to France, Germany and Ireland. CV: [English](https://oussemamsehli.github.io/cv.html) · [Français](https://oussemamsehli.github.io/cv-fr.html)

### What I work on

- **CI/CD security**: Trivy, Gitleaks and OWASP ZAP integrated into GitLab CI during my DevSecOps internship at Core-Edge (July to September 2026; that work lives on the company's private GitLab, not on this profile)
- **GitOps & Kubernetes**: ArgoCD, Kustomize, kubeadm and managed clusters
- **Infrastructure as Code & observability**: Terraform, Ansible, Prometheus, Grafana, Loki
- **Networking**: Cisco NetAcad CCNA coursework (Switching, Routing & Wireless Essentials), Aviatrix Multicloud Network Associate

- **Now**: preparing the CKA (target April 2027), with my labs in [cka-labs](https://github.com/Oussemamsehli/cka-labs)

### Projects

| Project | What it is | Stack |
|---|---|---|
| [Oussema AI](https://oussemamsehli.github.io/ask/) | AI assistant that answers recruiters from my CV only, hardened like a production service: per-IP rate limit, input caps, server-side prompt-leak filter, 37 evaluation questions (facts, refusals, prompt-injection attempts), Gitleaks and tests in CI ([code](https://github.com/Oussemamsehli/Oussemamsehli.github.io/tree/main/worker)) | Cloudflare Workers AI, JavaScript, GitHub Actions, Gitleaks |
| [The data center](https://oussemamsehli.github.io/play/) | My portfolio as a small game: walk between the racks, each one opens a part of my background. Includes "Break my pipeline": pick a commit and watch Gitleaks, Trivy and Checkov stop it | JavaScript, Canvas (no framework, no external assets) |
| [Status page](https://oussemamsehli.github.io/status/) | Live uptime of my portfolio, the game and the AI assistant, checked every 30 min with GitHub Actions (least-privilege token, retry before declaring an outage) | GitHub Actions, Node.js, JavaScript |
| [EnergySense](https://github.com/Oussemamsehli/energysense) | Real-time IoT energy monitoring with a GitOps pipeline (on Minikube) and a DevSecOps workflow: Gitleaks, Trivy gate on fixable HIGH/CRITICAL CVEs, Checkov; container images signed with Cosign (keyless) and shipped with a signed SBOM, non-root | Spring Boot, Angular, MQTT, PostgreSQL, Jenkins, ArgoCD, Kubernetes, Terraform, Trivy, Checkov, Cosign, Syft, Prometheus/Grafana |
| [TrustedWork Tunisia](https://github.com/Oussemamsehli/Trusted-Work-Tunisia) | Freelance platform: Spring Boot microservices on a hybrid OpenStack / Azure Kubernetes cluster | Spring Boot, Angular, Kubernetes (kubeadm), OpenStack, Ansible, GitHub Actions, SonarQube |
| [BadgeFlow](https://github.com/Oussemamsehli/ASE_project) | RFID visitor management system, built during my internship at ASE | Spring Boot, Angular Material, MySQL, JWT |
| [World Cup Predictor](https://github.com/Oussemamsehli/wc_deployment) | Machine learning model predicting World Cup match results, served through a Flask web app | Python, scikit-learn, Flask |

Also: design of a Tier III data center for a healthcare group (team lead, ESPRIT project, 2026).

### Contact

[LinkedIn](https://www.linkedin.com/in/oussema-msehli) · oussema.msehli@esprit.tn

Prefer the terminal? `curl -L oussemamsehli.github.io/cv.txt`
