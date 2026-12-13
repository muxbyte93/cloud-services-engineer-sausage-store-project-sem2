# Sausage Store

![image](https://user-images.githubusercontent.com/9394918/121517767-69db8a80-c9f8-11eb-835a-e98ca07fd995.png)


## Technologies used

* Frontend – TypeScript, Angular.
* Backend  – Java 16, Spring Boot, Spring Data.
* Database – H2.

## Installation guide
### Backend

Install Java 16 and maven and run:

```bash
cd backend
mvn package
cd target
java -jar sausage-store-0.0.1-SNAPSHOT.jar
```

### Frontend

Install NodeJS and npm on your computer and run:

```bash
cd frontend
npm install
npm run build
npm install -g http-server
sudo http-server ./dist/frontend/ -p 80 --proxy http://localhost:8080
```

Then open your browser and go to [http://localhost](http://localhost)

## Kubernetes credential configuration

Create or provision these Secrets in the target namespace before installing or upgrading the chart:
- sausage-vault-credentials: token
- sausage-postgres-credentials: POSTGRES_PASSWORD
- sausage-mongodb-credentials: MONGO_INITDB_ROOT_PASSWORD
- sausage-report-credentials: env (the MongoDB connection URI)

The names are configurable through the chart values. Do not put credential values in Git or in Helm values. The workflow checks that the default Secrets exist before upgrading. Rotate existing database passwords and Vault tokens in their actual services separately; changing a Pod environment does not rotate passwords stored in a persistent database. Existing releases need this migration before the next deployment.

Validate locally with helm lint sausage-store-chart and helm template demo sausage-store-chart. These commands do not contact a Kubernetes cluster. The older hardcoded credentials remain in retained Git history and must not be used.
