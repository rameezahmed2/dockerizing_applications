#building image from nginx:alpine's base image
FROM nginx:alpine

# Copy .html file to absolute the default index.html path
COPY devops_portfolio.html /usr/share/nginx/html/index.html

#indicating that application listening on port 80 inside container.
EXPOSE 80
