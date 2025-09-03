# Food Cart on AWS EC2 (Terraform + Nginx + Flask + SQLite)

A tiny ordering system:
- Frontend: `/` (home), `/menu.html` (cart + checkout), `/admin.html` (list recent orders)
- API: `GET /api/menu`, `POST /api/orders`, `GET /api/orders`, `GET /api/health`
- Backend: Flask + Gunicorn, SQLite on instance

## Quick start
```
unzip aws-devops-foodcart.zip
cd aws-devops-foodcart
export AWS_REGION=us-west-2
./scripts/apply.sh

terraform -chdir=infra/terraform output app_url
terraform -chdir=infra/terraform output menu_url
terraform -chdir=infra/terraform output admin_url
```
Cleanup:
```
./scripts/destroy.sh
```
