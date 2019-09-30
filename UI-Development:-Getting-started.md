# Purpose
Instructions on how to run the NodeJS server (aka UI server) without Kubernetes (k8).

# Why would you want to do this?
* When testing code change, you can avoid redeploying the UI docker container in k8.
* Gives you choice to use different k8 clusters with the same local UI server

# Prerequisites
* NodeJS
* Maven
* kubectl