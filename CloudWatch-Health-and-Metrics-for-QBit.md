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

The alarm data has these properties.

#### Alarm properties
```
ActionsEnabled(Boolean) - Indicates whether actions should be executed during any changes to the alarm state.
AlarmDescription(String) - The description of the alarm.
AlarmName(String) - The name for the alarm.
ComparisonOperator(ComparisonOperator) - The arithmetic operation to use when comparing the specified statistic and threshold.
Dimensions(Collection<Dimension> dimensions) - The dimensions for the metric associated with the alarm.
EvaluationPeriods(Integer evaluationPeriods) - The number of periods over which data is compared to the specified threshold.
ExtendedStatistic(String extendedStatistic) - The percentile statistic for the metric associated with the alarm.
InsufficientDataActions(Collection<String>)- The actions to execute when this alarm transitions to the INSUFFICIENT_DATA state from any other state.
MetricName(String) - The name for the metric associated with the alarm.
Namespace(String) - The namespace for the metric associated with the alarm.
OKActions(Collection<String> oKActions) - The actions to execute when this alarm transitions to an OK state from any other state.
Period(Integer period)- The period, in seconds, over which the specified statistic is applied.
Statistic(Statistic Statistic) - The statistic for the metric associated with the alarm, other than percentile.
Threshold(Double threshold) - The value against which the specified statistic is compared.
Unit(StandardUnit unit) - The unit of measure for the statistic.
```

Ok.. This is not what I expected at all. 

Ok for a service health state. 

#### Alarm for health state
```
ActionsEnabled(Boolean) - true
AlarmDescription(String) - "${serviceName} on ${ec2InstanceId} health"
AlarmName(String) - "Health Alarm for ${serviceName} on ${ec2InstanceId}"
AlarmActions(Collection<String) - list of actions ("arn:aws:sns:us-east-1: 111122223333: MyTopic")
ComparisonOperator(ComparisonOperator) - LessThanThreshold 
Dimensions(Collection<Dimension> dimensions) - InstanceId=i-1234, serviceName=Foo
EvaluationPeriods(Integer evaluationPeriods) - 1
ExtendedStatistic(String extendedStatistic) - ?
InsufficientDataActions(Collection<String>)- ?
MetricName(String) - "HealthState"
Namespace(String) - "Service Health" (configurable)
OKActions(Collection<String> oKActions) - ?
Period(Integer period)- 1 second
Statistic(Statistic Statistic) - SampleCount
Threshold(Double threshold) - 1 (if 0 then unhealthy if 1 then healthy)
Unit(StandardUnit unit) - None
```


