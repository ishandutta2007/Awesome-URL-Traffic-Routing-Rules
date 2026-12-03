<p align="center">
  <img src="assets/banner.svg" alt="Awesome URL &amp; Traffic Routing Rules Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awssome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚦 Awesome-URL-Traffic-Routing-Rules

## 🌐 Top URL & Traffic Routing Rules Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Redirects, Rewrites, Path Routing, Edge Rules, VCL-style Logic & Reverse-Proxy Configuration*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **URL & Traffic Routing Rules**. These systems decide how HTTP requests are matched, rewritten, redirected, cached, or forwarded based on path, host, headers, cookies, and other request attributes.

**Examples** include Cloudflare Page Rules, Fastly VCL, Akamai Property Manager, AWS CloudFront Functions, NGINX, Apache, Traefik, Caddy, Vercel Rewrites, and Netlify Redirects.

**Open-source emphasis**: Traffic routing is one of the strongest open-source domains. **NGINX**, **Caddy**, **Traefik**, **HAProxy**, **Envoy**, **OpenResty**, **Kong**, and **Pingora** provide production-grade rule engines and reverse-proxy capabilities. This section is heavily expanded.

🤝 Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)

---

## 📊 Sector Overview & Market Dynamics

The global Content Delivery Network (CDN), edge computing, and traffic routing market is estimated at **$25B–$35B+ annually** and continues to grow rapidly alongside AI workloads, API traffic, and edge-native applications. The sector is **moderately concentrated at the hyperscaler/enterprise tier**—dominated by AWS CloudFront, Cloudflare, and Akamai—while remaining **vibrantly fragmented in developer-focused edge platforms and open-source reverse proxies** (such as Vercel, Netlify, Caddy, Traefik, and Envoy).

---

## ☁️ SaaS/Hosted Platforms

Sorted by **Company Size (Market Cap / Valuation, descending)**:

| Platform | Description | Starting Price (Paid Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[AWS CloudFront](https://aws.amazon.com/cloudfront/)** | Cloud-native edge compute & rule engine (CloudFront Functions, Lambda@Edge) for path routing and transforms. | **$0.085/GB** (NA/EU pay-as-you-go data transfer out) | **Always Free**: 1 TB data transfer out, 10M HTTP/HTTPS requests, 2M CloudFront Functions invocations/month | **~$2.75T–$2.84T** Market Cap (Amazon; AWS ~$184B ARR) |
| **[Cloudflare](https://www.cloudflare.com/)** | Global edge platform with Page Rules, Rulesets, and Workers for redirects, rewrites, and header manipulation. | **$20/mo** (Pro, billed annually) or **$25/mo** (monthly) per domain | **Forever Free**: Unmetered DDoS, 3,000 DNS records/zone, 100,000 Workers requests/day, 500 Pages builds/mo | **~$105B–$118B** Market Cap (~$2.73B TTM revenue) |
| **[Akamai](https://www.akamai.com/)** | Enterprise CDN and Property Manager for global traffic steering, edge logic, and security. | **$5/mo** (Akamai Cloud/Linode); custom enterprise CDN contracts | **Free Trial**: $100 cloud credit valid for **60 days** (valid payment method required) | **~$13B–$13.6B** Market Cap (~$4.3B+ annualized revenue) |
| **[Vercel](https://vercel.com/)** | Frontend & edge platform with `vercel.json` rewrites, redirects, and Edge Middleware. | **$20/mo** per developer seat (Pro plan, includes $20 usage credit) | **Forever Free (Hobby, non-commercial)**: 100 GB Fast Data Transfer, 1M Edge/CDN requests/month | **$9.3B** Valuation (~$500M–$700M ARR) |
| **[Fastly](https://www.fastly.com/)** | Programmable edge cloud with VCL-based routing, instant purge, and Compute@Edge. | **Pay-as-you-go** beyond free tier (regional bandwidth & request rates) | **Free Developer Tier**: 100 GB bandwidth & 100,000 requests/month (credit card required) | **~$2.5B–$2.8B** Market Cap ($624M FY revenue) |
| **[Netlify](https://www.netlify.com/)** | JAMstack & web platform with `_redirects`, `netlify.toml` rules, and Edge Functions. | **$9/mo** (Personal, 1,000 credits) or **$20/mo** (Pro, 3,000 credits) | **Forever Free (Starter)**: 300 credits/month hard limit, 1 team member seat | **$2.0B** Valuation (~$130M ARR) |

---

## 🛠️ Open-Source GitHub Projects

Sorted by **GitHub_Stars (descending)** within each category.

### 🚀 Reverse Proxies & Web Servers (Core Routing Engines)

- **[Caddy](https://github.com/caddyserver/caddy)** [![GitHub_Stars](https://img.shields.io/github/stars/caddyserver/caddy?style=social&color=white)](https://github.com/caddyserver/caddy/stargazers)  
  Modern open web server with automatic HTTPS—simple Caddyfile routing, `reverse_proxy`, rewrites, and powerful matcher-based rules (Apache-2.0).

- **[Traefik](https://github.com/traefik/traefik)** [![GitHub_Stars](https://img.shields.io/github/stars/traefik/traefik?style=social&color=white)](https://github.com/traefik/traefik/stargazers)  
  Cloud-native open reverse proxy and load balancer—dynamic routing from Docker/Kubernetes labels, middlewares, and rule-based routers.

- **[Nginx Proxy Manager](https://github.com/jc21/nginx-proxy-manager)** [![GitHub_Stars](https://img.shields.io/github/stars/jc21/nginx-proxy-manager?style=social&color=white)](https://github.com/jc21/nginx-proxy-manager/stargazers)  
  Docker-based reverse proxy management UI built on NGINX—easy host/path routing, SSL certificates, and access lists.

- **[NGINX](https://github.com/nginx/nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/nginx/nginx?style=social&color=white)](https://github.com/nginx/nginx/stargazers)  
  High-performance open web server and reverse proxy—location blocks, rewrites, redirects, upstreams, and extensive traffic-control directives.

- **[Envoy](https://github.com/envoyproxy/envoy)** [![GitHub_Stars](https://img.shields.io/github/stars/envoyproxy/envoy?style=social&color=white)](https://github.com/envoyproxy/envoy/stargazers)  
  Open edge and service proxy—advanced routing, filters, weighted clusters, and programmable traffic management (CNCF).

- **[Pingora](https://github.com/cloudflare/pingora)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/pingora?style=social&color=white)](https://github.com/cloudflare/pingora/stargazers)  
  Rust-based programmable proxy framework from Cloudflare for building fast, memory-safe HTTP/1/2/3 proxies and custom routing engines.

- **[nginx-proxy](https://github.com/jwilder/nginx-proxy)** [![GitHub_Stars](https://img.shields.io/github/stars/jwilder/nginx-proxy?style=social&color=white)](https://github.com/jwilder/nginx-proxy/stargazers)  
  Automated NGINX reverse proxy for Docker containers—dynamically generates routing configs as containers start and stop.

- **[HAProxy](https://github.com/haproxy/haproxy)** [![GitHub_Stars](https://img.shields.io/github/stars/haproxy/haproxy?style=social&color=white)](https://github.com/haproxy/haproxy/stargazers)  
  Open high-performance load balancer and proxy—ACLs, maps, path-based routing, and fine-grained traffic decisions.

- **[Apache HTTP Server](https://github.com/apache/httpd)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/httpd?style=social&color=white)](https://github.com/apache/httpd/stargazers)  
  Classic open web server—`mod_rewrite`, `Alias`, `Redirect`, and rich URL manipulation for long-standing production sites.

- **[Varnish Cache](https://github.com/varnishcache/varnish-cache)** [![GitHub_Stars](https://img.shields.io/github/stars/varnishcache/varnish-cache?style=social&color=white)](https://github.com/varnishcache/varnish-cache/stargazers)  
  High-performance HTTP accelerator powered by VCL (Varnish Configuration Language) for programmable caching, rewrites, and backend routing.

### 🧩 Programmable / Scriptable Routing

- **[Kong](https://github.com/Kong/kong)** [![GitHub_Stars](https://img.shields.io/github/stars/Kong/kong?style=social&color=white)](https://github.com/Kong/kong/stargazers)  
  Open API gateway built on OpenResty—declarative routes, plugins, and traffic policies for APIs and microservices.

- **[Apache APISIX](https://github.com/apache/apisix)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/apisix?style=social&color=white)](https://github.com/apache/apisix/stargazers)  
  Open cloud-native API gateway—dynamic routing, plugins, and etcd-backed configuration (Apache-2.0).

- **[OpenResty](https://github.com/openresty/openresty)** [![GitHub_Stars](https://img.shields.io/github/stars/openresty/openresty?style=social&color=white)](https://github.com/openresty/openresty/stargazers)  
  NGINX + Lua—scriptable request handling, dynamic routing, and complex edge logic while retaining NGINX performance.

- **[Tyk](https://github.com/TykTechnologies/tyk)** [![GitHub_Stars](https://img.shields.io/github/stars/TykTechnologies/tyk?style=social&color=white)](https://github.com/TykTechnologies/tyk/stargazers)  
  Open API gateway—routes, middleware, and access policies with self-hosted and open-source cores.

### ☸️ Lightweight & Specialized Routers (Kubernetes & Edge)

- **[Ingress-NGINX](https://github.com/kubernetes/ingress-nginx)** [![GitHub_Stars](https://img.shields.io/github/stars/kubernetes/ingress-nginx?style=social&color=white)](https://github.com/kubernetes/ingress-nginx/stargazers)  
  Widely used open Kubernetes ingress—annotations and rules that map paths and hosts to services.

- **[Emissary-ingress](https://github.com/emissary-ingress/emissary)** [![GitHub_Stars](https://img.shields.io/github/stars/emissary-ingress/emissary?style=social&color=white)](https://github.com/emissary-ingress/emissary/stargazers)  
  Open-source Kubernetes-native API gateway and ingress controller built on Envoy (CNCF).

- **[Contour](https://github.com/projectcontour/contour)** [![GitHub_Stars](https://img.shields.io/github/stars/projectcontour/contour?style=social&color=white)](https://github.com/projectcontour/contour/stargazers)  
  Open Kubernetes ingress controller built on Envoy—`HTTPProxy` CRDs for path and host routing.

- **[Skipper](https://github.com/zalando/skipper)** [![GitHub_Stars](https://img.shields.io/github/stars/zalando/skipper?style=social&color=white)](https://github.com/zalando/skipper/stargazers)  
  Open HTTP router used as Kubernetes ingress—filters, predicates, and programmable routing.

### 💡 Additional Strong Open-Source Options

- 🔀 **Simple static redirects/rewrites**: Caddy or NGINX config; or platform `_redirects`/`vercel.json` patterns mirrored locally.
- 🔍 **Dynamic service discovery routing**: Traefik or Envoy.
- 🔌 **API-centric routing + plugins**: Kong or Apache APISIX.
- ⚡ **Maximum control at the edge**: OpenResty (Lua), Pingora (Rust), or Envoy filters.
- 🧱 **Composable stacks**: Caddy/NGINX/Traefik in front of apps; Envoy/APISIX for service mesh or gateway layers; GitOps for rule versioning.
- 🌍 Commercial CDNs still lead for global Anycast, instant purge, and managed edge worker runtimes.

**Frameworks for building custom systems**:  
**Caddy** or **NGINX** for classic reverse-proxy rules; **Traefik** for container-native dynamic routing; **Envoy**/**APISIX**/**Kong** for advanced gateways; **OpenResty** or **Pingora** when you need scriptable/programmable edge logic.  
Fully open URL and traffic routing is the default in self-hosted and cloud-native environments.

---

## 🤝 How to Contribute

1. 🍴 Fork the repo.
2. ✏️ Add/edit entries in `README.md` (follow existing format).
3. 📝 Include: name, link, 1–2 sentence description, and whether it's SaaS/hosted or open-source.
4. 🚀 Submit a PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- 📌 This is a **community-curated** list — not exhaustive and not an endorsement.
- 🔒 Routing rules affect availability and security—test redirects for loops, preserve query strings when required, avoid open redirects, and version-control configuration. Misconfigured edge rules can take sites offline or leak internal paths.
- 🛡️ Open-source proxies give full control and auditability. CDN rule engines shift global distribution and DDoS absorption to the provider. Neither replaces careful change management for production traffic.

---

**Made for platform engineers, SREs, and developers who need precise, reliable URL and traffic routing.**  
Let's expand open routing and reverse-proxy tooling while recognizing the global edge footprint and managed rule runtimes of leading commercial CDN platforms.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-URL-Traffic-Routing-Rules&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-URL-Traffic-Routing-Rules&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.cmm/svg?repos=ishandutta2007/Awesome-URL-Traffic-Routing-Rules&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-URL-Traffic-Routing-Rules&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-URL-Traffic-Routing-Rules**! 🙏  
If you found this curated list helpful, please consider giving it a **⭐ Star**, **🍴 Forking** it, or **📢 Sharing** it with your team and community.

☕ You can also support my open-source work by buying me a coffee via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-URL-Traffic-Routing-Rules&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-URL-Traffic-Routing-Rules_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-URL-Traffic-Routing-Rules_growth.svg">
  </picture>
</a>
