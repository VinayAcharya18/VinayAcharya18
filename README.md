<img src="assets/vinay-header.svg" width="100%" alt="Vinay Acharya Kandala — DevOps Engineer, Cloud Infrastructure and CI/CD" />

## What I do

I build CI/CD pipelines and automate cloud infrastructure on Azure and AWS.

At Unnanu AI Technologies, I configured YAML pipelines in Azure DevOps, provisioned infrastructure with Terraform, and built Azure Monitor dashboards to help the team investigate deployment failures.

My AWS projects focus on deploying containerized applications to Amazon EKS and using generative AI to summarize cloud security events.

## DevOps work

| Area | Problem | Finding |
| --- | --- | --- |
| Azure Pipelines | Deployment failed before the app started | Expired service connection credential |
| Azure Key Vault | The pipeline connected to Azure but couldn't read secrets | Missing Get and List permissions |
| Alertmanager | The service failed at startup | The service account couldn't read its configuration file |

<details>
<summary><b>Troubleshooting notes</b> — how I narrowed down each failure</summary>

**Azure Pipelines**  
The deployment log showed `AADSTS7000222`. I checked the service connection and traced the error to the expired client secret on its application registration.

**Azure Key Vault**  
Authentication succeeded, so I checked which identity the pipeline used to request secrets. The vault access policy lacked the permissions to list secret names and retrieve their values.

**Alertmanager**  
The startup log reported a permission error for `alertmanager.yml`. Checking the file as the service account explained why it was readable in my terminal but unavailable to Alertmanager.

</details>

## AWS Security Snapshot Assistant

I built a serverless assistant that turns cloud security events into a daily briefing. A Lambda function sends events from S3 to Amazon Bedrock for summarization. The assistant saves the summary in S3 so users can ask follow-up questions through Amazon Lex.

<p align="center"><img src="assets/security-flow.svg" width="760" alt="Lambda collects events, S3 stores logs, Bedrock summarizes them and Lex handles questions" /></p>

## E-commerce on Amazon EKS

I provisioned the network and EKS cluster with Terraform and automated application deployments with GitHub Actions. I configured Route 53 and Kubernetes Ingress to route HTTPS requests to the storefront.

<p align="center"><img src="assets/eks-flow.svg" width="760" alt="Terraform provisions EKS, GitHub Actions runs CI/CD, Kubernetes deploys pods and Ingress routes HTTPS requests" /></p>

## Other projects

[Taxi booking CI/CD](https://github.com/VinayAcharya18/cicd-taxiapp) (Jenkins, Maven and Docker) · [Java deployment automation](https://github.com/VinayAcharya18/myownciproject) (Jenkins and Ansible) · [Portfolio](https://github.com/VinayAcharya18/vinay-portfolio) (TypeScript)

## Stack

<img src="https://skillicons.dev/icons?i=aws,azure,linux,git,githubactions,jenkins,docker,kubernetes,terraform,ansible,prometheus,grafana,python,bash&amp;perline=14" alt="AWS, Azure, Linux, Git, GitHub Actions, Jenkins, Docker, Kubernetes, Terraform, Ansible, Prometheus, Grafana, Python and Bash" /><br>
<img src="https://skillicons.dev/icons?i=c,postgres" alt="C and PostgreSQL" />

## Reach me

Open to DevOps, cloud infrastructure and site reliability engineering roles.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kandalavinayacharya/)
[![Portfolio](https://img.shields.io/badge/Portfolio-161b22?style=flat&logo=vercel&logoColor=white)](https://vinay-portfolio-indol.vercel.app/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:vinayacharyakandala@gmail.com)

[vinayacharyakandala@gmail.com](mailto:vinayacharyakandala@gmail.com)
