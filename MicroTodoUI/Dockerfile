# # Stage 1: Build the React app
# FROM node:16.17.0-alpine as build

# # Set the working directory
# WORKDIR /app

# # Copy package.json and package-lock.json to the working directory
# COPY package*.json ./

# # Install dependencies
# RUN npm install

# # Copy the remaining application code
# COPY . .

# # Build the React app
# RUN npm run build

# # Stage 2: Create a minimal production-ready image
# FROM nginx:alpine

# # Copy the built app from the 'build' stage
# COPY --from=build /app/build /usr/share/nginx/html

# # Expose port 80
# EXPOSE 80


#1st step/stage
FROM node:22-debian AS build2

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npm run build

#2nd step/stage
FROM nginx:latest AS final

COPY --from=build2 /app/build/ /usr/share/nginx/html/

EXPOSE 80
