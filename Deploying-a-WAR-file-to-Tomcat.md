This page talks about the _wardeploy_ deployment mechanism for deploying WAR files to [Azure Web Apps](https://docs.microsoft.com/en-us/azure/app-service/) running Tomcat.

# Why _wardeploy_
There are multiple ways to deploy a WAR (Web Application Arhcive) file to an Azure Web App running Tomcat, but the most common one is to use FTP to (drop the WAR file)[https://docs.microsoft.com/en-us/azure/app-service/web-sites-java-add-app] in the `/home/site/wwwroot/webapps` directory. When Tomcat detects the presence of a new WAR file, it unpacks it and loads the web application from the directory the WAR file was unpacked to.

This works great when you have an Azure Web App that isn't [scaled out](https://docs.microsoft.com/en-us/azure/monitoring-and-diagnostics/insights-how-to-scale). When 

# How to use _wardeploy_

## Using bash

## Using Powershell

# How does _wardeploy_ work

