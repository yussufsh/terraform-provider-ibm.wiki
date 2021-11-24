For running Jenkins CICD build on multiple architectures we need a setup with Jenkins master and slaves Nodes on different architectures. After adding Nodes to Jenkins server the **Label** needs to be associated with the **Node** to identify the build target. We can make use of Jenkins **Pipeline** [[1]](https://jenkins.io/doc/book/pipeline/) to run our build/test on different nodes.

## Below are some concepts related to Jenkins Pipelines:
**Pipeline:** A Pipeline is a user-defined model of a CD pipeline. A Pipeline’s code defines your entire build process, which typically includes stages for building an application, testing it and then delivering it.

**Node:** A node is a machine which is part of the Jenkins environment and is capable of executing the Pipeline.

**Label:** A string. The label on which to run the Pipeline or individual stage.

**Stage:** A stage block defines a conceptually distinct subset of tasks performed through the entire Pipeline (e.g. "Build", "Test" and "Deploy" stages).

**Step:** A single task. Fundamentally, a step tells Jenkins what to do at a particular point in time (or "step" in the process)

## Write the multi-arch pipeline script
Following examples assume that the Jenkins slaves are configured for **x86/amd64** and **ppc64le** as label **jenkins-slave-amd64** and **jenkins-slave-ppc64le** respectively.

Now, we are going to write a Jenkins pipeline script to run the Jenkins build in parallel on **amd64** and **ppc64le**. We can write the script either in **Declarative or Scripted** pipeline syntax [[3]](https://jenkins.io/doc/book/pipeline/syntax/). For demonstration purpose, we will build and test a Python Flask Hello World application hosted at [github](https://github.com/yussufsh/flaskhelloworld). 

### Declarative Pipelines:
```
# 2 agents running in parallel on amd64 and ppc64le node labels.
pipeline {
    agent none
    stages {
        stage('Run On') {
            parallel {
                stage('Run On amd64') {
                    agent {
                        label 'jenkins-slave-amd64'
                    }
                    steps {
                        runSteps('amd64')
                    }
                }
                stage('Run On ppc64le') {
                    agent {
                        label 'jenkins-slave-ppc64le'
                    }
                    steps {
                        runSteps('ppc64le')
                    }
                }
            }
        }
    }
}
void runSteps(label) {
    stage('Build On ' + label) {
        git branch: 'master', url: 'https://github.com/yussufsh/flaskhelloworld.git'
        sh 'pip install -r requirements.txt'
    }
    stage('Test On ' + label) {
        sh 'python test.py'
    }
}
```

### Scripted Pipelines:
```
labels = [ "jenkins-slave-amd64", "jenkins-slave-ppc64le" ]
def builders = [:]
stage('Run On') {
    for (x in labels) {
        def label = x
        builders[label] = {
            node(label) {
                stage('Run on ' + label - "jenkins-slave-") {
                    runSteps(label - "jenkins-slave-")
                }
            }
        }
    }
}
void runSteps(label) {
    stage('Build On ' + label) {
        git branch: 'master', url: 'https://github.com/yussufsh/flaskhelloworld.git'
        sh 'pip install -r requirements.txt'
    }
    stage('Test On ' + label) {
        sh 'python test.py'
    }
}
parallel builders
```

**Pipeline Stage view** on Jenkins for both scripts will be shown as:
![declarativepipelinemultiarch](https://media.github.ibm.com/user/37524/files/83badc80-4a3e-11e9-9301-a142db6a7cc5)

Declarative Pipelines are easier to read but Scripted Pipelines can extend to any number of labels or architectures as in this example.[[2]](https://jenkins.io/doc/book/pipeline/#pipeline-concepts)


## Running inside Docker containers
Execute the Pipeline, or stage, with the given container which will be dynamically provisioned on a node preconfigured to accept Docker-based Pipelines, or on a node matching the optionally defined label parameter.

*(Declarative Pipeline)*
```
agent {
    docker {
        image 'maven:3-alpine'
        label 'jenkins-slave-amd64'
        args  '-v /tmp:/tmp'
    }
}
```
*(Scripted Pipeline)*
```
node {
    docker.image('maven:3-alpine').inside("-v /tmp:/tmp") {
        # Build script goes here.
    }
}
```
## Create Multi Arch Docker image
*Using Declarative syntax for understanding purpose.*

Let us divide this into 2 steps:

1 - **Build and publish Docker image** - Add one more stage to the runSteps() method above to build and publish Docker image for your application on different architectures. This will run on both amd64 and ppc64le labels, hence we have 2 images on each host with names **yussuf/flaskdemo:amd64** and **yussuf/flaskdemo:ppc64le**.

Ensure there is a Dockerfile to build the image in the current directory (See [github](https://github.com/yussufsh/flaskhelloworld)). You can also provide a directory path containing a Dockerfile [[4]](https://jenkins.io/doc/book/pipeline/docker/#building-containers).

To configure a custom registry to push the Docker image see [[5]](https://jenkins.io/doc/book/pipeline/docker/#custom-registry). For a Docker Registry which requires authentication, add a "Username/Password" Credentials item from the Jenkins home page and use the Credentials ID as a second argument to withRegistry()".

```
    stage('Publish On ' + label) {
        // Empty registry URL points to public DockerHub registry.
        //'dockerhubcredentials' is the Credentials ID in Jenkins.
        docker.withRegistry('', 'dockerhubcredentials') {
            demoImage = docker.build 'yussuf/flaskdemo:' + label
            demoImage.push()
        }
    }
```

2 - **Create Manifest list** - To create a multi-architecture image is to create a *manifest list* [[6]](https://docs.docker.com/engine/reference/commandline/manifest/). Docker provides a feature called **manifest** which is a virtual image that covers multiple architectures and contains pointers to the real images [[7]](https://developer.ibm.com/linuxonpower/2017/07/27/create-multi-architecture-docker-image/). Now, add another stage outside the parallel branch for creating the manifest list. These commands can be run on any of the agent host labels.
```
    stage('Create Manifest') {
        agent {
            label 'jenkins-slave-ppc64le'
        }
        environment {
            DOCKER_CLI_EXPERIMENTAL='enabled' // Since docker manifest is an experimental feature
        }
        steps {
            script {
                docker.withRegistry('', 'dockerhubcredentials') {
                    sh '''
                        docker manifest create \
                            yussuf/flaskdemo:latest \
                            yussuf/flaskdemo:amd64 \
                            yussuf/flaskdemo:ppc64le
                        docker manifest push yussuf/flaskdemo:latest
                    '''
                }
            }
        }
```

## Conclusion
That's it! We have seen how to:
1. Write a multi-arch Jenkins Pipeline script using Declarative and Scripted syntax.
2. Run the builds inside Docker containers.
3. Make use of Docker Manifest to create multi-arch Docker images.

Full code example can be found at https://github.com/yussufsh/flaskhelloworld/blob/master/Jenkinsfile.

### References:
* [1] https://jenkins.io/doc/book/pipeline/
* [2] https://jenkins.io/doc/book/pipeline/#pipeline-concepts
* [3] https://jenkins.io/doc/book/pipeline/syntax/
* [4] https://jenkins.io/doc/book/pipeline/docker/#building-containers
* [5] https://jenkins.io/doc/book/pipeline/docker/#custom-registry
* [6] https://docs.docker.com/engine/reference/commandline/manifest/
* [7] https://developer.ibm.com/linuxonpower/2017/07/27/create-multi-architecture-docker-image/
* [github] https://github.com/yussufsh/flaskhelloworld