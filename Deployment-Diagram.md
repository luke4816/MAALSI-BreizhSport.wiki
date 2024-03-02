```mermaid
    C4Deployment
    title Diagramme de déploiement pour le site e-commerce de Breizh Sport

    Deployment_Node(cloud, "Cloud"){
        Deployment_Node(kubernetes, "Kubernetes"){
            Deployment_Node(worker1, "Worker 1"){
                Container(frontend1, "Frontend 1", "Frontend: Angular 13.0", "Port: 443")
                Container(gateway, "API Gateway", "Gateway: Nginx 10.0", "Port: 80")
            }
            Deployment_Node(worker2, "Worker 2"){
                Container(core, "Core", "Core: ASP.NET 8.0", "Port: 3001")
            }
            Deployment_Node(worker3, "Worker 3"){
                Container(promotions, "Promotions", "Promotions: ASP.NET 8.0", "Port: 3000")
            }
            Deployment_Node(worker4, "Worker 4"){
                Container(frontend2, "Frontend 2", "Frontend: Angular 13.0", "Port: 443")
            }
        }
       
        Rel(frontend1, gateway, "http")
        Rel(frontend2, gateway, "http")
        Rel(gateway, core, "http")
        Rel(gateway, promotions, "http")
    }
```