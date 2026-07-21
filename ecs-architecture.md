# ECS Architecture — Consolidated Services

## Overview

All web applications on the Kotoba Genshi platform are served from exactly 2 ECS Fargate tasks behind a single ALB. This architecture applies uniformly to all environments (DEV, Test, Prod) until traffic justifies splitting.

## The Two Tasks

### Task 1: API Gateway

- Single ASP.NET Core host that composes all API controllers from all domains
- Each domain's controllers remain in their own project/assembly for code separation
- Composed into a single host at startup via assembly scanning or explicit registration
- Listens on port 8080 (internal)
- Path-based routing handled by ASP.NET Core routing:
  - `/api/portal/*` → Portal controllers
  - `/api/jobs/*` → JobSearch controllers
  - `/api/tabula/*` → Tabula Restaurant controllers
  - `/api/admin-portal/*` → Admin Portal controllers
  - `/health` → health check endpoint
- One Docker image, one ECS task definition, one target group
- Auto-scaling based on CPU/memory if needed

### Task 2: SPA Host

- Single nginx container serving all React application builds as static files
- Each app deployed to a subfolder within the container image:
  - `/portal/` → Portal SPA
  - `/jobs/` → JobSearch SPA
  - `/tabula/` → Tabula Restaurant SPA
  - `/admin/` → Admin Portal SPA
- nginx configuration handles:
  - Path-prefix routing to correct app folder
  - SPA fallback (`try_files $uri $uri/ /app-prefix/index.html`) per app
  - Gzip/Brotli compression of static assets
- Listens on port 443 (HTTPS) with TLS certificates
- One Docker image, one ECS task definition, one target group

## ALB Configuration

- HTTPS listener (port 443) with ACM certificates for `*.kotobagenshi.io`
- Routing rules:
  - `/api/*` → API Gateway target group (port 8080)
  - `/*` → SPA Host target group (port 443)
- HTTP listener (port 80) redirects to HTTPS
- Health checks: API on `/health:8080`, SPA on `/portal/index.html:443`

## HTTPS / TLS

- ALB terminates TLS for API traffic (ALB → API container is HTTP on port 8080 within VPC)
- SPA Host container serves HTTPS directly on port 443 (nginx handles TLS)
- Certificates are ACM-managed, attached to ALB listener and available to containers via Secrets Manager or ECS task definition secrets
- All user-facing URLs are HTTPS per coding standard #55

## Environment Consistency

- Same architecture in DEV, Test, and Prod — no environment-specific deviations
- DEV/Test: min 1 task each, no auto-scaling (cost minimization)
- Prod: min 1 task each, auto-scaling enabled (scale out as needed)
- All environments support `terraform destroy` / `terraform apply` lifecycle per coding standard #19

## Future Migration Path (when CloudFront becomes available)

- Replace Task 2 (SPA Host) with S3 + CloudFront per coding standard #25
- Move React builds to S3 bucket with path prefixes
- CloudFront behaviors route to correct S3 prefix with SPA fallback via custom error pages
- Task 1 (API Gateway) remains unchanged
- No API code changes required — only infrastructure swap

## Adding New Applications

When a new web application is added to the platform:

1. **API**: Create controllers in a new assembly, register in the API Gateway host startup
2. **SPA**: Build the React app, add the output folder to the SPA Host Docker image, update nginx config with new path prefix and fallback rule
3. **ALB**: No changes needed (existing wildcard routing covers new paths)
4. **Pipeline**: Update the combined build pipeline to include the new assembly/SPA build

## Splitting to Separate Tasks (future, if needed)

If Prod traffic justifies independent scaling:

1. Extract the domain's controllers into a standalone ASP.NET Core host (new Program.cs, new Dockerfile)
2. Create a separate ECS task definition and target group
3. Add ALB listener rule for that domain's path prefix pointing to the new target group
4. No controller code changes — just a new composition root
