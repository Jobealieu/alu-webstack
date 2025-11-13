# HTTPS SSL

This project configures SSL/TLS encryption for web infrastructure using HAProxy.

## Infrastructure
- **Domain**: jobealieu.tech
- **Load Balancer**: lb-01 (35.173.244.253)
- **Web Servers**: web-01 (98.93.145.166), web-02 (18.208.133.10)

## DNS Configuration
- www.jobealieu.tech → 35.173.244.253
- lb-01.jobealieu.tech → 35.173.244.253
- web-01.jobealieu.tech → 98.93.145.166
- web-02.jobealieu.tech → 18.208.133.10

## Files
- `0-world_wide_web`: Script to audit DNS subdomains
- `1-haproxy_ssl_termination`: HAProxy config with SSL termination on port 443
- `2-redirect_http_to_https`: HAProxy config with HTTP to HTTPS redirect (301)

## SSL Certificate
- Generated using Certbot (Let's Encrypt)
- Location: `/etc/haproxy/certs/www.jobealieu.tech.pem`

## Usage

### Check subdomains
```bash
./0-world_wide_web jobealieu.tech
./0-world_wide_web jobealieu.tech www
```

### Test HTTPS
```bash
curl https://www.jobealieu.tech
```

### Test HTTP redirect
```bash
curl -sIL http://www.jobealieu.tech
```

## Requirements
- HAProxy 1.5 or higher
- Valid SSL certificate from Let's Encrypt
- DNS records properly configured
