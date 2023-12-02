# List of workshops and code examples
* [REST API workshop](https://github.com/up1/course-springboot-2022/wiki/Workshop-REST-API)
* [Miro board](https://miro.com/app/board/uXjVPRVhZ2c=/?share_link_id=518620886398)


## Past workshops
* [workshop-springboot-20231017](https://github.com/up1/workshop-springboot-20231017)
* [Spring security workshop](https://github.com/up1/demo-spring-security)


### Code coverage with Jacoco + Gradle

Edit in file `build.gradle`
```
plugins {
	id 'jacoco'	
}
jacocoTestReport {
	reports {
		xml.enabled false
		csv.enabled false
		html.destination file("${buildDir}/jacocoHtml")
	}
}
```
