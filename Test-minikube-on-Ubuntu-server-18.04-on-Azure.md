Welcome to the Kubernetes wiki!
I installed minikube by following the steps in the following links:

https://gist.github.com/gonzaloplaza/f62fdcfdb6aac3d15a0fe0d750715729
https://matthewpalmer.net/kubernetes-app-developer/articles/install-kubernetes-ubuntu-tutorial.html
Then run the following commands to deploy a echoserver image application with port 8080. It is a simple HTTP server. 

$ sudo kubectl run hello-minikube --image=gcr.io/google_containers/echoserver:1.4 --port=8080
$ sudo kubectl expose deployment hello-minikube --type=NodePort

Then run curl with I to test this application.

azureuser@myubuntu:~$ sudo  curl -I http://192.168.49.2:31080
HTTP/1.1 200 OK
Date: Thu, 17 Dec 2020 09:07:56 GMT
Content-Type: text/plain
Connection: keep-alive
Server: echoserver
