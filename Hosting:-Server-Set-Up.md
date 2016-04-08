
***
We used the following two tutorials in the creation of the server
https://getcarina.com/docs/getting-started/getting-started-on-carina/
https://getcarina.com/docs/tutorials/develop-a-python-web-application/

We used two Carina clusters on which to host our website: one for the master branch and one for the development branch. Since both of the clusters are based on the exact same python web application, the only difference in the build command was sourcing a different docker environment file. After sourcing docker.env, the images would be built for the app and then pushed onto the cluster. Running a docker-compose command would then create or recreate the web application. Finally we would check what the ip address of the cluster was in make sure that the commands ran successfully and in order to view the development build online. The master build ip address is the one pointed to by the domain sweography.me. The following excerpt from the makefile are the exact commands we used. 

```
build_master:   
    source docker_source/master/docker.env && make build  
  
build_dev:    
    source docker_source/dev/docker.env && make build    

build:    
     docker build -t nathanbain314/sweography_app app     
     docker push nathanbain314/sweography_app    
     docker build -t nathanbain314/sweography_lb lb    
     docker push nathanbain314/sweography_lb  
     docker build -t nathanbain314/sweography_db db   
     docker push nathanbain314/sweography_db   
     docker-compose --file docker-compose-prod.yml up -d    
     docker port sweography_lb 80
```