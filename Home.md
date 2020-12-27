# List of workshops and code examples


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
