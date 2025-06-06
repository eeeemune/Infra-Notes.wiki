# 💚 Background
## 💛 Monoliths
**Monoliths**

> A **monolith** is a large single block of stone. In software architecture, it refers to a **large, single-tiered application** where all components are tightly coupled and interdependent.
### 🤍 Disadvantages of Monoliths
- **Tight Coupling**

    - **Too many interdependent** parts make the system fragile
    
- **Version Conflicts**

    - Difficult to manage **conflicting library versions**
    
- **Scalability Issues**

    - Cannot scale individual components independently
    
- **Deployment Complexity**

    - Changes require deploying the entire application
    
- **Technology Lock-in**

    - **Hard to adopt new technologies** for specific components
    
## 💛 Microservices
`Microservices` architecture **breaks down a monolithic application into smaller**, independent services that:
- Can be developed, deployed, and scaled independently

- Communicate through well-defined APIs

- Can use different technologies and frameworks

- Are organized around business capabilities

### 🤍 How to Run Microservices
1. **Single OS Deployment**

    - Simplest approach but limited isolation
    
    - Services share OS resources
    
    - **Potential for conflicts and resource contention**
    
1. **Virtual Machine Approach**

    - **Single VM**: All services in one VM
    
        - Better isolation than single OS
        
        - Still potential for conflicts
        
    - **Multiple VMs**: One VM per service
    
        - Complete isolation
        
        - Resource-intensive
        
        - **Higher operational overhead**
        
1. **Kubernetes Solution**

    - **`Containerization`**: Each service **runs in its own container**
    
    - **`Self-contained`**: **Libraries and dependencies are packaged with the service**
    
    - **Benefits**:
    
        - Lightweight compared to VMs
        
        - Consistent environment across development and production
        
        - Easy scaling and management
        
        - Built-in service discovery and load balancing
        
    - **Best Practice**: Each service should be:
    
        - Independently deployable
        
        - Loosely coupled
        
        - Focused on a single business capability
        
# 💚 Kubernetes
## 💛 What is the Kubernetes?
- Kubernetes is for **containerized application**

- It keep **track of micro services automatically**

## 💛 Key Goals
### 🤍 Maximize Capacity
Distribute containers in a logical and efficient way
### 🤍 Adapt to Demand
Scale up/down fast with the ops we have already
### 🤍 Don’t Go Dark
Keep processes continuously running and healthy
### 🤍 Abstraction
- Give us power over **what gets down**

    - without micro-manage ‘how’
    
## 💛 Notations
### 🤍 Pod and Container
**Pod sees container, Kubernetes sees Pods **


![](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7a75158-b9c4-4d57-84fa-9858bfaefc38/fb09da1c-d046-4c78-9df8-b6e2d42e1c9b/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466R2C6XP7X%2F20250605%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20250605T175035Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHIaCXVzLXdlc3QtMiJHMEUCIQCNiL%2BDS7Ekgn5UsC%2F9DYv1hT9qDk70T3CnaE1HJTIgZwIgXOM8PuzdRNiJRsSE3ufzL99oSrXz6ycmGtq0ppGl0Ocq%2FwMISxAAGgw2Mzc0MjMxODM4MDUiDCsIW7HFEzKjcTe3BCrcAwDNayBLtrNJJCjnR9y4QhQWHv%2FOBYRmIZaYrvZ1J%2FPPcdC7wPDI%2Fi%2FMKSQdc3JSGxhf4qfGB1CJ%2FsUmImKTiNYj7e534OsnXIw8SeGFjfYl4%2FceRdXMWmDqjyWBJwQ6lXy6ppnT%2BEtCKi7FX5gss0FhcHyaxDwjIPz4SKbkvZN27MO6frAKMw3DYe2EexcH1D%2Bp2gw6mFVb9cSOqBukeKYk8JgIoPFDuL6KEFHU8Xrhm2XZC5egBnpCdQWJic50urngJLRjNBDEh15BXhU%2FligVFSIBZPyKtIqmuu7nKbrflaodO7nDTP%2BXDmEA7Mi3%2FewsOgkCJjoAoNLXRU6PxsDF5wzSKTxRiJq4DmB0sgOe%2Fvr9acXSanUCh%2FxVZfKJKQ9wA5%2F%2B8Ve7WiyXO5Uj0zDYrqjgtNdWIfQK1DVx9GSKzusc1c%2BX4eFVXqAa6QHZQPVhTfww7EWlJRV0CsAM0HwQrR85Vq7hRGttFIrOjmQ8cvZNekz%2BMnnJGe%2Biaxl4iODJl07N0wRcV3ytCX4%2F4IjzH9eCeygiZikpyPnYjU4aOtn1dpcKvjpLEbJv%2FyyC2tKHHwvufoG%2FA7KYBFOsFdsR9sBhVaHNi0x1HATDGPFakqS9Z3HFx1ITPvX7MNaoh8IGOqUBgkNxss1AD5aD1ZdE3ISPwsdwawwO8BNfVLfpw3CGyStwebrDWRJcDHqPtpp9bmWHMLYRVYzci%2FvVOXF75hILhXrarKrD%2BnRqkUmVDgEzWOPW7Uxj%2FBdUYX4C5xBDSQk2UGDFvPRKq4unSxaw6PsjeQ372%2FU2JYIGaCqhcf6j17Zk6G003Pf0S3DFe9k0Lj2QiIYwMTsdW38oHUoIXiNbl0tYI27T&X-Amz-Signature=3d192dab55c3687e53fff11b252555bfd234e69bbf41a1ea9b081560b136aae7&X-Amz-SignedHeaders=host&x-id=GetObject)

- `Pods` are **smallest building block** in Kubernetes

    - Contains one or more containers
    
        - **Typically one container**, but it can contain two or more containers when they are highly inter-connencted
        
    - **Containers in a pod share network and storage**
    
    - `Pod` sees the `container` as running applications inside it
    
### 🤍 Node and Cluster
- `Node` means a physical or **virtual machine**

    
    ![](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7a75158-b9c4-4d57-84fa-9858bfaefc38/9754db89-a158-43ef-a55a-2da8456c043e/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466T7LOXZS3%2F20250605%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20250605T175048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHIaCXVzLXdlc3QtMiJHMEUCIQC55ycZI9XOW04wvDcCn6rBgj%2BP9089tkU4IUwvnnUibAIgFClrdNfQs15jkWgp4lBFM36GHkh4QBjIa658C48lLTsq%2FwMISxAAGgw2Mzc0MjMxODM4MDUiDAR9anJpjp5U2HV%2FvircA%2F%2F3FhqVQA7Ks7K76IovIeoxXDYEg3IvQ3QSOhstsdx3LIqsgcohkeQjyhNqVDvIG9JDqi8XSg2y9N5FuyLBe3Vm6j9Qz4WUhRylxXualsPoAdShRwmDG3HByY1T6dmzpXm8xtRPxBjA%2FAAQp8x9fWACvWijfelpfEw8pOjlj2Sv81vWAc8kFdFpFlCXz6pfNKgZvRcC6wqsnhjwpSPOlZFnKe1UPI6dAFCyAwIj8d%2BnWh6l2J8xIVDubT9m8vsYUCW6R%2FBKD7J9rzlne0igSaSz0pFGfUdDTW7uLSLdx%2Fysm4NIzIip6QD83H2%2B2l6ApDzmdPeoMIg38vuY5UZ%2Fo%2FMvvku8S2jnEwsis0PprvZzy1YIVfKR0V%2F2i4CP0toRn8JmadLKyD4wwNf3VyB1acKGlCpz3iOYYHroGF0OwNf1RUZfBq0m9XeLjwLapTLY21eW02TopZiN0SYjCVvzXOxA11RREsyXM1YkPzUgnQdTFuCmdPE6yfoFLPDe2rDE41B1cLEqcBhTmeU7VPQ5kaJ2xt3GRacqAVGarhaBByibmWtBKsDCIO4cyT11fsZ4X79yVnx8%2FqlMdMm5KJHFIxbn%2FdxEZqI8jKnDnJgXDURF%2BgeBS39tcdYKnsN%2FMPyoh8IGOqUBa1xZV5GjRl7KXpH6VhUwtEaBGcUwp3bkAom7J%2BYLDNrAxNaBNz1VUmspf7qhnVoLON%2BYUwgBiLiBfa51pzu4rsOovqBSnt5efaSkFJKwv%2FB4eCJn6rnjXrlRuV74j%2FH86H99GTgt9lxhVz2ZljSkD55xa63YwZAQGFJRMyX4vwmz2F9GWqEs9dx%2BAjGrgyRS%2FQ542z1p4EdTIDs3EyhCiHT8Hava&X-Amz-Signature=5f6770f987e12bbf3bbc598b7b2d0be5b71310a13bf2308e1fe9c49dc575e2a6&X-Amz-SignedHeaders=host&x-id=GetObject)
    
    - Runs multiple pods
    
    - **Managed by Kubernetes control plane**
    
- `Cluster` means collection of nodes

    
    ![](https://prod-files-secure.s3.us-west-2.amazonaws.com/e7a75158-b9c4-4d57-84fa-9858bfaefc38/b1115985-00ac-4274-a1fa-01bfa50460a7/image.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4663JQZMZQY%2F20250605%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20250605T175048Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEHIaCXVzLXdlc3QtMiJIMEYCIQDP9oFAxaGEjZtB0TrKO6eAjhz1NgiWdv84%2F%2BCl8KeW3AIhAK5VJ9thfQEmOmliT1asvQX0of71w8DrCwybE7u7wgPGKv8DCEsQABoMNjM3NDIzMTgzODA1IgzwrlMdnyPiKohhdJIq3APU0dJfzAOxCCQMsTVNeO9SNHwMjMQASB5HeYu6EX6FaAhzNs%2F%2FCGIoZeyMhSk6hilJdA9v3jqgAb8enz0rZLtxvsa06EXZbiGniWNTqaOUGVIjKSDbFbSecY4zOGLSI87wE1o0FS9YVup%2FyhX3jUqxt6vSkDqtQg5kXmGQmVl%2B8WgFM4smncesCk%2Bi7ABtzF0HjTKvDzU66yHSCCJgQVE4YHlDkwQs0dkOx13ZGGaLEJKhu6599GyTk06iWDRaeG8uKSgqQQfUEF67oV3eeYwxP379CUcw0HRU8Tp%2FCAZVk96sJT9D36aXG2qv7TD6qAf9k%2BXNzch99ABex6j54kgG3WfbhGuNvy83hko%2BIup2D8BbB0EwWZ192%2F5pjB12jQxgk4tC6%2FcFbC8a9ZDLgYvY11d1ehTyvXDYdtX3Y%2BN3JG%2FsumRGZWEe5xqr21JQl63vnXhVT7bz0IuISPgbHKBEhi9UaJzDX4FkhdLDPko%2BZSIlZx%2F8SHfrxE6UVDsxC7jYf1Vuy3Dx0UxgHwBPEjvft92vdlGd7dIWmmv5XqvKyattBwrpDe9KRFd8UPq8tB5Qc7tKnb07X9k8%2B54FW0zJSyQHezCmwZgsHlfBc2%2BXPBf%2FlTM1wGesgdsRZzCmqYfCBjqkAUonexvSKlK5Sr4LziGDHeY8NhiSMo6ZPTfpjXe37okkF5QEArXdbvZpiNrzi85MS3yADwTf7N4A2sEFwko%2B8i7hl4OQN788Spig%2Fsl%2F0jff6XCP7oBg6ZbK6x5ovJDdFJNMJHU%2FvAXAunn1s9muRe9g7SmDqblj1fScNFn%2BOK35RySzlzfhpKqfveKbxpe%2FHeguImpARDXGvun0QGo7rlp8%2FV%2FP&X-Amz-Signature=3979a498d4a870268e545d560f0e228c8e817f5b23f2a429be8c155e35e46365&X-Amz-SignedHeaders=host&x-id=GetObject)
    
    - **Has control plane (master) and worker nodes**
    
    - Control plane manages the entire cluster
    
## 💛 Abstracted Infrastructure of Kubernetes
### 🤍 Why Abstracted Infra is Needed?
- **You don't need to worry about which server your app runs on**

- Same app works on different platforms

    - which can be  AWS, Google Cloud, or your laptop
    
- No need to manually install stuff on each machine

### 🤍 Immutable Template
- Imagine a **recipe** that creates identical copies

- Write YAML file once, use it many times

- Never change running app directly - always use template

### 🤍 Benefits
- **No "it works on my machine" problems**

- Easy to fix - just redeploy from template

- All environments look exactly the same

## 💛 Self-Healing in Kubernetes
Kubernetes ensures that your applications remain available and resilient by **automatically detecting and correcting issues**. Let's explore how this works.
### 🤍 Ideal State vs Actual State
- **`Ideal State`**: The desired configuration we define in `yaml` file (e.g., 3 replicas of a pod).

- **`Actual State`**: The current state of the cluster.

- **Controller Loop**: **Kubernetes continuously compares the actual state to the ideal state** and makes adjustments to reconcile any differences.

### 🤍 Update Mechanisms
- **`Pod Restarts`**

    - If a container crashes, Kubernetes restarts it based on the defined `restartPolicy`.
    
- **`Replica Management`**

    - Controllers like Deployments ensure the **specified number of pod replicas** are running.
    
- **`Node Failures`**

    - If a node goes down, **pods are rescheduled on healthy nodes**.
    
- **`Health Checks`**

    - **Liveness Probes**: Determine if a container is running. If it fails, the container is restarted.
    
    - **Readiness Probes**: Check if a container is ready to serve traffic. If it fails, the pod is removed from service endpoints.
    
    - **Startup Probes**: Verify if an application has started. Useful for applications with long startup times.
    
### 🤍 Labels
Labels are **key-value pairs** attached to Kubernetes resources.
- ✅ They help categorize and organize resources.

- ✅ They're essential for selectors (e.g. Services, Deployments).

_Example:_
```yaml
metadata:
  labels:
    app: my-app
    environment: production

```
This Pod is labeled with `app: my-app` and `environment: production`, making it easy to select and group for services or monitoring.
### 🤍 Services
A **Service** provides a stable IP and DNS name for accessing a group of Pods.
It uses **label selectors** to route traffic only to healthy Pods.
- Automatically load-balances traffic across matching Pods

- If a Pod fails, it is **automatically removed** from the service's endpoints

_Example:_
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  selector:
    app: my-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 9376

```
This service routes traffic to any Pod with the label `app: my-app` on port 9376.
**With Labels + Services, Kubernetes can self-heal:**

> - It restarts failed Pods,
> 
> - Removes them from traffic routing,
> 
> - And reschedules them on healthy nodes — automatically!

# 💚 References

[Kubernetes](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

[Google Cloud Comic Book](https://cloud.google.com/kubernetes-engine/kubernetes-comic/)