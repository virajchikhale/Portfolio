FROM nginxinc/nginx-unprivileged:1.27-alpine
COPY ratelimit.conf /etc/nginx/conf.d/00-ratelimit.conf
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY fonts /usr/share/nginx/html/fonts
COPY index.html lite.html readme.html script.js actions.js ai.js flow.js activity.js tour.js style.css config.js /usr/share/nginx/html/
# The resume lives at the repo root, outside this build context: docker-compose passes the root as the "repo" context.
COPY --from=repo Viraj_Chikhale.pdf /usr/share/nginx/html/files/
EXPOSE 8080
