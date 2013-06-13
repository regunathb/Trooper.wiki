The Trooper Services Web Console is a web-based console available to primarily monitor services. It can be used to view various metrics relating to the deployed services. Also, it can be used to test the services by supplying an XML file of service request. It displays a service response as an XML. Note that this console is enabled only when the Trooper runtime is started in `server` mode in `bootstrap.xml`

The features available on this console as illustrated on this page. 

* The home page of the web-console is available at `http://<server host>:8184/services` when the Trooper Service profile runtime is started. It displays all services that are deployed. It also displays the various metrics regarding the services. A JSON version of this page is available by appending .json at the end of the URL 
![Services listing](https://github.com/regunathb/Trooper/raw/master/docs/services%20listing.png)

* The configuration page can be used to view, modify, or test services. 
![Configuration Home](https://raw.github.com/regunathb/Trooper/master/docs/Services%20configuration.png)
![View Configuration](https://raw.github.com/regunathb/Trooper/master/docs/Service%20config.png)
![Edit Configuration](https://raw.github.com/regunathb/Trooper/master/docs/Service%20modify.png)

* The Services testing page allows testing of services by giving an XML input. The output response is displayed in an XML format
![Services testing](https://github.com/regunathb/Trooper/raw/master/docs/services%20testing%20page.png)
![Service response](https://github.com/regunathb/Trooper/raw/master/docs/services%20response.png)