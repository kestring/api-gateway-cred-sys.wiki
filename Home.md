Welcome to the api-gateway-cred-sys wiki!

Através desta wiki, escolhi representar as informações dos sistemas :

api-gateway-cred-sys

web-sist-div - https://github.com/kestring/web-sist-div

web-sist-score - https://github.com/kestring/web-sist-score

Link para imagem da representação da arquitetura do sistema
https://drive.google.com/open?id=1u7OzYQXngdtpNyBcGAme7KdersNXs_EV

Base A = PostgreSQL
Base B = MongoDB
Base C = ?

api-gateway-cred-sys = API Gateway
Tenologias : 
 - Java 8
 - spring-boot-starter-parent
 - spring-cloud-dependencies
 - spring-cloud-starter-gateway
 - spring-cloud-starter-netflix-hystrix
 - spring-cloud-starter-contract-stub-runner

Serviço A = web-sist-div
Tenologias : 
 - Java 8
 - spring-boot-starter-parent
 - spring-boot-starter-data-rest
 - spring-boot-starter-data-jpa
 - postgresql

Serviço B = web-sist-score
Tenologias : 
 - Java 8
 - spring-boot-starter-parent
 - spring-boot-starter-data-rest
 - spring-boot-starter-data-mongodb

Serviço C = ?
