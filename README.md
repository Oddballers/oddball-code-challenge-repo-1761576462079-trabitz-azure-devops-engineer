# oddball-code-challenge-repo-1761576462079-trabitz-azure-devops-engineer

# Coding Challenge

## Problem Description
Sam, welcome to your coding challenge for the Azure Devops Engineer position. This task is designed to test your skills at an intermediate level. You will work with Azure Container Registry, a Docker application, and Terraform for infrastructure as code (IaC).

## Requirements
- Create a Docker application that pulls an image from Azure Container Registry.
- Write a Terraform script to deploy the Docker application on Azure.
- Ensure the Docker application includes intentional errors for testing purposes.
- Validate the Docker setup and deployment process using Azure DevOps pipelines.

## Technical Specifications  
- Use Azure Container Registry for storing your Docker images.
- Implement a basic web application in Docker that serves a "Hello World" message.
- Use Terraform to define the infrastructure required to host the Docker container on Azure.
- The solution must be completable in 90 minutes.

## Starter Files

### File 1: `Dockerfile`
```dockerfile
FROM node:14

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["node", "server.js"]
```

### File 2: `server.js`  
```javascript
const http = require('http');

const hostname = '0.0.0.0';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log('Server running at http://0.0.0.0:3000/'); 
});
```

### File 3: `main.tf`
```hcl
provider "azurerm" {
  features {}
}

resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_container_registry" "example" {
  name                = "exampleregistry123"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  sku                 = "Basic"
  admin_enabled       = true
}

resource "azurerm_linux_web_app" "example" {
  name                = "example-app"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  service_plan_id     = azurerm_service_plan.example.id

  app_settings = {
    "WEBSITES_CONTAINER_IMAGE" = "${azurerm_container_registry.example.login_server}/myapp:latest"
  }
}
```

## Sample Data
No additional sample data is required for this challenge.

## Evaluation Criteria
- Correctness of the Docker application and its deployment.
- Proper use of Terraform to provision resources in Azure.
- Ability to identify and fix intentional bugs in the provided code.
- Clarity and organization of the codebase.

## Submission Instructions
Please submit your solution as a ZIP file containing the modified starter files. Ensure all required files are included, and the solution is ready to be deployed on Azure.