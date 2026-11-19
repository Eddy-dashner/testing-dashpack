# Dashpack Swagger Demo

A Spring Boot app with one endpoint to try from Swagger UI.

## Run locally

With Java 21 and Maven installed, run:

```sh
mvn spring-boot:run
```

Open <http://localhost:8080> to launch Swagger UI. Select `GET /api/ping`,
then **Try it out** and **Execute**. The response is `{"status":"ok"}`.
The OpenAPI JSON is available at `/v3/api-docs`.

Run `mvn package` to build `target/swagger-demo.jar`. The app listens on
port `8080` by default and accepts a `PORT` environment variable.
