# List of workshops and code examples
* [REST API workshop](https://github.com/up1/course-springboot-2022/wiki/Workshop-REST-API)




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
