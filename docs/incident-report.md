# Incident report

## Timeline

Nov 17, 20:27 - Changes to Github were pushed for running Waypoint in Container Apps deployed by its own pipeline.
I pushed the changes to run Waypoint in Container Apps.
No user impact was identified. The deployment failed before the infrastructure deployment was completed.
I knew there is a risk the pipeline might go red so I kept an eye on the deployment process in Github after push.
The workflow threw red cross (unsuccessful deployment) within a couple of minutes.
I started immediately researching what could be missing and tried to add the ALERT_EMAIL as environment variable.
I ran the pipeline again and this time the pipeline run successfully and returned me green.

## Cause

The push that started the deployment triggered the changes, yet the real cause was that the bicep parameter file was looking for ALERT_EMAIL variable but did not get it. The error showed "2026-11-17T19:28:49.9289424Z ERROR: /home/runner/work/devops-repo/devops-repo/infra/container-apps.bicepparam(9,44) : Error BCP427: Environment variable "ALERT_EMAIL" does not exist and there's no default value set. [https://aka.ms/bicep/core-diagnostics#BCP427]"

## What I am doing about it

I added the missing ALERT_EMAIL environment variable as suggested byt the error message and pushed the pipeline again. The next pipeline run successfully.

## AI support

AI helped me analyze the error and suggested I add the ALERT_EMAIL. It however did not mention it is not sufficient to add it locally. I first assigned the variable without export which did not work. I then used export but got an Authorization Failed error. Adding ALERT_EMAIL as a repository secter solved the problem and came actually as a suggestion after a couple of prompting.

## Explanations ruled out

I had experienced problems during the project work when Docker Desktop set itself into saving mode. Hence, I considered whether Docker could be the cause. Neverheless, I checked and it was active. Also based on the sequence of pipeline steps image was successfully build and pushed to the registry so I ruled out Docker as the problem.

## Improvement, measured

I added ALERT_EMAIL as a Github repository secret and made it available to the existing deployment step in the workflow. The pipeline run unsuccesfully before the change (Commit
53006e0) throwing error BCP427 and successfully after (Commit 3f442b5) without error BCP427.
