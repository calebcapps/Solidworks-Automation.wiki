## Welcome to the Solidworks Automation wiki!

This wiki is used to document both general Solidworks API practices as well as document how projects developed under this repository have been developed. Links to external references are included to help the reader both improve their knowledge of both the Solidworks API and general coding as applicable.

## Getting Started
**Resources**
* Codestack.net - [Getting started: Developing applications with SOLIDWORKS API](https://www.codestack.net/solidworks-api/getting-started/)
* [xcad.net - getting started with xCAD framework for add-ins](https://xcad.xarial.com/extensions/)

**Learning about API Commands**

All of the available commands for the Solidworks API can be found using the API Help page built directly into Solidworks. The API Help page can be found by clicking _Help_, then _API Help_(see figure 1 below)

![image](https://user-images.githubusercontent.com/96546040/148426550-6b40db73-6db5-4e94-8b88-c3d2e51b618f.png)
**Figure 1:** API Help Location


## About Solidworks Macros and Add-ins
Solidworks macros are user-written functions that run within the Solidworks environment. The primary difference between a Solidworks macro and add-in lies in the scope of available functions and integration into Solidworks. Macros created by a user run as a script when prompted by the user and cannot utilize the property manager task pane for user input. In contrast, Solidworks add-ins run internally within Solidworks and can be run just as any other feature within Solidworks.


