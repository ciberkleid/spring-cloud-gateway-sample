# spring-cloud-gateway-sample

# gateway-demo

Sample project to demonstrate Spring Cloud Gateway.

Each demo is captured in a separate application properties file, starting with [application-demo1.yml](gateway-demo/src/main/resources/demos/application-demo1.yml).

For each demo, review the instructions in the corresponding properties file.

For each demo, you need to stop the gateway application and then restart it using the following command:
```
cd gateway-demo
./mvnw spring-boot:run \
  -Dspring-boot.run.arguments="--spring.config.additional-location=classpath:/demos/" \
  -Dspring-boot.run.profiles=demo1
```

Note that for the Rate Limiting example, you will need an instance of redis:
```
docker run -d --rm --name redis -p 6379:6379 redis
```

You can also run the backend locally (update the uri addresses in the demos to http://localhost)
```shell
docker run -d --rm --name httpbin -p 80:80 kennethreitz/httpbin
```

## Actuator endpoin examples

```shell
http :8080/actuator/gateway/routes | jq
```

Include a route ID:
```shell
http :8080/actuator/gateway/routes/modify_request_body | jq
```

```shell
http :8080/actuator/gateway/globalfilters | jq
```

```shell
http :8080/actuator/gateway/routepredicates | jq
```

```shell
http :8080/actuator/gateway/routefilters | jq
```

```shell
http post :8080/post --raw Hello! | grep data  # Run a request first
http :8080/actuator/metrics/spring.cloud.gateway.requests | jq
```

Include a route ID:
```shell
http post :8080/post --raw Hello! | grep data  # Run a request first
http ":8080/actuator/metrics/spring.cloud.gateway.requests?tag=routeId:modify_request_body" | jq
```

With Circuit Breakers (see demos 6 & 7)
```shell
http ":8080/actuator/metrics/resilience4j.circuitbreaker.state?tag=state:open&tag=name:myCircuitBreaker" | jq
```