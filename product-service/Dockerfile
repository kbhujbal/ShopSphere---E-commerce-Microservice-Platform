FROM eclipse-temurin:17-jdk-alpine as builder
WORKDIR /app
COPY . .

RUN ./mvnw -pl product-service -am clean package -DskipTests
RUN mkdir -p product-service/target/dependency && \
    (cd product-service/target/dependency; jar -xf ../*.jar)

FROM eclipse-temurin:17-jre-alpine
VOLUME /tmp
ARG DEPENDENCY=/app/product-service/target/dependency
COPY --from=builder ${DEPENDENCY}/BOOT-INF/lib /app/lib
COPY --from=builder ${DEPENDENCY}/META-INF /app/META-INF
COPY --from=builder ${DEPENDENCY}/BOOT-INF/classes /app
COPY --from=builder /app/product-service/target/*.jar app.jar
ENTRYPOINT ["java","-cp","app:app/lib/*","com.shopsphere.product.ProductServiceApplication"] 