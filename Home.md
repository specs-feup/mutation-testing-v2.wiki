# Instalation 

Para a execução da tool basta efetuar a instalação do PostgreSQL, Android Studio e IntelliJ. 

## [PostgreSQL](https://www.postgresql.org/)
Instalação normal incluindo o pgAdmin, que permite ter uma UI sobre a BD.

![image](https://github.com/specs-feup/mutation-testing-v2/assets/52453479/89df05fd-7c04-4c42-a2be-7311b1c14932)


## [Android Studio](https://developer.android.com/studio)
Deve ser instalado o Android Studio e o Android Virtual Device.

![image](https://github.com/specs-feup/mutation-testing-v2/assets/52453479/79aa8535-f331-4a2b-8c39-476c953e2143)

![image](https://github.com/specs-feup/mutation-testing-v2/assets/52453479/aa8ee7af-a2ee-43f6-a5d2-7e16d2b3a9f8)

![image](https://github.com/specs-feup/mutation-testing-v2/assets/52453479/c1ef705e-272a-4e8a-a34e-923825f9e8d7)


## [IntelliJ](https://www.jetbrains.com/idea/)
Instalação normal (next->next->finish).

# Setup
Será necessario fazer a alteração do ficheiro de config presente [aqui](https://github.com/specs-feup/mutation-testing-v2/blob/main/Mutation_Testing_Backend/src/main/resources/application.properties).

A porta onde a aplicação será executada por default é a 8080, pelo que os pedidos terão de ser feitos ao url localhost:8080/
```
server.port=8080
```

A base de dados deve estar na porta default com o username e password a escolha.
```
spring.datasource.url=jdbc:postgresql://localhost/kadabra
spring.datasource.username=postgres
spring.datasource.password=kadabra2023
```

A propriedade ```spring.jpa.hibernate.ddl-auto``` deverá ser alterada respetivamente para create-drop ou update, consuante seja pretendito uma execução com a base de dados limpa ou com os dados a serem presistidos para futuras execuções.
```
spring.jpa.hibernate.ddl-auto=create-drop
spring.jpa.hibernate.ddl-auto=update
```

Por default, as classes do spring estão apenas em ERRO, mas podem ser mudadas para outro log level. Da mesma forma as classes org.feup estão por default em INFO, podendo ser alteradas por exemplo para DEBUG.
```
logging.level.root=ERROR
logging.level.org.feup=INFO
logging.path=logs/Log_File_ ${current.date.time}.log
```

Os caminhos devem ser alterados consuante os caminhos na maquina em que a aplicação está a ser executada. 
```
pathToStoreProjects=/home/david/Desktop/Projects
pathToKadabraIncludes=/home/david/Desktop/mutation-testing-v2/Kadabra/javascript
pathToKadabraEntryPoint=/home/david/Desktop/mutation-testing-v2/Kadabra/javascript/Main.js
```

Deve ser colocado o caminho para o Android SDK que foi criado durante a instalação do Android Studio.
```
skdPath = /home/david/Android/Sdk
```

# Execução

