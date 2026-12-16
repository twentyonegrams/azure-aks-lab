# Glossary

| Term | Definition |
|---|---|
| ClusterIP | The default **Service** type in Kubernetes. It is an IP address that is reachable only from inside the cluster. ClusterIP provides one stable address that other pods call to reach the *set* of pods behind the **Service**, whichever pods those are currently   |
| endpoints | The pods' IP:port pairs behind the Kubernetes **Service**. The selector keeps the list of IP:port pairs current as pods come and go |

# Concepts and Comparison
1. What Terraform builds
    - It provisions resources with the defined provider
    - In the case of this repo, the *providers.tf* declares hashicorp/azurerm plugin as the required provider, so it is provisioning resources through Azure Resource Manager (ARM) Azure's API
    - Because *main.tf* defines aks_cluster_tf as the resource type **azurerm_kubernetes_cluster** that makes the resulting cluster a Kubernetes cluster 
2. "service" vs. **Service**
    - "service" in the everyday word
        - the app a client called
    - A Kubernetes **Service**
        - an object that contains an address with forwarding rules that point at the pods. 
        - It doesn't contain the pods. The **Deployment** creates the pods, the **Service** just knows how to find them through the selector 
        - It doesn't run anything

3. port vs. targetPort
    - port
        - the port on the **Service** side other *pods* call on 
    - targetPort
        - the port of the **pod's** own IP that the container listens on
    - For a ClusterIP **Service** it's the frontend port and the backend port of an internal load balancer. Both sit on *private* addresses

4. calling a pod by its pod IP vs. calling it through the Service's ClusterIP
    - call by pod's IP
        - directly reference individual pod
    - call by the Service's ClusterIP
        - referencing a stable IP that remains unchanged even if individual pod has been taken down and replaced.
    - the ClusterIP gives two things a pod IP can't
        - an address that **survives replacement**, and an address that **covers the whole set**

# Troubleshooting
1. If the selector of a **Service** matches no pod's labels, the list of endpoints the **Service** returns will be empty and no error will be reported
    - Diagnose: compare `Selector` in `kubectl describe service <name>` with `Labels` in `kubectl describe pod <name>`. The **Service** matches the labels from the Deployment's `spec.template.metadata.labels`, not its `metadata.labels`