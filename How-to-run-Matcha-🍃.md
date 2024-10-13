# This topic is a guideline to run Matcha

## Step 1: Setup Docker
The project need to run with Keycloak and Swagger, so I recommend to setup and run with Docker container, if you already setup Keycloak and Swagger inside your local machine, you can skip this step.

You need to setup environment to run Docker, so there are many different ways to do it, depends on your OS, so I just show some ways here.
### Option 1: Download Docker Desktop
Docker Desktop is good for any OS, like Window or MacOS, so just go to the Docker website to download and install it.

You can download Docker in the original link: https://www.docker.com/products/docker-desktop/

Install it and open Docker Desktop, register and login to your account.
I use MacOS, so this is the Docker Desktop
<img width="1451" alt="Screenshot 2024-10-13 at 10 08 59" src="https://github.com/user-attachments/assets/5c851a3d-ea25-4884-85c0-7cbdc9ac62b3">

### Option 2: Download Rancher Desktop
Rancher Desktop is also a version which supported Docker, Rancher Desktop does not have many functions like Docker Desktop, some features are still in experimental state. But if you want to try it, you can download it in Rancher website:
https://rancherdesktop.io/

My company is not allow me to use the Docker Desktop, so Rancher is another choice, not too good, but still ok.
This is the Rancher Desktop screen:

<img width="910" alt="Screenshot 2024-10-13 at 10 15 52" src="https://github.com/user-attachments/assets/bbff49d0-8c79-4cad-9ee1-39e8c04fdcd4">

### Option 3: Set up WSL in Ubuntu/Linux
If you are using Ubuntu/Linux OS, you can setup WSL and config it to run Docker, I will not cover this here because it has a bit complicate, you can setup it by yourself with some research on the Internet.

Now, go to the next step.

## Step 2: Setup `.env` file
Before run the project, we need to setup the `.env` file, you can create a new `.env` inside project root folder, and setup your configurations, also your credentials. `.env` is already declare in the `.gitignore`, so that file will be not push to Github. We do this for security purpose.

I already created a `.env.sample` inside project root folder, so you can use that structure, copy all the needed variable to your new `.env` file, then add yours configuration.

And example `.env` file:

```
# Postgres
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin
POSTGRES_HOST=postgres
POSTGRES_PORT=5432

SERVER_PORT=80

# Swagger UI
URLS=[{ url: 'http://localhost:8081/product/v3/api-docs', name: 'Product'}]

# Start all service when run docker compose up
COMPOSE_FILE=docker-compose.yml

# ********************* #
# SERVICES
# ********************* #
# Product
PRODUCT_DATASOURCE_URL=jdbc:postgresql://localhost:5432/postgres
PRODUCT_DATA_USERNAME=postgres
PRODUCT_DATA_PASSWORD=123456
```

Ok, so the setup is almost done, ready to run the Matcha 🍃

## Step 3: Run the Matcha 🍃
### - Run Keycloak and Swagger
The project already has Keycloak and Swagger container setup in the `docker-compose.yml`, so you can open project with your IDE and run the `docker-compose.yml` first

I use IntelliJ here:
<img width="1512" alt="Screenshot 2024-10-13 at 10 28 19" src="https://github.com/user-attachments/assets/ee927067-9d50-4f90-9fdd-5662abc1a3ec">

You open `Terminal/Command Prompt` inside the project folder which is depend on your OS, then run `docker compose up` to run the container

<img width="1512" alt="Screenshot 2024-10-13 at 10 30 16" src="https://github.com/user-attachments/assets/8f93f623-fd48-427c-8633-aa05052b7e40">

Then waiting for download the Keycloak, Swagger images and start the containers. This is the screen after container run successfully:
<img width="1512" alt="Screenshot 2024-10-13 at 10 32 05" src="https://github.com/user-attachments/assets/a591ad38-e7e7-405e-8463-59551c6dbf98">

### - Run `sell-bff` and `product`:
Now, you can go to the `sell-bff` module, then run `SellBffApplication`
<img width="1512" alt="Screenshot 2024-10-13 at 10 34 01" src="https://github.com/user-attachments/assets/387b4c53-db25-42d5-b9e8-97516d496148">

Ok, now we almost done here, now you can run the service you want to run, I run `product` here for example:
<img width="1512" alt="Screenshot 2024-10-13 at 10 35 24" src="https://github.com/user-attachments/assets/d4473990-3dc4-4e53-879f-8ecfd83407f7">

### - Check the swagger with APIs
Now you can open your browser: Microsoft Edges, Google Chrome,... and go to the link:
```
http://localhost:8090/swagger-ui/
```
You can see the Swagger UI, with module **Product** on the top right corner
<img width="1515" alt="Screenshot 2024-10-13 at 10 37 58" src="https://github.com/user-attachments/assets/bf46411b-562c-4f8b-a186-ad4f647fce7f">

I already wrote an API `POST Product` here, so you can see it in the Swagger UI, if you have many different APIs here, you will be able to see them all.

- To test the API, you click on the button `Authorize`
<img width="1515" alt="Screenshot 2024-10-13 at 10 40 54" src="https://github.com/user-attachments/assets/729e7a37-de71-4245-be86-3b8e0993c696">

Then, `Authorize` again, it will redirect you to another page to login, you can login with
```
username: admin
password: password
```

<img width="1515" alt="Screenshot 2024-10-13 at 10 41 08" src="https://github.com/user-attachments/assets/eb7c49c0-e63a-46b3-8090-78ebd8dcb47e">

The screen show you are logged in:

<img width="1515" alt="Screenshot 2024-10-13 at 10 42 22" src="https://github.com/user-attachments/assets/c8853621-c55b-4345-b385-1136fc873a02">

Ok, press `close`, and now everything is running, and you can test your API endpoint like using Postman,...

Hopefully, these documents will help you when running this project. Microservices systems are often complex and costly, and at times, you may feel overwhelmed, wondering, "Why do I need to run so many services just for a small feature?" However, this approach provides us with a wealth of new knowledge and valuable experience. Enjoy the journey! 🍃


