
Knative services are Kubernetes services that a user can create to deploy a serverless application. 
Using the serverless model, an application can simply consume compute resources and automatically scale up or down based on the workload. 
OpenShift serverless helps developers to deploy and run applications that will scale up or scale down to zero on-demand. 
Knative is a platform installed on top of Kubernetes to deploy serverless applications. 

## Step 1: Installing the OpenShift Serverless Operator

Installing the `Red Hat OpenShift Serverless` Operator enables you to install and use Knative Serving, Knative Eventing and Knative Kafka on an OpenShift cluster. 
The `Red Hat OpenShift Serverless` Operator manages Knative custom resource definitions (CRDs) for your cluster. 
Installing this Operator enables you to install and use Knative components. 
You can install the `Red Hat OpenShift Serverless` Operator from the `OperatorHub` by using the OpenShift web console. 

In order to install the `Red Hat OpenShift Serverless` Operator, you need to have cluster administrator access.

Administrator → Operators → OperatorHub → Search: The `Serverless` keyword

![install_openshift_serverless_operator.png](images/install_openshift_serverless_operator.png)

On the operator page, click the `Install` button and make the operator available to all namespaces on the cluster. 

The installed namespace is defined as `openshift-serverless` by the operator automatically. 
Three APIs provided by the `OpenShift Serverless` Operator are `Knative Serving`, `Knative Eventing` and `Knative Kafka`. 

![apis_provided_by_openshift_serverless_operator.png](images/apis_provided_by_openshift_serverless_operator.png)


## Step 2: Preparing the Knative Serving API


Select the `knative-serving` project which is created automatically in Step 1. 
In the `Install Operator` section, you see the `Red Hat OpenShift Serverless` Operator. 
So, click on the `Knative Serving` link under the provided APIs. 

![knative_serving_namespace.png](images/knative_serving_namespace.png)

Afterwards, click on `Create KnativeServing`, and use the default values to create the API. 
It takes a few minutes to get it ready. 
Therefore, wait for a while and then you are ready to start using OpenShift Serverless Functions for HTTP-based functions. 


## Step 3: Deploying a serverless application

To deploy your serverless application in your own namespace (e.g. `myapps`), firstly switch to the `Developer` perspective and then choose the `Container Images` option in `+Add`. 

![container_image_in_topology.png](images/container_image_in_topology.png)

Define `quay.io/rhdevelopers/knative-tutorial-greeter` as the container image, select the `Serverless Deployment` option as the resource type to create, and then click on `Create`. 
After a while, you can see that the service is now created and the application has been deployed. 

![knative_tutorial_greeter.png](images/knative_tutorial_greeter.png)

Knative also creates a route, service, etc. for your application, and will automatically scale your pods up and down based on the amount of traffic, including inactive pods. 
You can click on the route automatically created and see the message such as `Hi   greeter => '9861675f8845' : 1` returned by the Knative service. 
The system scales down to zero pod replicas if there is no requests. 
In other words, if you do not hit the route for a while, the number of pods will be decreased to zero since there would not be any workload to receive by the serverless application. 


## Contact

If you have any questions, please send an email to `Salman.Taherizadeh@gmail.com`. 
