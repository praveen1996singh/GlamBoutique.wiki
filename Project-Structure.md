
![image](https://github.com/praveen1996singh/GlamBoutique/assets/98014981/e2686e56-a333-44a7-aea3-7a1c0175014d)


To achieve above project structure used below commands:
###    Step 1.Create the repository on GitHub:
        * Go to GitHub and create a new repository named GlamBoutique.
        * Clone the repository locally
       git clone https://github.com/your-username/GlamBoutique.git
       cd GlamBoutique
###    Step 2: Create the Directory Structure 
       ### Create the main directories:
       mkdir -p backend/{config-server,discovery-server,api-gateway,user-service,product-service,order-service,inventory-service,cart-service,payment- service,notification-service,review-service}
       mkdir -p frontend/glamboutique-ui
       mkdir -p docker/Dockerfiles
       mkdir -p kubernetes/{deployment,services}
       mkdir -p monitoring/{elk,prometheus}
       mkdir -p docs
    ### Create placeholder files to ensure directories are tracked by Git:
      touch backend/config-server/.gitkeep
      touch backend/discovery-server/.gitkeep
      touch backend/api-gateway/.gitkeep
      touch backend/user-service/.gitkeep
      touch backend/product-service/.gitkeep
      touch backend/order-service/.gitkeep
      touch backend/inventory-service/.gitkeep
      touch backend/cart-service/.gitkeep
      touch backend/payment-service/.gitkeep
      touch backend/notification-service/.gitkeep
      touch backend/review-service/.gitkeep
      touch frontend/glamboutique-ui/.gitkeep
      touch docker/docker-compose.yml
      touch docker/Dockerfiles/.gitkeep
      touch kubernetes/deployment/.gitkeep
      touch kubernetes/services/.gitkeep
      touch monitoring/elk/.gitkeep
      touch monitoring/prometheus/.gitkeep
      touch docs/README.md
##  Step 3: Add, Commit, and Push to GitHub

   ### Stage the files for commit:
    git add .
  ### Commit the changes:
   git commit -m "Initial project structure setup"
   ### Push the changes to GitHub:
   git push origin main
 




