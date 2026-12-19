# Vinay Acharya Kandala

**DevOps & Cloud Engineering** · Telangana, India · [Portfolio](https://vinay-portfolio-indol.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/kandalavinayacharya/)

## What I do

I automate application builds and deployments and investigate failures across pipelines, containers and cloud infrastructure. At Unnanu AI Technologies, I worked on Azure DevOps YAML pipelines, Terraform provisioning and Azure Monitor dashboards.

## Projects

**AWS security snapshot assistant**  
I built a serverless assistant that turns cloud security events into a daily briefing. Lambda collects events in S3, Amazon Bedrock summarizes them, and Amazon Lex lets a user ask questions about the findings.

**E-commerce infrastructure on Amazon EKS**  
I used Terraform to provision the network and Kubernetes cluster, then automated deployments with GitHub Actions. I configured Route 53 and Kubernetes Ingress to route HTTPS traffic to the application.

### Code to explore

| Repository | What to look for |
| --- | --- |
| [Taxi booking CI/CD](https://github.com/VinayAcharya18/cicd-taxiapp) | How the Jenkins pipeline, Maven build and Dockerfile fit together |
| [Java application automation](https://github.com/VinayAcharya18/myownciproject) | Jenkins build stages, Ansible configuration and instance setup scripts |
| [Personal portfolio](https://github.com/VinayAcharya18/vinay-portfolio) | The TypeScript source behind my portfolio |

## Troubleshooting notes

| Symptom | What I found |
| --- | --- |
| An Azure deployment failed with `AADSTS7000222` | I traced the authentication failure to an expired client secret on the service connection. |
| A pipeline could connect to Azure but couldn't load secrets | The pipeline identity was missing Get and List permissions in the Key Vault access policy. |
| Alertmanager failed during startup | The service account couldn't read `alertmanager.yml`. Checking file permissions explained why the configuration failed to load. |

## Tools I use

- **Cloud and infrastructure** — AWS, Azure, Terraform, Ansible
- **Build and deployment** — Git, Azure DevOps, GitHub Actions, Jenkins, Maven, Docker, Kubernetes
- **Monitoring** — Azure Monitor, CloudWatch, Prometheus, Grafana, Alertmanager
- **Systems and scripting** — Linux, Bash, Python

## Reach me

I'm open to DevOps, cloud infrastructure and site reliability engineering roles. [Connect with me on LinkedIn](https://www.linkedin.com/in/kandalavinayacharya/).
