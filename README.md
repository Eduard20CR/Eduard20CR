# Hi, I'm Oscar Vasquez 👋

Full Stack Developer from Costa Rica with about 5 years building production web, desktop and mobile apps for healthcare and marketing clients. My main stack is **Angular, TypeScript, Node.js and AWS serverless**. I'm **open to remote roles**.

- Led development of 50+ desktop and mobile apps (Angular, Electron, Capacitor) and mentored a team of 12 developers.
- Architected a serverless game backend on AWS (Lambda, API Gateway, DynamoDB, CloudFront) that served 7,000+ players.
- AWS Certified **Cloud Practitioner** and **AI Practitioner** (2025).

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | TypeScript, JavaScript, Python, Java, C#, SQL |
| Front end | Angular, React, Tailwind CSS, GSAP |
| Back end | Node.js, Express.js, FastAPI, REST APIs, WebSockets |
| Cloud & DevOps | AWS (Lambda, API Gateway, S3, CloudFront, DynamoDB, ECS, CodePipeline), Docker, Terraform |
| Databases | MySQL, PostgreSQL, DynamoDB, MongoDB, SQLite |
| Desktop & mobile | Electron, Capacitor, Tauri |
| Testing & automation | Playwright, Puppeteer, Postman |
| AI tools | Claude Code, Cursor |

## Featured projects

### [Pictures POV App](https://github.com/Eduard20CR/2026-pictures-pov-app) · in progress
Event guests scan a QR code and upload photos with no account, and the organizer gets one moderated gallery. It runs serverless on AWS: React on S3 + CloudFront, a Spring Boot API on Lambda, Aurora Serverless v2, Cognito, and SQS-driven Lambdas for thumbnails and ZIP downloads. All infrastructure is in Terraform. The repo documents its design with functional and non-functional requirements, a C4 model and 17 ADRs.

### [CI/CD pipeline for a Python API on ECS Fargate](https://github.com/Eduard20CR/2026-python-cicd-aws-ecs)
A FastAPI service in Docker, deployed to ECS Fargate behind an Application Load Balancer. Every push to `main` runs CodePipeline and CodeBuild, which build the image, push it to ECR and roll out the new version. VPC, ECS, ALB, ECR, the pipeline and IAM are all in Terraform, and logs go to CloudWatch.

### [Porciones](https://github.com/Eduard20CR/porciones) · [live demo](https://porciones-dieta.netlify.app/)
A daily portion tracker for people on a portion-based nutrition plan. It's built with React, TypeScript and Vite and keeps all data in the browser, so no account or server is needed.

## Contact

[LinkedIn](https://www.linkedin.com/in/oscar-vasquez-cr)
