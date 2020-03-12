## How to start locally workout-rival service
_docker and docker-compose is required!_

If you doesn't have docker installed:
- **Linux way** :
1. apt install docker.io
2. apt install docker-compose
3. sudo systemctl start docker.service
- **Windows way**:
### **Just don't use windows!!!**


***

Starting steps: 
 1. clone git repository
 2. `./scripts/build.sh`
 3. `docker-compose up`\

After that you'll have:
* Swagger -> <http://localhost:8080/swagger-ui.html>
* ArangoDB -> <http://localhost:8529/>
