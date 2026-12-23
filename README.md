# Guy Roger Tchoffo

**DevOps Engineer** · Ontario, Canada · English and French

I package applications in containers, deploy them with Kubernetes and Helm, and automate checks with Jenkins. My background combines software development, networking and Linux.

[Portfolio](https://tgi-tech.github.io/guytchoffo.github.io/) · [LinkedIn](https://www.linkedin.com/in/guyrogertchoffo/)

## Projects

| Project | What it shows | Technologies |
|---|---|---|
| [docker-setup](https://github.com/TGI-Tech/docker-setup) | A .NET API in a non-root container, deployed with a Helm chart | .NET 8, Docker, Kubernetes, Helm |
| [shopping-cart](https://github.com/TGI-Tech/shopping-cart) | A Jenkins pipeline that runs SonarQube analysis from a container | Jenkins, SonarQube, Docker |
| [PrettyPrincessDevopsDeployment](https://github.com/TGI-Tech/PrettyPrincessDevopsDeployment) | Demo online shop with catalog, cart and order history ([live demo](https://tgi-tech.github.io/PrettyPrincessDevopsDeployment/)) | React, JavaScript, Bootstrap |

## How the .NET API is delivered

```mermaid
flowchart LR
    A[C# source] --> B[Docker build stage<br/>.NET SDK]
    B --> C[Runtime image<br/>non-root user]
    C --> D[Helm chart]
    D --> E[2 copies with<br/>health checks]
    E --> F[Kubernetes service]
```

## Skills

- **In these projects:** Docker, Docker Compose, Kubernetes, Helm, Jenkins, SonarQube, C#, .NET, JavaScript, React
- **From my diplomas:** networking, Linux, Windows Server, PowerShell automation, SQL Server
- **In training:** AWS, Terraform, Amazon EKS, Azure fundamentals
- **Learning now:** Prometheus, Grafana, GitHub Actions, MLflow

## Education

- Network Engineer Diploma, with Honours, Canadian Business College (2025)
- Software Engineering program, Canadian Business College (2023 to 2024)
- Bachelor's degree in Computer Science Engineering, University of Douala (2011), assessed by WES as equal to a four-year Canadian bachelor's degree
- Microsoft Learn: Azure architecture and services, managing Azure resources, Azure Cloud Shell, PowerShell (2024)

## Contact

[LinkedIn](https://www.linkedin.com/in/guyrogertchoffo/) · [Email](mailto:taguytgi@gmail.com)
