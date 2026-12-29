FROM eclipse-temurin:17-jdk-alpine AS build

WORKDIR /workspace/app

COPY . .

RUN ./mvnw -pl order-service -am clean package -DskipTests

RUN mkdir -p order-service/target/dependency && \
    cd order-service/target/dependency && \
    jar -xf ../*.jar

FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

ARG DEPENDENCY=/workspace/app/order-service/target/dependency

COPY --from=build ${DEPENDENCY}/BOOT-INF/lib ./lib
COPY --from=build ${DEPENDENCY}/META-INF ./META-INF
COPY --from=build ${DEPENDENCY}/BOOT-INF/classes ./

ENTRYPOINT ["java", "-cp", ".:lib/*", "com.shopsphere.order.OrderServiceApplication"]