name: frontend build push deploy dev

on:
  push:
    branches:
      - develop
    paths:
      - "apps/**"
  workflow_dispatch:

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      AWS_REGION: ap-south-1
      ECR_REGISTRY: 360131674968.dkr.ecr.ap-south-1.amazonaws.com

      # Flip these and push to deploy only one app — flip both back to "true"
      # once done so a normal push deploys everything again as usual.
      BUILD_ADMIN: "true"
      BUILD_BUSINESS: "false"

      # Baked into the client bundle at build time (Next.js inlines
      # NEXT_PUBLIC_* at build, not read from the container at runtime).
      NEXT_PUBLIC_APP_URL: https://test.buziness.ai
      NEXT_PUBLIC_AUTH_URL: https://testauthservice.buziness.ai
      NEXT_PUBLIC_GOOGLE_MAPS_API_KEY: AIzaSyCrI3WVZFwF2mnxwTF4pgmDL6lZlo6xR7o
      NEXT_PUBLIC_API_GATEWAY_URL: https://testapi.buziness.ai

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID_DEV }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY_DEV}}
          aws-region: ap-south-1

      - name: Login to ECR
        run: |
          aws ecr get-login-password --region "$AWS_REGION" \
          | docker login --username AWS --password-stdin "$ECR_REGISTRY"

      - name: Set version
        run: echo "VERSION=${GITHUB_SHA::7}" >> "$GITHUB_ENV"

      - name: Build and push admin
        if: env.BUILD_ADMIN == 'true'
        run: |
          docker build --no-cache \
            -t "$ECR_REGISTRY/buziness-admin-dev:$VERSION" \
            -f apps/admin/Dockerfile \
            --build-arg NEXT_PUBLIC_API_GATEWAY_URL="$NEXT_PUBLIC_API_GATEWAY_URL" \
            .
          docker push "$ECR_REGISTRY/buziness-admin-dev:$VERSION"
          docker system prune -af

      - name: Build and push business
        if: env.BUILD_BUSINESS == 'true'
        run: |
          docker build --no-cache \
            -t "$ECR_REGISTRY/buziness-business-dev:$VERSION" \
            -f apps/business/Dockerfile \
            --build-arg NEXT_PUBLIC_APP_URL="$NEXT_PUBLIC_APP_URL" \
            --build-arg NEXT_PUBLIC_AUTH_URL="$NEXT_PUBLIC_AUTH_URL" \
            --build-arg NEXT_PUBLIC_GOOGLE_MAPS_API_KEY="$NEXT_PUBLIC_GOOGLE_MAPS_API_KEY" \
            .
          docker push "$ECR_REGISTRY/buziness-business-dev:$VERSION"
          docker system prune -af

      - name: Setup SSH
        uses: webfactory/ssh-agent@v0.9.0
        with:
          ssh-private-key: ${{ secrets.SSH_PRIVATE_KEY_FRONTEND_DEV }}

      - name: Prepare deployment env file
        run: |
          SSH_TARGET="${{ secrets.SSH_USER_FRONTEND_DEV }}@${{ secrets.SSH_HOST_FRONTEND_DEV }}"
          REMOTE_DIR="/var/lib/projects/buzinessai-frontend"

          # A skipped app keeps running whatever it's already on — pull its
          # currently-deployed version from the remote rather than this run's
          # tag (nothing was pushed under that tag for it).
          CURRENT_ENV="$(ssh -o StrictHostKeyChecking=no "$SSH_TARGET" "cat $REMOTE_DIR/.env.deploy 2>/dev/null" || true)"

          ADMIN_VERSION="$VERSION"
          BUSINESS_VERSION="$VERSION"

          if [ "${BUILD_ADMIN}" != "true" ]; then
            ADMIN_VERSION="$(echo "$CURRENT_ENV" | grep '^ADMIN_VERSION=' | cut -d'=' -f2-)"
            if [ -z "$ADMIN_VERSION" ]; then echo "No previously deployed ADMIN_VERSION found on remote — nothing to keep running." >&2; exit 1; fi
          fi

          if [ "${BUILD_BUSINESS}" != "true" ]; then
            BUSINESS_VERSION="$(echo "$CURRENT_ENV" | grep '^BUSINESS_VERSION=' | cut -d'=' -f2-)"
            if [ -z "$BUSINESS_VERSION" ]; then echo "No previously deployed BUSINESS_VERSION found on remote — nothing to keep running." >&2; exit 1; fi
          fi

          cat > .env.deploy <<EOF
          ECR_REGISTRY=$ECR_REGISTRY
          ADMIN_VERSION=$ADMIN_VERSION
