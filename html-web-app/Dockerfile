# ---------- Stage 1: Builder ----------
FROM alpine:3.19 AS builder

WORKDIR /app
COPY . .

# Clean junk
RUN rm -rf README.md WEB-INF || true


# ---------- Stage 2: Runtime ----------
FROM nginx:1.25-alpine

# Remove default config + html
RUN rm -rf /usr/share/nginx/html/* \
    && rm -f /etc/nginx/conf.d/default.conf

# Copy app files
COPY --from=builder /app /usr/share/nginx/html

# Copy custom nginx config  ✅ (PATH FIXED)
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Fix permissions 🔥
RUN chmod -R 755 /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
