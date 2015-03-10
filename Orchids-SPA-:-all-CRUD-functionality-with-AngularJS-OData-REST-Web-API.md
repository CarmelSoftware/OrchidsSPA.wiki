# Orchids SPA
An AngularJS Single Page App connected to an OData RESTful Web API, featuring all CRUD functionality

Short Description:
This Single Page Application (SPA) is designed for connecting to an OData RESTful WEB API , and can also be placed inside an MVC Asp.Net application
by Carmel Schvartzman [The MVC Club](http://themvcclub.blogspot.co.il/)
---------------------------------------------------------------------- 


IN DEPTH DESCRIPTION :


1) This SPA app is built on the AngularJS javascript framework, and connects to an OData WebAPI 
built on an .Net MVC WebApiController

2) The OData WebAPI v4.0 preserves data in XML files

3) The data is fetched by the Web API REST web service through a Data Repository

4) All style design is based on the Twitter Bootstrap

![SPA with CRUD Functionality](http://s2.subirimagenes.com/imagen/9315950spa.png)

This Single Page App (SPA) features:

############################################################################################################################
A) AngularJS Single Page App (SPA)  supporting all CRUD functionality:

  	  http://carmelwebapi.somee.com/AngularJS/OrchidsSPA.html



############################################################################################################################
B) WebAPI:  "OrchidsWebAPIController" : ApiController    
        - database = XML file - OData RESTful  
		- RETURNS : XML(get)/JSON(post - patch - delete)
        - supplies JSON data to :
		     

	             1) Ajax enabled web page :  http://carmelwebapi.somee.com/
	             2) AngularJS SPA App :      http://carmelwebapi.somee.com/AngularJS/OrchidsSPA.html     
	             

		- OData protocol call samples:

    http://carmelwebapi.somee.com/WebAPI/OrchidsWebAPI/?$skip=2&$top=3
    http://carmelwebapi.somee.com/WebAPI/OrchidsWebAPI



You can build this SPA App in 30 minutes , as is explained at the following Tutorial:
[http://themvcclub.blogspot.com/2015/03/how-design-angularjs-spa-with-crud-operations-OData-RESTful-WebAPI.html](http://themvcclub.blogspot.com/2015/03/how-design-angularjs-spa-with-crud-operations-OData-RESTful-WebAPI.html)

At this other article I explain more in-depth this SPA application:
[http://angularjsclub.blogspot.com/2015/02/Create-AngularJS-SPA-with-all-CRUD-functionality-connected-OData-RESTful-WebAPI-service.html](http://angularjsclub.blogspot.com/2015/02/Create-AngularJS-SPA-with-all-CRUD-functionality-connected-OData-RESTful-WebAPI-service.html)
##########################################################################################################################
Some snapshots:

![SPA 1](http://carmelwebapi.somee.com/IMAGES/HTTP%20DELETE%201.PNG)
![SPA with CRUD Functionality](http://s2.subirimagenes.com/imagen/9315950spa.png)

SPA Delete View:

![SPA Delete View](http://carmelwebapi.somee.com/IMAGES/HTTP%20DELETE%20VIEW.PNG)
![SPA Delete View](http://s2.subirimagenes.com/imagen/9315951httpdeleteview.png)

SPA Edit View:

![SPA Edit View](http://carmelwebapi.somee.com/IMAGES/HTTP%20PATCH%20EDIT.PNG)
![SPA Edit View](http://s2.subirimagenes.com/imagen/9315928http-patch-edit.png)
![SPA HTTP PATCH](http://s2.subirimagenes.com/imagen/9315940httppatch.png)

SPA Create View:

![Create View](http://carmelwebapi.somee.com/IMAGES/HTTP%20POST%20ADD.PNG)
![Adding a New Item](http://s2.subirimagenes.com/imagen/9315944httppost.png)
![HTTP POST](http://s2.subirimagenes.com/imagen/9315948httppostadd.png)
