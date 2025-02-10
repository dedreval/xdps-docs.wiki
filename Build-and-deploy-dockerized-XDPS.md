# Build application using Jenkins
Image is built automatically on code update in repository on branch master.
To build XDPS image manually navigate to https://jenkins.aws.wiley.com/job/CCP/job/build/view/XDPS/job/xdps-app/job/master/
and click Build Now button.

![image](https://github.com/user-attachments/assets/d80da094-bd39-47ad-82fb-f45a30e7b186)

Build result and new application version are here

![image](https://github.com/user-attachments/assets/53eea3da-2f18-4d97-9147-81caed12b8e8)

# Deploy application using Jenkins

To deploy application to **non-prod environment** navigate to https://jenkins.aws.wiley.com/job/CCP/job/deploy/job/deploy-nonprod and

1. Click "Build with Parameters"
2. Select "xdps/xdps-app" from dropdown applications list
3. Select application version (newest by default on the top)
4. Select environment
5. Set "gis" account

Click "Build"

![image](https://github.com/user-attachments/assets/a9194133-9d42-4391-aeb5-0460c98251cd)

Wait for process to finish

![image](https://github.com/user-attachments/assets/66a9b14b-2378-4360-adfa-4f3f7e20332b)

Deployment to **production** environment is the same with form here - https://jenkins.aws.wiley.com/job/CCP/job/deploy/job/deploy-prod

# Build and run XDPS locally

Local testing was done using docker engine installed on WSL. For local build and deployment adjust docker-compose.yaml accordingly - setting database credentials and other environment variables. Navigate to project location and run
```
docker-compose up
```
After build finishes, application will be available at http://localhost:8080/CochraneCMS-web/app