Welcome to the VacationDestinations-main wiki!

1. mvn clean package (build, test and package the application) using maven goals.


![image](https://github.com/user-attachments/assets/0304e836-c93b-4bfd-a0b2-1c476694c8ab)

2. Locally run the springboot application using build JAR file. command: java -jar 

![image](https://github.com/user-attachments/assets/52afc162-148a-49ec-ba45-0347d7e3e5af)

3. Access the application at http://localhost:8080.

![image](https://github.com/user-attachments/assets/04e286a4-5b24-4698-8d41-9ff50266fa38)

4. Run the application using Maven command: ./mvnw spring-boot:run

![image](https://github.com/user-attachments/assets/d8e87426-193a-4e67-ab46-c196872646bd)

5. Run the application using docker container

- Build the docker image. command- docker build -t image name . ( Here . reperesents dockerfile destination which is in my case current directory)

![image](https://github.com/user-attachments/assets/2b875d71-ac89-4512-8c13-92c333f03316)


Tag and push the docker image :

docker tag image_name Dockerhubusername/image_name:tag
docker push Dockerhubusername/image_name:tag

![image](https://github.com/user-attachments/assets/772906a2-d54c-45d7-a45b-d4a13e07002f)

Run the docker container

![image](https://github.com/user-attachments/assets/92beec4f-d0e0-4f52-b71c-75a9a2bf188f)

![image](https://github.com/user-attachments/assets/cf22ca19-c769-4242-9890-a503ff2f44d6)

![image](https://github.com/user-attachments/assets/66dd0eff-4d84-4fe2-beef-dbbaa6f6baf7)

6. Deploy the application k8s cluster and access it using github actions

![image](https://github.com/user-attachments/assets/5ba0281e-8ffa-41c1-945a-8b7d437f9c80)


