Service Endpoints for API Process services:

Topic 1 & 2 (Services)
- Roofer Online , https://processes.staging.roofer-online.nl/ogcapi
- (GeoLabs) ZOO-Project (OGC API - Processes - Part 1: Core): https://host1.tb.geonovum.geolabs.fr/ogc-api/
- Geonovum APi Kennissessie: https://ogcapi.delathouwer.me/geonovum/v1

Topic 3 (Clients)
- IMAGEM, https://nldt.imagem.nl/ (Sign-up, Create new / edit digital twin, OGC api's on sidebar on the left, add your own OGC api's) (E-mails are not working, Kevin will activated accounts manually)
- Breinstein, https://oap.178.105.33.246.sslip.io/, this is the client without the relay yet so CORS headers of the processes have to be set up



Topic 4 (Recepten)
collaborAll:
[https://api.alpha.antcde.io/api/2.0/webhook/projects/b4d54e2c-be84-45aa-ad40-14fbf10f8042/triggers/dispatch/ogcapi](https://api.alpha.antcde.io/api/2.0/webhook/projects/b4d54e2c-be84-45aa-ad40-14fbf10f8042/triggers/dispatch/ogcapi/processes)[/processes](https://api.alpha.antcde.io/api/2.0/webhook/projects/b4d54e2c-be84-45aa-ad40-14fbf10f8042/triggers/dispatch/ogcapi/processes)

Future Insight thing:
https://nldt-tb2.clearly.app/ (click Geonovum Testbed in the app bar)
Go to the recipes catalog on the left sidebar
Choose a 'Playground X' recipe and Edit the recipe definition (CWL)
https://nldt-tb2.clearly.app/#/recipes/<recipe_name_here>/edit/orchestrator
Validate and then Save the recipe
Go to "recipe wizard" for that recipe an
https://nldt-tb2.clearly.app/#/recipes/<recipe_name_here>/wizard
Go through the steps (i.e. Review and Excecute)
"Execute Recipe" in the Status tab.

Please don't touch Playground 1 and 2, since we're working on that.


Breakouts:
    
Comments
    - Recepten: Arazzo: PoS
    - Client: A web client for OGC API Processes requires the Processes server to set up CORS headers. This is not required by the spec, so the workaround is using a relay as a proxy.
    - openEO: definition for orchestration. a process can only have 1 output (for binding purposes?)
    
    
Compliance:
https://tf.delathouwer.me/teamengine
https://tp.delathouwer.me/teamengine
        
 Linter:
 https://geonovum.github.io/ogc-checker
        
        https://documentation.dataspace.copernicus.eu/Applications/WebEditor.html
        
Gérald FENOY (GeoLabs): https://github.com/ZOO-Project/ZOO-Project/blob/main/.gith... | [Testbed2026Ph2] PlugFest | Microsoft Teams
        
https://openeo.dataspace.copernicus.eu/

https://zoo-project.github.io/slides/FOSS4G-2026/#/20 (screenshot of Galaxy. UI for Processes workflow)


sample implementation of a OGC API Process server (with UI) that loads CityGML validation profiles from a register and validates data against it: https://github.com/ogcincubator/chek-data-completeness

Example of Catalog with Application Packages: https://iliad-registry.inesctec.pt/ (inspiration for a catalog for Processes) (they are using the ZOO-Project-DRU to handle execution of processes on this platform)