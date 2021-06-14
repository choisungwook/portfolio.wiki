
# 예제1 helloworld
* busybox 이미지 사용
```groovy
def label = "mypod-${UUID.randomUUID().toString()}"

podTemplate(label: label, containers: [
    containerTemplate(name: 'busybox', image: 'busybox:stable', ttyEnabled: true, command: 'cat'),
  ]) {
 
    node(label) {
        stage('Get a Maven project') {
            container('busybox') {
                sh 'echo helloworld'
            }
        }
    }
}
````