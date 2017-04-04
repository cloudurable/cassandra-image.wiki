We are looking to create CloudWatch health and metrics support for QBit. 
[QBit, the microservices engine,](https://github.com/advantageous/qbit) already supports health checks and metrics via StatsD and Consul. 

We want to add similar support for CloudWatch. 

The AWS Cloudwatch API is in the [maven public repo](https://search.maven.org/#artifactdetails%7Ccom.amazonaws%7Caws-java-sdk-cloudwatch%7C1.11.113%7Cjar).

The first step is to import it. 


```java
group 'cloudurable'
version '1.0-SNAPSHOT'

apply plugin: 'java'

sourceCompatibility = 1.5

repositories {
    mavenCentral()
}

dependencies {
    testCompile group: 'junit', name: 'junit', version: '4.11'
    compile 'com.amazonaws:aws-java-sdk-cloudwatch:1.11.113'
}

``` 

QBit has an internal health system that can report up to Consul. 
We would like to create an implementation that plugs into QBit but reports up to CloudWatch via [PutAlarm of the CloudWatch Client](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/index.html?com/amazonaws/services/cloudwatch/AmazonCloudWatchClient.html).

We want to use the [AmazonCloudWatchAsync client](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/services/cloudwatch/AbstractAmazonCloudWatchAsync.html)

We have worked with Reakt and the [AWS Async handler before](http://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/handlers/AsyncHandler.html). I think it was for DynamoDB or Kinesis. We should probably have a lib just for Reakt and AWS AsyncHandler. 


We want to use this method of the client. 

#### Put Metric Alarm
```
public Future<PutMetricAlarmResult> putMetricAlarmAsync(PutMetricAlarmRequest request,
                                                        AsyncHandler<PutMetricAlarmRequest,PutMetricAlarmResult> asyncHandler)

```
