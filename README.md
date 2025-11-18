# Prometheus + Grafana Monitoring Example

This project demonstrates how to monitor a simple Python web app using Prometheus and Grafana, all running in Docker containers.

![Grafana Dashboard Example](./grafana.png)

## Components
- **app**: A simple Flask app exposing Prometheus metrics at `/metrics`.
- **Prometheus**: Scrapes metrics from the app.
- **Grafana**: Visualizes metrics from Prometheus.

## Prerequisites
- [Docker](https://www.docker.com/) and [Docker Compose](https://docs.docker.com/compose/) installed.

## Usage

1. **Build and start all services:**
   ```sh
   docker-compose up --build
   ```

2. **Access the services:**
   - App: [http://localhost:8000](http://localhost:8000)
   - Prometheus: [http://localhost:9090](http://localhost:9090)
   - Grafana: [http://localhost:3000](http://localhost:3000) (login: `admin` / `admin`)

3. **Add Prometheus as a data source in Grafana:**
   - URL: `http://prometheus:9090`

4. **Create a dashboard:**
   - Example metric: `app_requests_total`

## Stopping the stack
```sh
docker-compose down
```

---

Replace or extend the sample app and metrics as needed for your use case.
