# Fastly VCL Declarations Guide

## Table of Contents
1. [Introduction to VCL Declarations](#introduction-to-vcl-declarations)
2. [ACL Declaration](#acl-declaration)
3. [Backend Declaration](#backend-declaration)
4. [Director Declaration](#director-declaration)
5. [Table Declaration](#table-declaration)
6. [Ratecounter Declaration](#ratecounter-declaration)
7. [Penaltybox Declaration](#penaltybox-declaration)
8. [Sub Declaration (Custom Subroutines)](#sub-declaration-custom-subroutines)
9. [Declaration Usage Patterns](#declaration-usage-patterns)
10. [Best Practices](#best-practices)
11. [Quick Reference](#quick-reference)

---

## Introduction to VCL Declarations

### Overview

In VCL, the area outside of any built-in or custom subroutines is used for declaring static constructs that can be used during VCL processing. This area is called "init" in tools like Fastly Fiddle and when targeting with VCL snippets.

**Declaration Types Available:**
- **ACL** - Access Control Lists for IP filtering
- **Backend** - Origin server definitions
- **Director** - Load balancing and traffic distribution
- **Table** - Key-value data stores
- **Ratecounter** - Request rate tracking (requires Edge Rate Limiting)
- **Penaltybox** - Temporary client blocking (requires Edge Rate Limiting)
- **Sub** - Custom subroutines for code reuse

---

## ACL Declaration

### Purpose
ACL (Access Control List) declarations create IP address and subnet lists for making access decisions based on client identity.

### Syntax
```vcl
acl office_ip_ranges {
    "192.0.2.0"/24;           # Internal office subnet
    ! "192.0.2.12";           # Except vending machine
    "198.51.100.4";           # Remote VPN office
    "2001:db8:ffff:ffff:ffff:ffff:ffff:ffff"; # IPv6 address
}
```

### Key Features

#### IP Address Support
- **IPv4 addresses**: `"192.0.2.1"`
- **IPv6 addresses**: `"2001:db8::1"`
- **CIDR notation**: `"192.0.2.0"/24` (subnet ranges)
- **Negation**: `! "192.0.2.12"` (exclude specific IPs)

#### Important Rules
- **No hostnames allowed**: `"example.com"` is invalid
- **Negations processed last**: Always take precedence regardless of order
- **Range specifiers**: `/24` means "match first 24 bits" (first 3 octets)

### Usage Examples

#### Basic IP Blocking
```vcl
acl blocked_ips {
    "10.0.0.0"/8;     # Block private range
    "192.168.1.0"/24; # Block local network
    ! "192.168.1.100"; # Except admin IP
}

sub vcl_recv {
    if (client.ip ~ blocked_ips) {
        error 403 "Access denied";
    }
}
```

#### Geographic Access Control
```vcl
acl corporate_ips {
    "203.0.113.0"/24;  # HQ office
    "198.51.100.0"/24; # Branch office
    "192.0.2.50";      # VPN endpoint
}

sub vcl_recv {
    if (req.url.path ~ "^/admin/" && !(client.ip ~ corporate_ips)) {
        error 403 "Admin access restricted";
    }
}
```

#### API Rate Limiting by IP Class
```vcl
acl premium_customers {
    "203.0.113.100";
    "198.51.100.200";
}

acl free_tier_users {
    "10.0.0.0"/8;
    "192.168.0.0"/16;
}

sub vcl_recv {
    if (client.ip ~ premium_customers) {
        set req.http.Rate-Limit = "1000";
    } elsif (client.ip ~ free_tier_users) {
        set req.http.Rate-Limit = "100";
    } else {
        set req.http.Rate-Limit = "500";
    }
}
```

### Alternative Creation Methods
- **API**: Create via [ACL API](/documentation/reference/api/acls/)
- **CLI**: `fastly acl create`
- **Web Interface**: Security → Access Control Lists

---

## Backend Declaration

### Purpose
Backend declarations define origin servers that Fastly can route requests to.

> **💡 Tip**: It's usually better to create backends via API, CLI, or web interface rather than VCL for better validation and feature support.

### Basic Syntax
```vcl
backend example_backend {
    # Required for VCL-defined backends
    .dynamic = true;
    .share_key = "YOUR_SERVICE_ID";
    
    # Server location
    .host = "origin.example.com";
    .port = "443";
    .ssl = true;
}
```

### Complete Backend Configuration
```vcl
backend comprehensive_backend {
    # Required properties
    .dynamic = true;
    .share_key = "YOUR_SERVICE_ID";
    
    # Server connection
    .host = "storage.googleapis.com";
    .port = "443";
    .ssl = true;
    .ssl_cert_hostname = "storage.googleapis.com";
    .ssl_check_cert = always;
    .ssl_sni_hostname = "storage.googleapis.com";
    
    # Timeouts and limits
    .between_bytes_timeout = 10s;
    .connect_timeout = 1s;
    .first_byte_timeout = 15s;
    .max_connections = 200;
    
    # Host header handling
    .host_header = "storage.googleapis.com";
    .always_use_host_header = true;
    
    # Protected properties
    .bypass_local_route_table = true;
    
    # Health check configuration
    .probe = {
        .dummy = false;
        .request = "HEAD / HTTP/1.1"
                   "Host: storage.googleapis.com"
                   "Connection: close";
        .expected_response = 200;
        .interval = 60s;
        .timeout = 2s;
        .window = 5;
        .initial = 4;
        .threshold = 4;
    }
}
```

### Property Reference

| VCL Property | API Equivalent | Description |
|-------------|----------------|-------------|
| **`.dynamic`** | None | Must be `true` for VCL backends |
| **`.share_key`** | None | Enables health check consolidation |
| **`.host`** | `address`/`hostname` | Server hostname or IP |
| **`.port`** | `port` | Server port (default: 80/443) |
| **`.ssl`** | `use_ssl` | Enable TLS connection |
| **`.connect_timeout`** | `connect_timeout` | Connection timeout |
| **`.first_byte_timeout`** | `first_byte_timeout` | First response timeout |
| **`.between_bytes_timeout`** | `between_bytes_timeout` | Inter-byte timeout |

### Health Check Configuration

#### Health Check Properties
```vcl
.probe = {
    .dummy = false;              # false = HTTP checks, true = DNS only
    .request = "GET /health HTTP/1.1"  # Custom HTTP request
               "Host: api.example.com"
               "Connection: close";
    .url = "/health";            # Alternative to .request
    .expected_response = 200;    # Expected HTTP status
    .timeout = 2s;               # Request timeout
    .interval = 5s;              # Check frequency
    .threshold = 3;              # Required successes
    .window = 8;                 # Check history size
    .initial = 2;                # Pre-populated successes
}
```

#### Health Check Examples
```vcl
# Simple health check
backend api_server {
    .host = "api.example.com";
    .probe = {
        .url = "/health";
        .interval = 30s;
        .threshold = 2;
        .window = 5;
    }
}

# Comprehensive health check
backend web_server {
    .host = "web.example.com";
    .probe = {
        .request = "HEAD /status HTTP/1.1"
                   "Host: web.example.com"
                   "User-Agent: Fastly-Health-Check"
                   "Connection: close";
        .expected_response = 200;
        .interval = 15s;
        .timeout = 5s;
        .threshold = 3;
        .window = 5;
        .initial = 3;  # Start healthy
    }
}
```

### Backend Usage
```vcl
sub vcl_recv {
    # Assign backend to request
    set req.backend = example_backend;
    
    # Conditional backend assignment
    if (req.url.path ~ "^/api/") {
        set req.backend = api_backend;
    } elsif (req.url.path ~ "^/static/") {
        set req.backend = static_backend;
    }
}
```

### Hostname Requirements
Backends must follow RFC standards:
- **RFC 952**: Alphanumeric, hyphens, and dots
- **RFC 1123**: First character can be letter or digit
- **Fastly Extensions**: Underscores allowed for compatibility

---

## Director Declaration

### Purpose
Directors group backends and define policies for distributing traffic across them, primarily for load balancing and failover.

### Director Policies

#### 1. Random Director
Selects backends randomly based on weights.

```vcl
director random_pool random {
    .quorum = 50%;        # Min healthy weight threshold
    .retries = 3;         # Connection retry attempts
    
    { .backend = F_web1; .weight = 2; }  # 50% traffic
    { .backend = F_web2; .weight = 1; }  # 25% traffic  
    { .backend = F_web3; .weight = 1; }  # 25% traffic
}
```

#### 2. Fallback Director
Tries backends in order until one succeeds.

```vcl
director failover_pool fallback {
    { .backend = F_primary; }      # Try first
    { .backend = F_secondary; }    # Then this
    { .backend = F_emergency; }    # Finally this
}
```

#### 3. Hash Director (Content-based)
Routes based on cache key for consistent content placement.

```vcl
director content_pool hash {
    .quorum = 20%;
    
    { .backend = F_shard1; .weight = 1; }
    { .backend = F_shard2; .weight = 1; }
    { .backend = F_shard3; .weight = 1; }
}
```

#### 4. Client Director (Session Affinity)
Routes based on client identity for sticky sessions.

```vcl
director session_pool client {
    .quorum = 30%;
    
    { .backend = F_app1; .weight = 1; }
    { .backend = F_app2; .weight = 1; }
    { .backend = F_app3; .weight = 1; }
}

sub vcl_recv {
    # Use custom client identifier
    set client.identity = req.http.Cookie:session_id;
    set req.backend = session_pool;
}
```

#### 5. Consistent Hash Director (Chash)
Advanced consistent hashing with minimal redistribution on changes.

```vcl
director consistent_pool chash {
    .key = object;           # or 'client'
    .seed = 12345;           # Hash seed
    .vnodes_per_node = 256;  # Virtual nodes per backend
    .quorum = 25%;
    
    { .backend = F_node1; .id = "node1"; }
    { .backend = F_node2; .id = "node2"; }
    { .backend = F_node3; .id = "node3"; }
}
```

### Director Usage Patterns

#### Basic Load Balancing
```vcl
sub vcl_recv {
    # Simple assignment
    set req.backend = random_pool;
}
```

#### Conditional Director Selection
```vcl
sub vcl_recv {
    if (req.url.path ~ "^/api/") {
        set req.backend = api_pool;
    } elsif (req.url.path ~ "^/static/") {
        set req.backend = static_pool;
    } else {
        set req.backend = web_pool;
    }
}
```

#### Geographic Routing with Fallback
```vcl
director us_pool random {
    { .backend = F_us_east; .weight = 1; }
    { .backend = F_us_west; .weight = 1; }
}

director eu_pool random {
    { .backend = F_eu_west; .weight = 1; }
    { .backend = F_eu_central; .weight = 1; }
}

director global_fallback fallback {
    { .backend = F_global1; }
    { .backend = F_global2; }
}

sub vcl_recv {
    if (client.geo.continent_code == "NA") {
        if (backend.F_us_east.healthy || backend.F_us_west.healthy) {
            set req.backend = us_pool;
        } else {
            set req.backend = global_fallback;
        }
    } elsif (client.geo.continent_code == "EU") {
        if (backend.F_eu_west.healthy || backend.F_eu_central.healthy) {
            set req.backend = eu_pool;
        } else {
            set req.backend = global_fallback;
        }
    } else {
        set req.backend = global_fallback;
    }
}
```

### Health and Quorum

#### Quorum Configuration
```vcl
director high_availability random {
    .quorum = 75%;  # Need 75% healthy weight
    
    { .backend = F_primary1; .weight = 4; }  # 40% capacity
    { .backend = F_primary2; .weight = 4; }  # 40% capacity
    { .backend = F_backup; .weight = 2; }    # 20% capacity
}
```

#### Health Status Checking
```vcl
sub vcl_recv {
    # Check individual backend health
    if (!backend.F_primary.healthy) {
        set req.backend = F_backup;
    }
    
    # Check director health
    if (req.backend.healthy) {
        # Director has enough healthy backends
        return(lookup);
    } else {
        # All backends unhealthy or quorum not met
        error 503 "Service temporarily unavailable";
    }
}
```

### Shielding Integration
Directors require special handling with shielding:

```vcl
# Create shielding placeholder
backend shield_placeholder {
    .host = "127.0.0.1";  # Internal routing only
    .shield = "iad-va-us";
}

# Real backends without shielding
backend real_backend1 {
    .host = "origin1.example.com";
    # No .shield setting
}

backend real_backend2 {
    .host = "origin2.example.com";
    # No .shield setting
}

# Director with real backends
director origin_pool random {
    { .backend = F_real_backend1; .weight = 1; }
    { .backend = F_real_backend2; .weight = 1; }
}

# Add false condition to real backends via UI/API
# Condition: false

sub vcl_miss {
    if (req.backend == F_shield_placeholder) {
        set req.backend = origin_pool;
    }
}

sub vcl_pass {
    if (req.backend == F_shield_placeholder) {
        set req.backend = origin_pool;
    }
}
```

---

## Table Declaration

### Purpose
Tables create key-value stores for static data lookup within VCL.

> **💡 Tip**: For dynamic data that can change without service updates, use [Dictionaries](/documentation/guides/concepts/edge-state/dynamic-config/#dictionaries) via API instead.

### Basic Syntax
```vcl
table redirects {
    "/old/path": "https://new.domain.com/new/path",
    "/another/path": "/updated/path",
    "/legacy": "https://example.com/modern",
}
```

### Typed Tables
```vcl
# STRING table (default)
table string_data {
    "key1": "value1",
    "key2": "value2",
}

# INTEGER table
table rate_limits INTEGER {
    "premium": 1000,
    "standard": 500,
    "basic": 100,
}

# BACKEND table for routing
table backend_routes BACKEND {
    "api.example.com": F_api_backend,
    "static.example.com": F_static_backend,
    "www.example.com": F_web_backend,
}

# BOOL table for feature flags
table features BOOL {
    "new_ui": true,
    "beta_feature": false,
    "maintenance_mode": false,
}

# IP table for server lists
table server_ips IP {
    "primary": "192.0.2.1",
    "secondary": "198.51.100.1",
    "backup": "203.0.113.1",
}

# RTIME table for timeouts
table timeouts RTIME {
    "api": 30s,
    "static": 3600s,
    "dynamic": 60s,
}
```

### Table Operations

#### Basic Lookup Functions
```vcl
# Check if key exists
if (table.contains(redirects, req.url.path)) {
    # Key exists in table
}

# Get value with fallback
set var.new_url = table.lookup(redirects, req.url.path, "default_value");

# Typed lookups
set var.limit = table.lookup_integer(rate_limits, "premium", 100);
set var.backend = table.lookup_backend(backend_routes, req.http.Host, F_default);
set var.enabled = table.lookup_bool(features, "new_ui", false);
```

### Practical Examples

#### URL Redirects
```vcl
table permanent_redirects {
    "/old-home": "/",
    "/old-about": "/about-us",
    "/products/legacy": "/products",
    "/blog/old-category": "/blog",
}

sub vcl_recv {
    if (table.contains(permanent_redirects, req.url.path)) {
        error 750;
    }
}

sub vcl_error {
    if (obj.status == 750) {
        set obj.status = 301;
        set obj.http.Location = table.lookup(permanent_redirects, req.url.path);
        set obj.http.Content-Length = "0";
        synthetic "";
        return(deliver);
    }
}
```

#### API Rate Limiting
```vcl
table api_limits INTEGER {
    "tier_premium": 10000,
    "tier_standard": 1000,
    "tier_basic": 100,
}

sub vcl_recv {
    declare local var.user_tier STRING;
    declare local var.rate_limit INTEGER;
    
    set var.user_tier = req.http.X-User-Tier;
    set var.rate_limit = table.lookup_integer(api_limits, var.user_tier, 50);
    
    set req.http.Rate-Limit = var.rate_limit;
}
```

#### Feature Flagging
```vcl
table feature_flags BOOL {
    "new_checkout": true,
    "experimental_ui": false,
    "maintenance_mode": false,
}

sub vcl_recv {
    if (table.lookup_bool(feature_flags, "maintenance_mode", false)) {
        error 503 "Site under maintenance";
    }
    
    if (table.lookup_bool(feature_flags, "new_checkout", false) && req.url.path ~ "^/checkout") {
        set req.url.path = "/new-checkout" + req.url.path;
    }
}
```

#### Backend Routing
```vcl
table service_routes BACKEND {
    "api": F_api_backend,
    "static": F_static_backend,
    "admin": F_admin_backend,
}

sub vcl_recv {
    declare local var.service STRING;
    
    if (req.url.path ~ "^/api/") {
        set var.service = "api";
    } elsif (req.url.path ~ "^/static/") {
        set var.service = "static";  
    } elsif (req.url.path ~ "^/admin/") {
        set var.service = "admin";
    }
    
    if (var.service) {
        set req.backend = table.lookup_backend(service_routes, var.service, F_default_backend);
    }
}
```

#### Custom TTL by Content Type
```vcl
table content_ttls RTIME {
    "image": 2592000s,      # 30 days
    "css": 604800s,         # 7 days
    "js": 86400s,           # 1 day
    "html": 300s,           # 5 minutes
}

sub vcl_fetch {
    declare local var.content_type STRING;
    declare local var.ttl RTIME;
    
    if (beresp.http.Content-Type ~ "image/") {
        set var.content_type = "image";
    } elsif (beresp.http.Content-Type ~ "text/css") {
        set var.content_type = "css";
    } elsif (beresp.http.Content-Type ~ "javascript") {
        set var.content_type = "js";
    } elsif (beresp.http.Content-Type ~ "text/html") {
        set var.content_type = "html";
    }
    
    if (var.content_type) {
        set var.ttl = table.lookup_rtime(content_ttls, var.content_type, 3600s);
        set beresp.ttl = var.ttl;
    }
}
```

### Table Limitations
- **Maximum items**: 1000 by default (contact support for larger limits)
- **Key length**: Reasonable limits for performance
- **Static data**: Cannot be modified at runtime (use Dictionaries for dynamic data)

---

## Ratecounter Declaration

### Purpose
Ratecounters track request increments against keys to estimate rates for implementing rate limiting.

> **⚠️ Important**: Requires Edge Rate Limiting product enabled by Fastly employee.

### Basic Declaration
```vcl
ratecounter request_rate {
    # No properties - empty block
}
```

### Multiple Ratecounters
```vcl
ratecounter api_requests {
    # Track API request rates
}

ratecounter login_attempts {
    # Track login attempt rates  
}

ratecounter download_requests {
    # Track download rates
}
```

### Ratecounter Characteristics

#### Time Windows
- **1 second window**: `ratecounter.{NAME}.bucket.1s`
- **10 second window**: `ratecounter.{NAME}.bucket.10s` 
- **60 second window**: `ratecounter.{NAME}.bucket.60s`

#### Window Behavior
- **Fixed windows**: Aligned to whole seconds
- **Incomplete windows**: Current window includes partial time
- **Example**: At 12:01:03.458, the 10s window covers 12:00:54.000 to 12:01:03.458

#### Capacity and Sync
- **Capacity**: 200,000 entries per site
- **Eviction**: LRU (least recently incremented)
- **Synchronization**: Distributed across cache nodes in site
- **Initial state**: Zero counts until synchronized

### Basic Usage with ratelimit.check_rate()
```vcl
penaltybox blocked_clients {
    # Empty declaration
}

ratecounter api_rate {
    # Empty declaration  
}

sub vcl_recv {
    # Check if client exceeded 100 RPS over 10 seconds
    if (ratelimit.check_rate(
        client.ip,          # Client identifier
        api_rate,           # Rate counter
        1,                  # Increment by 1
        10,                 # 10 second window
        100,                # 100 RPS limit
        blocked_clients,    # Penalty box
        15m                 # 15 minute penalty
    )) {
        error 429 "Too Many Requests";
    }
}
```

### Advanced Usage Examples

#### API Key-Based Rate Limiting
```vcl
ratecounter api_counter {
}

penaltybox api_penalties {
}

sub vcl_recv {
    declare local var.api_key STRING;
    declare local var.rate_limit INTEGER;
    
    set var.api_key = req.http.X-API-Key;
    
    if (!var.api_key) {
        error 401 "API key required";
    }
    
    # Different limits for different tiers
    if (var.api_key ~ "^premium_") {
        set var.rate_limit = 1000;
    } elsif (var.api_key ~ "^standard_") {
        set var.rate_limit = 500;
    } else {
        set var.rate_limit = 100;
    }
    
    if (ratelimit.check_rate(
        var.api_key,
        api_counter,
        1,
        60,                    # 1 minute window
        var.rate_limit,
        api_penalties,
        60m                    # 1 hour penalty
    )) {
        error 429 "Rate limit exceeded for API key";
    }
}
```

#### Path-Specific Rate Limiting
```vcl
ratecounter search_requests {
}

ratecounter upload_requests {
}

penaltybox search_abusers {
}

penaltybox upload_abusers {
}

sub vcl_recv {
    declare local var.client_key STRING;
    set var.client_key = client.ip;
    
    if (req.url.path ~ "^/api/search") {
        if (ratelimit.check_rate(
            var.client_key,
            search_requests,
            1,
            60,                # 1 minute window
            60,                # 60 searches per minute
            search_abusers,
            10m                # 10 minute penalty
        )) {
            error 429 "Search rate limit exceeded";
        }
    } elsif (req.url.path ~ "^/api/upload") {
        if (ratelimit.check_rate(
            var.client_key,
            upload_requests,
            1,
            60,                # 1 minute window
            10,                # 10 uploads per minute
            upload_abusers,
            30m                # 30 minute penalty
        )) {
            error 429 "Upload rate limit exceeded";
        }
    }
}
```

### Dual Rate Limiting (Burst + Sustained)
```vcl
ratecounter sustained_rate {
}

ratecounter burst_rate {
}

penaltybox rate_limited_clients {
}

sub vcl_recv {
    declare local var.client_id STRING;
    set var.client_id = client.ip;
    
    # Check both sustained and burst rates
    if (ratelimit.check_rates(
        var.client_id,
        sustained_rate,     # First counter
        1,                  # Delta 1
        60,                 # 60 second window
        1000,               # 1000 requests per minute sustained
        burst_rate,         # Second counter
        1,                  # Delta 2  
        1,                  # 1 second window
        