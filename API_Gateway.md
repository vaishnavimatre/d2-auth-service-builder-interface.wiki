   **  What is Api Gateway?**

 	* An  Api Stands for application Program  Interface . 
	* It is a set of Introduction ,Protocols , and tools for Building Software applications .it specifies how software components should interact .
	*  The Api Gateway is a server. It is a single entry point into a system .  API Gateway encapsulates the Internal system architecture .
	* It also has other responsibilities such as authentication, monitoring ,load balancing ,caching ,request shaping and management ,static response 
         handling .
	* The API Gateway handles the request in one of the two ways:
o	It Routed the requests to the appropriate service .
o	Fanning out a request to multiple services.


**_Why We Need It _**
   
   * The primary function of an API gateway is to route and transmit client requests to the appropriate back-end services. They also provide other 
         capabilities, such as security, rate limit, caching, request/response transformation, monetization, and load balancing.
   * API gateways can also aggregate multiple API calls into one, reducing the complexity and number of connections made by applications. This can 
        improve the overall API system’s performance.
  *  API gateway can provide observability into API traffic and performance, contributing to critical debugging and troubleshooting insight. API gateways 
        facilitate a direct API observation system that allows API traffic to be passively logged, traced, and monitored. This enables businesses and 
        engineering teams to better understand how APIs isolate and remediate potential performance and security issues before they become customer 
       problems.

 ** How it can Implement for Routing **

    * Routes direct incoming API requests to backend resources. Routes consist of two parts: an HTTP method and a resource path—for example, GET 
        /pets. You can define specific HTTP methods for your route. Or, you can use the ANY method to match all methods that you haven't defined for a 
        resource. You can create a $default route that acts as a catch-all for requests that don’t match any other route

     * When a client sends an API request, API Gateway first determines which stage to route the request to. If the request explicitly matches a stage, 
        API Gateway sends the request to that stage. If no stage fully matches the request, API Gateway sends the request to the $default stage. If 
       there's no $default stage, then the API returns {"message":"Not Found"} and does not generate CloudWatch logs.

	After selecting a stage, API Gateway selects a route. API Gateway selects the route with the most-specific match, using the following priorities:
  •     Full match for a route and method.
	Match for a route and method with a greedy path variable ({proxy+}).
	The $default route.
	If no routes match a request, API Gateway returns {"message":"Not Found"} to the client.
	For example, consider an API with a $default stage and the following example routes:
        GET /pets/dog/1
        GET /pets/dog/{id}
        GET /pets/{proxy+}
        ANY /{proxy+}
        $default


