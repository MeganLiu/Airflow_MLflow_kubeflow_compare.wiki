Welcome to the Airflow_MLflow_kubeflow_compare wiki!


mong three frameworks, Airflow has more Github stars (~25k at 26/03/2022), while Kubeflow and MLflow have half of that number (~12k). That can tells us that Airflow may be employed by more companies / projects tham MLflow and Kubeflow. The popularity of Airflow may because Airflow is used in many other tasks which need workflow orchestration (instead targeting only ML like Kubeflow or MLFlow).

II. Airflow + MLflow vs. Kubeflow
For full features of a MLOps system, Airflow needs to be combined with MLflow, while Kubeflow can almost provide all the features needed for a MLOps system. In this comparison, I also want to join Airflow with MLflow to build a MLOps stack. The other is Kubeflow. The figure beflow describe the features available in these stacks.


Airflow, MLflow and Kubeflow features
Airflow, MLflow and Kubeflow features

1. Workflow orchestration and data passing
Both Airflow and Kubeflow pipelines are workflow orchestration frameworks. However, Kubeflow pipelines is designed to support ML project better. For examples, it defines a standard way for passing data between machine learning operators using inputValue/outputValue or Kubeflow artifacts. In Airflow, we have [XCOM](https://airflow.apache.org/docs/apache-airflow/stable/concepts/xcoms.html) as the key-value passing mechanism, however, we need to design and implement artifact passing ourself. Fortunately, when combining Airflow with MLflow, we can leverage artifact logging feature of MLflow for passing data between Airflow operators.

2. Experiment tracking and logging
We have experiment tracking, metric/artiface/model logging in MLflow and Kubeflow. However, the logging methods in mlfow packages seem to be easier to use than in Kubeflow. MLflow also provides ability to log and retrieve metric history (loss, accuracy, ...) during training, while I haven't found anything similar in Kubeflow.

3. Model registry and serving
MLflow has a great mechanism to register model easily by their name, while Kubeflow only support a complicated way for model register using ML metadata. However, model serving is supported better in Kubeflow with KServe or other addons.

3. Other ML specific features of Kubeflow
Kubeflow also provide us other features which we cannot find in Airflow + MLflow stacks, some of them are:

[Kubeflow Notebooks](https://www.kubeflow.org/docs/components/notebooks/), where user can create and run JupyterLab in their Kubenetes cluster, instead of local machine.
[Katib](https://www.kubeflow.org/docs/components/katib/), where user can run hyper parameter tuning or network architecture search at large scale.
[External addons](https://www.kubeflow.org/docs/external-add-ons/) to deal with multiple data science and platform problems.
4. Scalibility
Airflow + MLflow stack is very flexible with running environment, from Python packages, native docker on your machine to a Kubenetes cluster/cloud. In contrast, Kubeflow always needs Kubenetes for up and running. That may because Kubeflow is design at large scale in mind. For this reason, I think Airflow + MLflow stack fits better for small scale systems, where we don't want to setup and maintain Kubenetes clusters. Here we can write anything in docker/docker-compose and deploy with just one command. Airflow also can be scaled for Kubenetes cloud by using [KubernetesPodOperator](https://airflow.apache.org/docs/apache-airflow-providers-cncf-kubernetes/stable/operators.html) or [Kubenetes Executor](https://airflow.apache.org/docs/apache-airflow/stable/executor/kubernetes.html). In contrast, Kubeflow needs Kubenetes (on premise or managed cloud) to setup and run. In exchange, you will have a stable system with full features for machine learning.


Airflow with Kubenetes Executor - Source: 
Airflow with Kubenetes Executor - Source: https://airflow.apache.org/docs/apache-airflow/stable/executor/kubernetes.html

5. How to choose between Airflow+Mlflow, and Kubeflow?
To sum up, I have some recommendations from my personal perspective:

If your system needs to deal with multiple types of workflow, not just machine learning, Airflow may support you better. It is a mature workflow orchestration frameworks with support for a lot of operators besides machine learning.
If you want a system with predesigned patterns for machine learning, and run at large scale on Kubenetes clusters, you may want to consider Kubeflow. Many ML specific components in Kubeflow can save your time implementing from scratch in Airflow.
If you want to deploy MLOps in a small scale system (for example, a workstation, or a laptop), picking Airflow+MLflow stack can eliminate the need of setting up and running a Kubenetes system, and save more resources for the main tasks.
