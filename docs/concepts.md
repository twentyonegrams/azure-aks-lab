# Glossary

| Term | Definition |
|---|---|
| ClusterIP | TBA |
| endpoints | TBA |

# Concepts and Comparison
1. What Terraform builds
    - It provisions resources with the defined provider
    - In the case of this repo, the *providers.tf* declares hashicorp/azurerm plugin as the required provider, so it is provisioning resources through Azure Resource Manager (ARM) Azure's API
    - Because *main.tf* defines aks_cluster_tf as the resource type **azurerm_kubernetes_cluster** that makes the resulting cluster to be a Kubernetes cluster 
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