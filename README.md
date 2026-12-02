# Donald Dania

**DevOps Engineer at Nimbus Compute · Cloud infrastructure and delivery automation**

I work with Azure, Terraform, Docker and Kubernetes. My engineering projects follow an application from its image build to the checks that show it is serving traffic. My technical support work at Newell Brands also shapes how I troubleshoot: reproduce the symptom, isolate the failing component and explain the fix.

## Featured project · From a Docker image to AKS

I packaged a static website with NGINX, pushed the image to Azure Container Registry and deployed it to Azure Kubernetes Service. Terraform defines the cluster, registry and the role that lets AKS pull the image. A Kubernetes Deployment runs two replicas with CPU and memory budgets. HTTP readiness probes determine when a Pod receives traffic, and a LoadBalancer Service exposes the site on port 80.

I verified both Pods were ready and the Service had an external address during the manual rollout. I then automated updates with GitHub Actions. A successful run built and pushed a commit-tagged image, updated the existing Deployment and waited for the rollout to finish. [Read the AKS deployment walkthrough](https://www.linkedin.com/pulse/another-milestone-my-end-to-end-devops-project-deploying-donald-dania-6xlzf/)

## CI/CD and automation

| Project | What to look for |
| --- | --- |
| [Container delivery to Azure App Service](https://github.com/Donaldodan/skills-deploy-to-azure) | A GitHub Skills project that passes a webpack build between jobs and deploys a commit-tagged NGINX image from GitHub Container Registry to Azure App Service. [View the successful run](https://github.com/Donaldodan/skills-deploy-to-azure/actions/runs/43645217047). |
| [Build artifacts across workflows](https://github.com/Donaldodan/skills-workflow-artifacts) | A GitHub Skills project that publishes test reports and retrieves the same site build by workflow run ID. The deployment jobs demonstrate the handoff by listing the files. |
| [Pull-request checks for Python](https://github.com/Donaldodan/skills-test-with-actions) | A Python version matrix, pytest and a separate coverage job with a 90% threshold. |
| [Weather data collection](https://github.com/Donaldodan/Weather-Data-Scraper) | A Python and Selenium project that collects temperature and conditions for five cities and handles per-city timeouts. |

## Infrastructure and operations

| Area | Tools and practice |
| --- | --- |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/azure/azure-original.svg" width="17" alt=""> Cloud and IaC | Azure, Terraform, AKS, ACR, Azure RBAC and Blob Storage. My professional background also includes AWS. |
| <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/kubernetes/kubernetes-original.svg" width="17" alt=""> Containers and delivery | Docker, Kubernetes, Git and GitHub Actions. I use resource requests, health probes and rollout status to reason about deployments. |
| Observability | I have used Grafana professionally. In my AKS project I explored installing Prometheus and Grafana with Helm. Application metrics and alert testing are my next steps. |
| Systems and scripting | Linux, Bash and Python for technical operations and automation. |

I welcome conversations about cloud infrastructure, Kubernetes delivery and the work of diagnosing a failed release. [Connect on LinkedIn](https://www.linkedin.com/in/donald-dania-poland/)
