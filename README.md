                                                 Steps to create this project 
                                        1- server         
first i start a server i use local linux server using Virtual box
                                       2- installation and setting up minikube cluster 
 I install kubectl (which tell kubernetes what to do ) 
 I install docker after kubectl which is the driver ( that is the backend to manage the minikube cluster 
 I install minikube and then start the minikube that create my cluster 
                                        3-deploying 
After starting the minikube i enable ingress controler that is used to manage my http traffic outside the cluster 
then i made a deployment yaml file ( with the help of which i am able to manage my cluster ) then i made service yaml file that is used to give stable connection to my apllication 
then i set ingress rule which is used to check the request and forward it to correct destination 
after that i apply all the files 
after that i edit my /etc/hosts file (this step is imp coz my dns dont exits publically so by doing this i manually tell my browser to pint out to my application whenever i type that address)
                                                          commands that i used 
to install kubectl :- curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
to give excutable permissions :-chmod +x kubectl 
sudo mv kubectl /usr/local/bin/
to check kubectl is installed or not :-kubectl version --client 
install docker :- sudo apt-get install docker.io 
to intstall and set up minikube cluster
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
to check mini kube cluster is install correctly or not -minikube version
to start a minikube cluster - minikube start 
to addon and enable ingress controller:- minikube addons enable ingress
to made yaml file :-vim nginx.yaml 
to apply yaml file - kubectl apply -f nfinx.yaml
to add host file vim /etc/hosts 
to access application - http://nginx.local
