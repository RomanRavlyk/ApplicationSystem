# TicketManagementSystem

TechStack: 
- **Django**
- **PostgreSQL**
- **Docker**

A Django application for managing support tickets with role-based permissions, authentication, and containerized deployment.  
Data is stored in **PostgreSQL** via Django ORM, and the project is fully containerized using **Docker** and **Docker Compose**.

## Features
- JWT Authentication (SimpleJWT)
- CRUD operations for tickets, comments, and support marks
- 3 permission levels: **user / support / admin**
  - Support & admin → CRUD marks  
  - Admin & user → CRUD tickets (support can only retrieve)  
  - Access restrictions for foreign tickets/marks  
- 130+ automated tests using `rest_framework.test`
- Custom permissions and serializers
- PostgreSQL database integration
- Dockerized server and database

## Planned Improvements
- **Redis** for message brokering  
- **Celery** for asynchronous task processing  
- **Nginx** as a reverse proxy and load balancer  
- **GitHub Actions** for CI/CD integration  
---

# Installation and Startup

---
1. **Clone the repository:**

    ```bash
       git clone https://github.com/RomanRavlyk/TicketManagementSystem.git
    ```   
---
2. **Install Docker:**

    Download Docker Desktop from the official website:  
    [https://www.docker.com/products/docker-desktop/](https://www.docker.com/products/docker-desktop/)

---
3. **Configure the environment:**

    Create a .env file in the project root and add your database connection information:  
    `DB_ENGINE=django.db.backends.postgresql`  
     `DB_NAME=yourdb`  
`  DB_USER=youruser`  
`  DB_PASSWORD=tourpassword`  
`  DB_HOST=db`

    `  DB_PORT=5432`  
    `  SECRET_KEY=your_secret_key`  
    `  DEBUG=False`  

---
4. **Execute project**  
    Build container images
    ```bash
        docker compose build
    ```
   Start containers
    ```bash
        docker compose up
    ```
---
5. **Create superuser**
   
   Enter in Django container
   ```bash
       docker exec -it <your django container id> /bin/bash
   ```
   Run migrations
   ```bash
       python manage.py migrate
   ```    
        
---
6. **Access API:**  
Open postman and use these endpoints:
   - http://127.0.0.1:8000/api/users/
   - http://127.0.0.1:8000//api/users/token/
   - http://127.0.0.1:8000/api/tickets/user/
   - http://127.0.0.1:8000/api/tickets/admin/
   - http://127.0.0.1:8000/api/tickets/support/
   - http://127.0.0.1:8000/api/tickets/support/ticker_id/marks/
   - http://127.0.0.1:8000/api/tickets/user/ticket_id/comments/
   - http://127.0.0.1:8000/api/tickets/admin/ticket_id/comments/
    