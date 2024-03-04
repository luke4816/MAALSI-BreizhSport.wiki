```mermaid
    C4Deployment
    title Diagramme de déploiement pour le site e-commerce de Breizh Sport

    Deployment_Node(desktop, "Desktop"){
        Component(os_desktop, "OS")
        Component(windows, "Windows 10")
        Component(macos, "Mac OS")
        Component(ubuntu_desktop, "Ubuntu 20.04")

        Rel(windows, os_desktop, "")
        Rel(macos, os_desktop, "")
        Rel(ubuntu_desktop, os_desktop, "")

        Component(browser, "Browser")
        Rel(browser, os_desktop, "")
        Component(firefox, "Firefox 51")
        Component(safari, "Safari 10")
        Component(chromium, "Chromium 56")

        Rel(firefox, browser, "")
        Rel(safari, browser, "")
        Rel(chromium, browser, "")
    }

    Deployment_Node(cloud, "Cloud"){
        Deployment_Node(kubernetes, "Kubernetes"){
            Deployment_Node(manager, "Manager"){
                Container(loadbalancer, "Load Balancer")
            }
            Deployment_Node(worker1, "Worker 1"){
                Container(frontend1, "Frontend 1", "Frontend: Angular 17.0", "Port: 443")
                Container(gateway, "API Gateway", "Gateway: Nginx 1.25.4", "Port: 80")
            }
            Deployment_Node(worker2, "Worker 2"){
                Container(core, "Core", "Core: ASP.NET 4.8.1", "Port: 3001")
                Container(auth, "Auth, "Auth: ASP.NET 4.8.1", "Port: 3002")
                Container(redis, "Redis", "Redis 7.2.4", "Port: 6739")
            }
            Deployment_Node(worker3, "Worker 3"){
                Container(promotions, "Promotions", "Promotions: ASP.NET 4.8.1", "Port: 3000")
                Container(profiles, "Profiles, "Profiles: ASP.NET 4.8.1", "Port: 3003")
                Container(mariadb, "MariaDB", "MariaDB 11.4.1", "Port: 3306")
            }
            Deployment_Node(worker4, "Worker 4"){
                Container(frontend2, "Frontend 2", "Frontend: Angular 17.0", "Port: 443")
                Container(contact, "Contact", "Contact: ASP.NET 4.8.1", "Port: 3004")
            }
        }
       
        BiRel(browser, loadbalancer, "http")
        BiRel(loadbalancer, frontend1, "")
        BiRel(loadbalancer, frontend2, "")
        BiRel(frontend1, gateway, "http")
        BiRel(frontend2, gateway, "http")
        BiRel(gateway, core, "http")
        BiRel(gateway, promotions, "http")
        BiRel(gateway, auth, "http")
        BiRel(gateway, profiles, "http")
        BiRel(gateway, contact, "http")
        BiRel(core, redis, "RESP")
        BiRel(core, mariadb, "TCP/Named Pipes")
        BiRel(promotions, mariadb, "TCP/Named Pipes")
        BiRel(auth, mariadb, "TCP/Named Pipes")
        BiRel(profiles, mariadb, "TCP/Named Pipes")
    }
```