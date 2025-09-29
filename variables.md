# Fastly VCL Quick Reference Card

> **Essential VCL variables and patterns for rapid development**

## Most Used Variables

### Request Information
| Variable | Description | Example |
|----------|-------------|---------|
| `req.method` | HTTP method | `"GET"`, `"POST"` |
| `req.url` | Full URL path + query | `"/api/users?id=123"` |
| `req.url.path` | URL path only | `"/api/users"` |
| `req.url.qs` | Query string only | `"id=123"` |
| `req.http.{NAME}` | HTTP headers | `req.http.User-Agent` |
| `req.backend` | Selected backend | `api_backend` |

### Client Information  
| Variable | Description | Example |
|----------|-------------|---------|
| `client.ip` | Client IP address | `"192.168.1.1"` |
| `client.geo.country_code` | Country (ISO 2-letter) | `"US"`, `"GB"` |
| `client.geo.city` | City name | `"San Francisco"` |
| `client.platform.mobile` | Is mobile device | `true`/`false` |
| `client.platform.tablet` | Is tablet device | `true`/`false` |

### Cache and Response
| Variable | Description | Example |
|----------|-------------|---------|
| `obj.status` | HTTP status code | `200`, `404`, `500` |
| `obj.hits` | Cache hit count | `0` (miss), `>0` (hit) |
| `obj.ttl` | Time to live | `300s`, `1h` |
| `resp.status` | Response status | `200`, `404` |
| `resp.http.{NAME}` | Response headers | `resp.http.Content-Type` |

## Quick Patterns

### Backend Selection
```vcl
# By URL path
if (req.url.path ~ "^/api/") { set req.backend = api_backend; }
if (req.url.path ~ "^/static/") { set req.backend = cdn_backend; }

# By geography  
if (client.geo.country_code == "US") { set req.backend = us_backend; }
if (client.geo.continent_code == "EU") { set req.backend = eu_backend; }
```

### Device Detection
```vcl
if (client.platform.mobile) {
    set req.http.X-Device = "mobile";
} else if (client.platform.tablet) {
    set req.http.X-Device = "tablet";
} else {
    set req.http.X-Device = "desktop";
}
```

### Cache Control
```vcl
# Force cache miss
set req.hash_always_miss = true;

# Cache based on device type
if (client.platform.mobile) {
    set req.http.X-Cache-Key = "mobile";
}
```

### Header Management
```vcl
# Remove sensitive headers
unset req.http.Cookie;
unset req.http.Authorization;

# Add custom headers
set req.http.X-Country = client.geo.country_code;
set req.http.X-Client-IP = client.ip;

# Normalize encoding
if (req.http.Accept-Encoding ~ "gzip") {
    set req.http.Accept-Encoding = "gzip";
} else {
    unset req.http.Accept-Encoding;
}
```

## Essential Conditionals

### URL Matching
```vcl
# Exact match
if (req.url.path == "/health") { }

# Starts with
if (req.url.path ~ "^/api/") { }

# Ends with  
if (req.url.path ~ "\.jpg$") { }

# File extension
if (req.url.ext == "css") { }

# Multiple extensions
if (req.url.ext ~ "^(css|js|png|jpg)$") { }
```

### Geographic Conditions
```vcl
# Specific countries
if (client.geo.country_code ~ "^(US|CA|MX)$") { }

# Continents
if (client.geo.continent_code == "EU") { }

# Handle missing data
if (client.geo.country_code != "?") { }
```

### Device Conditions
```vcl
# Device types
if (client.platform.mobile || client.platform.tablet) { }

# Bot detection
if (client.class.bot) { }

# Browser detection
if (req.http.User-Agent ~* "chrome|firefox|safari") { }
```

## Time and TTL

### Setting TTL
```vcl
set beresp.ttl = 1h;           # 1 hour
set beresp.ttl = 86400s;       # 24 hours in seconds
set beresp.ttl = 7d;           # 7 days
```

### Time Comparisons
```vcl
if (obj.ttl < 300s) {          # Less than 5 minutes
    # Refresh cache
}
```

## Response Manipulation

### Status Codes
```vcl
# Custom error pages
if (obj.status >= 400) {
    set obj.status = 200;
    synthetic "Custom error page";
}

# Redirects
if (req.url.path == "/old-page") {
    error 301 "Moved Permanently";
}
```

### Headers
```vcl
# Security headers
set resp.http.X-Frame-Options = "DENY";
set resp.http.X-Content-Type-Options = "nosniff";

# Cache headers
set resp.http.Cache-Control = "public, max-age=3600";

# Debug headers
set resp.http.X-Cache = obj.hits > 0 ? "HIT" : "MISS";
set resp.http.X-Country = client.geo.country_code;
```

## Common Return Actions

| Action | When to Use | Description |
|--------|-------------|-------------|
| `return (pass);` | Skip cache | Go directly to backend |
| `return (lookup);` | Normal flow | Continue with cache lookup |
| `return (deliver);` | Final response | Deliver response to client |
| `return (restart);` | Retry logic | Restart request processing |
| `return (hash);` | Custom cache key | Continue to hashing |

## Debugging Tips

### Debug Headers
```vcl
sub vcl_deliver {
    # Add debug information
    set resp.http.X-Debug-Country = client.geo.country_code;
    set resp.http.X-Debug-Device = client.platform.mobile ? "mobile" : "desktop";
    set resp.http.X-Debug-Backend = req.backend;
    set resp.http.X-Debug-Cache-Hits = obj.hits;
}
```

### Synthetic Responses for Testing
```vcl
sub vcl_recv {
    if (req.url.path == "/debug") {
        error 200 "Debug";
    }
}

sub vcl_error {
    if (obj.status == 200 && obj.response == "Debug") {
        set obj.http.Content-Type = "application/json";
        synthetic {"{"} + {""country":"} + client.geo.country_code + {","} +
                  {""mobile":} + (client.platform.mobile ? "true" : "false") +
                  {"}"}; 
        return (deliver);
    }
}
```

## Variable Types Quick Check

| Type | Zero Value | Check if Set |
|------|------------|--------------|
| `STRING` | `""` | `if (var != "")` |
| `INTEGER` | `0` | `if (var != 0)` |
| `BOOL` | `false` | `if (var)` |
| `TIME` | epoch | `if (var > 0s)` |

---

*Keep this reference handy for rapid VCL development and troubleshooting.*