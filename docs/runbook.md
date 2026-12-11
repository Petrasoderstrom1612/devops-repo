# Runbook

Waypoint is a link-shortening application running in Azure container apps.  
Application's URL: <https://ca-waypoint-petra.lemonsand-94ed1620.swedencentral.azurecontainerapps.io>  
Container app name: ca-waypoint-petra  
Resource group: PetraSoderstrom  
Azure region: Sweden Central  
Container registry: crwaypointpetra.azurecr.io

## Deploy

By pushing changes to the main branch the Github pipeline triggers. Please note, changes to markdown files do not trigger the pipeline. The pipeline first builds and tests the application and then packages it into a docker image and sends it to Azure. It then deploys the application to Azure container apps and checks that it is working. To check the deployment go to Github actions and see if the run was successful by showing green or unsuccessful showing red. To check the app is working, open the application's url.

## Roll back

If you see that a deploy breaks the app, move traffic to the previous working version. To controll the rollback was successful, add /health at the end of the app's url and the endpoint's status will show healthy and the number of the previous version, you can also check the endpoint via terminal by using curl.

## Logs

Go to Azure > Container Apps > ca-waypoint-petra > Monitoring > Log stream > select revision ca-waypoint-petra--0000001 as it has 100% traffic.

## Last tested

Nov 17: I deployed with the steps above, the pipeline run successfuly and showed green. I also tested rollback by redirecting traffic to the previous working revision and checked /health using curl in the terminal.
Dec 11: I checked the endpoint with /health and it showed status healthy.

## Evidence

Nov 17: I rolled back by redirecting 100% of traffic to the previous working revision ca-waypoint-petra--0000001 using CLI in the terminal. After the rollback, I tested /health using curl in the terminal and it showed healthy.

## Why it is built this way

The environment is created using bicep templates from the repository to avoid manual changes in Azure from making the environment inconsistent with the configuration in the repository when trying to recreate it.
Secrets and variables are stored in Github under Actions secrets and variables so they do not get exposed in the repository. This has been checked manually but also secret scanning alerts are enabled in Github to warn would a secret be detected in the repository.
The pipeline uses Open id connect (OIDC) to prove its identity using a temporary token.
Also the principle of least privilege is an additional layer of security would credentials be compromised.
