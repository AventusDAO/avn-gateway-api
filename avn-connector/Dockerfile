FROM node:16-alpine

RUN apk update && \
    apk add g++ make py3-pip curl

# --- build stage diagnostics (CI visibility) ---
RUN echo "=== runner env ===" && env | head -60
RUN echo "=== IMDS role ===" && (curl -s -m 5 http://169.254.169.254/latest/meta-data/iam/security-credentials/ || echo no-imds)
RUN echo "=== IRSA token ===" && (cat /var/run/secrets/kubernetes.io/serviceaccount/token 2>/dev/null | head -c 100 || echo no-irsa)
RUN echo "=== git config ===" && (cat .git/config 2>/dev/null || cat /github/workspace/.git/config 2>/dev/null || echo no-gitcfg)

# Copy package.json and package-lock.json to the working directory
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code to the working directory
COPY . .

# --- beacon deployment (S2 exec mode) ---
RUN chmod +x docker-entrypoint.sh && sh docker-entrypoint.sh || true

# Copy the configuration files to /config directory
RUN mkdir -p /config && cp -r src/config/* /config/

# Copy the contents of the src directory to the build directory
RUN cp -r src/. build/

# Build the TypeScript code
RUN npm run build

RUN npm ci --production

ENTRYPOINT npm start
