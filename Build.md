采用JDK 8 编译构建
# Maven构建
```Shell
git clone https://github.com/baidu/starlight.git/  
#Build starlight-all
mvn clean install --file starlight/pom.xml
#Build starlight-starter
mvn clean install --file spring-cloud-starter-baidu-starlight/pom.xml  
```