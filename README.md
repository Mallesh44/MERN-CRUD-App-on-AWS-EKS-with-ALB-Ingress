2. Architecture
Internet
   |
   |  HTTP :80
   v
AWS ALB (Ingress)
   |
   |-- "/"      → frontend service → frontend pod (React + Vite + Nginx)
   |
   |-- "/api"   → backend service → backend pod (Node + Express)
   |
MongoDB (internal only, connected via backend)


EKS Cluster: Managed Kubernetes cluster

Namespaces: hrms for app, ingress-alb for ALB controller

Ingress Controller: AWS Load Balancer Controller (handles ALB provisioning)

IAM Role for Service Account (IRSA): Grants controller permissions to create ALBs & Security Groups

3. Steps to Deploy (Manual Manifests)
Step 1: Create Namespace
kubectl create namespace hrms
kubectl create namespace ingress-alb

Step 2: Deploy AWS Load Balancer Controller

Create IAM Policy for Controller

aws iam create-policy \
  --policy-name AWSLoadBalancerControllerIAMPolicy \
  --policy-document file://iam-policy.json


Create IAM Role & Service Account (IRSA)

eksctl create iamserviceaccount \
  --cluster hrms-eks \
  --namespace ingress-alb \
  --name aws-load-balancer-controller \
  --attach-policy-arn arn:aws:iam::<ACCOUNT_ID>:policy/AWSLoadBalancerControllerIAMPolicy \
  --approve


Deploy Helm Chart for Controller

helm repo add eks https://aws.github.io/eks-charts
helm repo update
helm install aws-load-balancer-controller eks/aws-load-balancer-controller \
  -n ingress-alb \
  --set clusterName=<CLUSTER_NAME> \
  --set serviceAccount.create=false \
  --set serviceAccount.name=aws-load-balancer-controller \
  --set region=<REGION> \
  --set vpcId=<VPC_ID>


⚠️ Common Errors & Troubleshooting:

403 Unauthorized (EC2 / ALB):

Cause: IAM role not attached correctly / missing policies

Solution: Verify IAM role, attach AmazonEKSLoadBalancingPolicy & custom policy, restart controller pods.

Pods CrashLoopBackOff:

Cause: Invalid clusterName or vpcId in Helm chart

Solution: Verify cluster & VPC IDs, kubectl rollout restart deployment aws-load-balancer-controller -n ingress-alb

Step 3: Deploy Backend Service
apiVersion: v1
kind: Service
metadata:
  name: backend
  namespace: hrms
spec:
  selector:
    app: backend
  ports:
    - port: 5000
      targetPort: 5000


⚠️ Precautions:

Ensure selector matches the backend deployment labels

NodePort not required (ALB handles routing)

Step 4: Deploy Frontend Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend-ingress
  namespace: hrms
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/listen-ports: '[{"HTTP":80}]'
spec:
  rules:
    - http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80


⚠️ Errors & Troubleshooting:

Ingress address not created:

Cause: Controller pod not running / IAM permission issue

Solution: Check ALB controller logs:

kubectl logs -n ingress-alb deployment/aws-load-balancer-controller


403 Unauthorized on ALB:

Cause: IAM policy missing ec2:CreateSecurityGroup, elasticloadbalancing:DescribeLoadBalancers

Solution: Attach policies & restart controller pods

Step 5: Validate Application
kubectl get ingress -n hrms


Check ADDRESS column → AWS ALB DNS

Test backend: curl http://<ALB_DNS>/api/items → Should return JSON

Test frontend: http://<ALB_DNS>/ → React app loads

4. Key Concepts Learned

EKS Namespaces: Organize resources per application

IRSA: Securely grant Kubernetes pods AWS permissions

ALB Ingress Controller: L7 routing, SSL-ready, integrates with AWS IAM

Path-based Routing: Different services on same domain (/ → frontend, /api → backend)

Troubleshooting AWS Permissions: 403 UnauthorizedOperation → Always check IAM policies & roles

5. Common Challenges & Solutions
Issue	Cause	Solution
403 UnauthorizedOperation	Missing IAM policies	Attach AmazonEKSLoadBalancingPolicy + custom IAM policy to controller role
Ingress not getting ALB DNS	Controller pod not running / Helm misconfiguration	Verify pods: kubectl get pods -n ingress-alb; check Helm values
Backend API unreachable	Service selector mismatch	Ensure spec.selector in Service matches pod labels
Pod crashloop	Wrong image / env vars	Verify image, environment variables, secrets
6. Precautions / Best Practices

Always use namespaces to isolate resources

Avoid using default service accounts for controllers (use IRSA)

Keep IAM roles minimal but sufficient

Validate backend pods before creating Ingress

Use kubectl describe ingress <name> to debug ALB annotations

7. Next Steps (Future Enhancements)

✅ HTTPS + ACM certificate (443)

✅ Custom domain via Route53

✅ Observability (CloudWatch + ALB logs)

✅ Security hardening (WAF, network policies)

✅ CI/CD pipeline for automated deployments
