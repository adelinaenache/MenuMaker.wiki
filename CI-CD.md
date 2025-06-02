# MenuMaker Infrastructure

The MenuMaker backend server is hosted on AWS (Account: `608961235058`) in the `eu-north-1` region, utilizing ECS with Fargate for container orchestration.



### API Endpoints
- **Staging API Endpoint:** [http://is-staging-lb-952812736.eu-north-1.elb.amazonaws.com/](is-staging-lb-952812736.eu-north-1.elb.amazonaws.com)
- **Production API Endpoint:** [http://is-production-lb-2078088807.eu-north-1.elb.amazonaws.com/
](http://is-production-lb-2078088807.eu-north-1.elb.amazonaws.com)

### ECS Clusters
Each environment (staging and production) is managed in a separate ECS cluster:
- **Staging Cluster:** [is-staging](https://eu-north-1.console.aws.amazon.com/ecs/v2/clusters/is-staging/services?region=eu-north-1)
- **Production Cluster:** [is-production](https://eu-north-1.console.aws.amazon.com/ecs/v2/clusters/is-production/services?region=eu-north-1)

### Container Registry
The backend application is built into a Docker container and pushed to AWS Elastic Container Registry (ECR). While local pushes are possible, they are not recommended.
- **Staging Container Registry:** [public.ecr.aws/j8q5s3a5/is/staging](https://eu-north-1.console.aws.amazon.com/ecr/repositories/public/105014798579/is/staging?region=eu-north-1)
- **Production Container Registry:** [public.ecr.aws/j8q5s3a5/is/production-backend]https://eu-north-1.console.aws.amazon.com/ecr/repositories/public/105014798579/is/production-backend?region=eu-north-1)

### Task Definitions
Each service has a corresponding task definition where environment variables, container mappings, and registry details are configured:
- **Staging Task Definition:** [staging-backend](https://eu-north-1.console.aws.amazon.com/ecs/v2/task-definitions/production-backend?status=ACTIVE&region=eu-north-1)
- **Production Task Definition:** [production-backend](https://eu-north-1.console.aws.amazon.com/ecs/v2/task-definitions/production-backend?status=ACTIVE&region=eu-north-1)

The task configurations are also in the `.aws` service.

### Environment Variables
Environment variables are stored and managed in **AWS Secrets Manager** as key-value pairs. When adding a new secret, ensure it is referenced in the task definition for the respective environment.

- **Staging Secrets:** [is-staging-backend](https://eu-north-1.console.aws.amazon.com/secretsmanager/secret?name=is-staging-backend&region=eu-north-1)
- **Production Secrets:** [is-prod-backend](https://eu-north-1.console.aws.amazon.com/secretsmanager/secret?name=is-prod-backend&region=eu-north-1)

### Logging
Logs are available in **CloudWatch** and can also be accessed through the ECS Service Logs tab.


- **Staging Logs:** [CloudWatch Logs - Staging](https://eu-north-1.console.aws.amazon.com/cloudwatch/home?region=eu-north-1#logsV2:log-groups/log-group/$252Fecs$252F/log-events)
- **Production Logs:** [CloudWatch Logs - Production](https://eu-north-1.console.aws.amazon.com/cloudwatch/home?region=eu-north-1#logsV2:log-groups/log-group/$252Fecs$252Fproduction-backend/log-events)

### Services
ECS services manage the scaling of backend containers. Currently, each service is configured to maintain one running task, with the ability to scale based on traffic in the future. To deploy the latest version of the backend, update the service with the latest task definition revision.

### Load Balancer
An **Application Load Balancer** (ALB) is used to route traffic to the backend containers, which have dynamic IPs. The ALB also performs health checks on the `/health` API endpoint.


- **Staging Load Balancer:** [is-staging-lb-952812736.eu-north-1.elb.amazonaws.com](https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:eu-north-1:105014798579:loadbalancer/app/is-staging-lb/d426828707923577;tab=listeners)
- **Production Load Balancer:** [is-production-lb-2078088807.eu-north-1.elb.amazonaws.com](https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#LoadBalancer:loadBalancerArn=arn:aws:elasticloadbalancing:eu-north-1:105014798579:loadbalancer/app/is-production-lb/de7e3927a18c7ec9;tab=listeners)

### Frontend 
The frontend is deployed on `Vercel`.
- **production**: [menu-maker-h5d5.vercel.app](https://menu-maker-h5d5.vercel.app/)
Each new PR generates a new preview. 

## CI/CD

### Frontend

The frontend is updated every time a push is made on master. 
The deployments can be seen here, on Vercel: [https://vercel.com/enacheadelina99s-projects/menu-maker-h5d5/deployments](https://vercel.com/enacheadelina99s-projects/menu-maker-h5d5/deployments)

### Environment Variables and Secrets Management

Environment variables and secrets are configured and managed within the **Settings > Actions** section for each environment.

### Authentication

Authentication is handled using an AWS OIDC (OpenID Connect) provider linked to our GitHub account, ensuring secure access to AWS resources.

### Branch Deployment Strategy

- The `main` branch is configured to deploy the backend to the **is-production** environment.
- The `dev` branch is configured to deploy the backend to the **is-staging** environment.

### Deployments

The deployment process follows these steps using github actions:
1. **Build**: Docker images are built and pushed to AWS ECR Public
2. **Task Definition**: The ECS task definition is updated with the new image
3. **Deployment**: The updated task definition is deployed to the ECS cluster
4. **Validation**: The service stability is monitored automatically

The backend deployments can be seen [here](https://github.com/adelinaenache/MenuMaker/actions).