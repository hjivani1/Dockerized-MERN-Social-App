# Stage 1: Build React app
FROM node:18-alpine as build

# Set working directory inside container
WORKDIR /app

# Copy only package files first for caching
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the app source
COPY . .

ENV NODE_OPTIONS=--openssl-legacy-provider

RUN npm run build

# Stage 2: Serve with NGINX
FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html

# Optional: Replace default nginx config if needed
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]