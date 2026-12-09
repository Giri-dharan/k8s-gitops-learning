# Small web app: nginx serving one page. "unprivileged" = runs as non-root on port 8080.
FROM nginxinc/nginx-unprivileged:1.27-alpine

# Version is passed at build time:  nerdctl build --build-arg VERSION=v2 ...
ARG VERSION=v1
ARG COLOR=#185fa5

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY index.html /usr/share/nginx/html/index.html

# Bake the version/color into the page (needs root briefly, then drop back).
USER root
RUN sed -i -e "s/__VERSION__/${VERSION}/g" -e "s/__COLOR__/${COLOR}/g" /usr/share/nginx/html/index.html
USER 101

EXPOSE 8080
