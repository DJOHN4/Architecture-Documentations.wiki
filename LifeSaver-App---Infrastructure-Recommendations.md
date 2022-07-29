autoscaling.config
- aws:autoscaling:launchconfiguration
> * Deprecated InstanceType property used 
> > * (R) remove it
> * Missing SecurityGroups 
> > * (R) Provide a custom security group instead of using default SG.
> * Missing RootVolumeType 
> > * (R) Provide gp3 value instead of default gp2.
> * Missing RootVolumeSize 
> > * (Q) Is 8 GB root volume enough?
> * Missing IamInstanceProfile. 
> > * (R) Add aws-elasticbeanstalk-ec2-role
> * Missing SSH key name. 
> > * (R) Add aws-eb
> * Missing MonitoringInterval. 
> > * (R) Add 5 minute or 1 minute for enhanced monitoring. detailed monitroing will cost more money
> * The SSHSourceRestriction is open to public. 
> > * (R) Restrict the source IP.

- aws:autoscaling:trigger (Alarm)
> * An alarm is triggered to invoke scaling policy if the average CPU is less than 15 (scale in) and more than 25 (scale out).
> > * (R) the alarm is triggered for every minute, which increase noise. The EC2 does not have detailed monitoring and metrics are pushed for every 5 min. The alarm should be configured to trigger when 2 out of 3 is breached. In the application it would be 15 min, since we do not have per minute metrics.
- aws:autoscaling:asg
•	Cooldown property is set to 1 min. (R) 1 min may be too low to see the scaling changes. Suggest to set the time required for AWS to start an instance and application. Do not have the metrics on how much time required for the application start. The deployment policy set the time out to 4 min, which the time required for application to start.
- aws:autoscaling:updatepolicy:rollingupdate
•	rolling update is disabled.
- aws:elasticbeanstalk:command
•	IgnoreHealthCheck property to false, which ignores the health check. (Q) Why are they ignoring health check?
control.config
•	Seems deprecated. Unable to find any documentation
ec2.config
•	Disabled spot instances. (R) mix of spot and on demand instances for optimal saving and availably
•	Only one instance type is enabled. (R) at least 2 different type of instance types.
•	SpotFleetOnDemandAboveBasePercentage and SpotFleetOnDemandBase property is ignored, since EnableSpot is false
env-settings.config
•	Applicable to application. No comments
environment.config      
•	The aws-elasticbeanstalk-service-role is created by AWS console. (R) review the permissions. For example, the application does not use SQS, hence permissions for SQS can be revoked.
launchconfiguration.config
•	Some of the configurations are present in autoscaling.config file. Consolidate everything in autoscaling.config.
logs.config
- aws:elasticbeanstalk:cloudwatch:logs
•	      The RetentionInDays is set to 7 days. (Q) Not sure whether 7 days of log retention is enough for compliance?
- aws:elasticbeanstalk:cloudwatch:logs:health
•	The RetentionInDays is set to 7 days. (Q) Not sure whether 7 days of log retention is enough for compliance?
memcached.config
•	(R) use AWS elasticache instead of using it with application. The memcached within EC2 is isolated and there by duplicating cache values in all the EC2 instances.
•	Applicable to application. No comments
php.config
•	Applicable to application. No comments
ssl.config
•	(R) Add new option for ALB listener for port 80. The port 80 listener should redirect traffic to 443

