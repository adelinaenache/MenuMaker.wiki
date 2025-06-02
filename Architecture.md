# C4 diagrams

## System Diagram
![structurizr-102966-SystemContext](https://github.com/user-attachments/assets/8af9bc56-faa8-4366-ac47-0821453e536a)
## Container Diagrams 
![structurizr-102966-Containers](https://github.com/user-attachments/assets/3b654dee-a8f5-41f8-a2a6-1db4b655ea0d)

## Component Diagrams
![structurizr-102966-APIComponents](https://github.com/user-attachments/assets/2bbab04e-d058-44c2-9496-1eedd6d3d4ff)

# Non-Functional Requirements

## Performance
The application leverages Next.js Server-Side Rendering (SSR) to deliver optimal performance. Initial page loads are optimized to be fast thanks to SSR, which renders pages on the server before sending them to the client. This approach ensures that users see content immediately, even before JavaScript is loaded and executed. Subsequent interactions are handled by client-side JavaScript. The backend API maintains sub-500ms response times for critical operations.

## Scalability
The application is built with robust scalability in mind, leveraging AWS infrastructure for optimal performance. The backend runs on AWS ECS with Fargate, providing serverless container orchestration that automatically scales based on demand. Each environment has dedicated ECS clusters, allowing for isolated scaling and resource management.

The system utilizes Application Load Balancers (ALB) to distribute traffic across backend containers. Health checks are performed on the /health API endpoint to ensure only healthy instances receive traffic. Currently configured with one running task per service, the architecture supports auto-scaling based on traffic patterns, allowing the system to handle increased loads by dynamically adding more container instances.

Frontend scalability is managed by Vercel, providing automatic global CDN distribution and edge network optimization.

The architecture supports horizontal scaling through:
- Dynamic container scaling in ECS Fargate
- Load balancing across multiple container instances
- Automatic scaling based on traffic patterns
- Global CDN distribution for frontend assets


## Failover
The application is built with comprehensive failover mechanisms to ensure availability and reliability. The AWS infrastructure provides multiple layers of fault tolerance:

1. **Backend Failover**
   - ECS Fargate automatically replaces failed containers
   - Application Load Balancers perform health checks and route traffic away from unhealthy instances
   - Blue-green deployments implemented in gh actions ensure zero downtime during updates

2. **Database Failover**
   - Database instances can be configured with automatic backups and point-in-time recovery

4. **Frontend Resilience**
   - Vercel's global CDN provides automatic failover between edge locations
   - Frontend caching strategies reduce dependency on backend services
   - Optimistic UI updates offered by Apollo GraphQL provide immediate feedback during network issues

5. **Monitoring and Recovery**
   - CloudWatch monitors system health and triggers alerts for failures
   - Automated recovery processes for common failure scenarios



## Security
Authentication is handled through a JWT-based system, where users are required to provide their email and password (as seen in the SignupInput DTO). The system uses class-validator decorators to ensure that email addresses are properly formatted and passwords are not empty. We could easily add more validators.
The application implements proper session management through localStorage, where access tokens are stored with secure flags. When users log out, their tokens are properly revoked, ensuring that no unauthorized access can occur. We also implemented a refresh token mechanism, so that the sessions can be extended without a security risk.

GraphQL mutations include optimistic updates, which not only improve user experience by providing immediate feedback but also enhance security by preventing race conditions and double submissions.

On the frontend, we're using React components that offer XSS protection through proper escaping, and CSRF protection is handled by Apollo Client's built-in mechanisms.

Via the Nest guard such as `@UseGuards(GqlAuthGuard)` it's easy to control access on specific resources.


## Usability
The application features a responsive design that adapts to various screen sizes, with clear error messages and intuitive navigation. The user interface follows modern design principles and includes accessibility features such as keyboard navigation support.

