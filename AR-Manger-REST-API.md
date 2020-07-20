<img align="right" src="https://github.com/EricVoll/ARbotics/blob/master/Docs/Logo.png" alt="Logo" width="50" height="50"/>
## REST-API
The Documentation for the REST-API is proviede by [Swagger-UI](https://swagger.io/tools/swagger-ui/). 
### SwaggerUI API-Documentation:
Swagger-ui is an open source project to document REST-APIs. The complete configuration of the Webside is provided by a single json config at ```Docker\swagger_config\AR-Manager_swagger_cfg.json```. 
We refer the reader to the documentation Swager-ui for further instructions on how to extend this API-Documentation. 

#### Starting the example applications:
```
cd Docker 
sudo docker-compose up
```
If the images are not build, all images will be build. This might take several minutes.
After successfully running the command the AR-Manager is ready to accept REST requests to start and stop containers.

You should see the following output: 
![alt text](images/ARManager-StartUp.png)

The rest server can be accessed on port 5000 of the local host network.

#### Exploring the API:
By navigating in the Webbrowser of your choice to http://localhost:5001 the Swagger-ui REST-API documentation can be accessed.

TODO Update the cfg file to get clean API TEXT
![alt text](images/REST-Overview.png)

For example to start a new robot navigate to `Instances/POST` and expand the tab. 
Hit the `Try it out` Button to start an instance of the UR5 component.
![alt text](images/REST-Post-Instance.png)

Try it out your self to stop the Instance with the Delete Request or start an addtional UR3.

Swagger-UI is especially hand for documenting REST APIs but not for quick protyping.
For sending REST request without Swagger-UI for protyping we recommend using [Postman](https://www.postman.com/).