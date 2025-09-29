# Fastly VCL Complete Guide

## Table of Contents
1. [About Fastly VCL](#about-fastly-vcl)
2. [Working with Custom VCL](#working-with-custom-vcl)
3. [Writing VCL Code](#writing-vcl-code)
4. [VCL Best Practices](#vcl-best-practices)
5. [Regular Expression Cheat Sheet](#regular-expression-cheat-sheet)
6. [Quick Reference](#quick-reference)

---

## About Fastly VCL

### Overview

Fastly VCL is a domain-specific programming language evolved from the Varnish proxy cache, forming a core part of Fastly's platform architecture. This scripting language is intentionally limited in scope, allowing it to run extremely fast while maintaining network security and making it available to all requests passing through Fastly.

**Key Characteristics:**
- Extremely fast execution
- Network-secure by design  
- Available to all requests
- Domain-specific language (DSL)
- Based on Varnish VCL

### VCL Service Architecture

Unlike traditional applications, VCL services don't provide a single entry point. Instead, Fastly exposes built-in subroutines as "hooks" that execute at significant moments during each HTTP request's lifecycle. Your uploaded code functions as configuration rather than a standalone application.

**Benefits:**
- Changes deployed globally without downtime
- Automatic compilation and distribution
- No maintenance windows required
- Mix custom and Fastly-generated VCL

> **⚠️ Important**: Personal data should not be incorporated into VCL. See [Fastly's Compliance FAQ](https://www.fastly.com/trust/faq) for details.

### The VCL Request Lifecycle

| Subroutine | Trigger Point | Default Return | Alternative Returns |
|------------|---------------|----------------|-------------------|
| **`vcl_recv`** | Client request received | `lookup` | `pass`, `error`, `upgrade` |
| **`vcl_hash`** | Cache key calculation | `hash` | - |
| **`vcl_hit`** | Object found in cache | `deliver` | `pass`, `error` |
| **`vcl_miss`** | Cache miss, preparing backend fetch | `fetch` | `deliver_stale`, `pass`, `error` |
| **`vcl_pass`** | Cache bypassed, preparing backend fetch | `pass` | - |
| **`vcl_fetch`** | Origin response headers received | `deliver` | `deliver_stale`, `pass`, `error` |
| **`vcl_error`** | Error triggered | `deliver` | - |
| **`vcl_deliver`** | Preparing response delivery | `deliver` | - |
| **`vcl_log`** | Response sent to client | `deliver` | - |

#### Special Return States
- **`error`**: Transfers control to `vcl_error`
- **`restart`**: Restarts request processing from `vcl_recv`  
- **`upgrade`**: Creates managed WebSocket connection

### VCL Integration Methods

#### 1. VCL Generative Objects
High-level configuration objects that generate VCL automatically:

| Object | Purpose | Configuration Method |
|--------|---------|---------------------|
| **Header** | Set HTTP headers/VCL variables | Web interface, API |
| **Response Object** | Custom error pages | Web interface, API |
| **Condition** | Conditional logic | Web interface, API |
| **Apex Redirect** | Domain redirects | API only |
| **Cache Settings** | Override caching behavior | Web interface, API |
| **Gzip** | Compression settings | Web interface, API |
| **HTTP3** | Enable HTTP/3 | Web interface |
| **Rate Limiter** | Rate limiting rules | Web interface, API |
| **Request Settings** | Request modifications | Web interface, API |
| **Service Settings** | Global service config | API only |

#### 2. VCL Snippets
Insert raw VCL code into subroutines alongside Fastly-generated code:

**Regular Snippets:**
- Versioned with service configuration
- Require new version for changes
- Can be rolled back with service
- Good for logical operations (routing, headers, auth)

**Dynamic Snippets:**  
- Not versioned
- Changes apply immediately
- Survive service rollbacks
- Good for generated logic or data

#### 3. Custom VCL
Upload complete VCL source files that replace Fastly-generated VCL:

**Requirements:**
- Must include Fastly macro placeholders
- Complete control over VCL logic
- Can include multiple files

### VCL Boilerplate Template

```vcl
sub vcl_recv {
    #FASTLY recv
    
    # Normally, consider requests other than GET and HEAD uncacheable
    if (req.method != "HEAD" && req.method != "GET" && req.method != "FASTLYPURGE") {
        return(pass);
    }
    
    return(lookup);
}

sub vcl_hash {
    set req.hash += req.url;
    set req.hash += req.http.host;
    #FASTLY hash
    return(hash);
}

sub vcl_hit {
    #FASTLY hit
    return(deliver);
}

sub vcl_miss {
    #FASTLY miss
    return(fetch);
}

sub vcl_pass {
    #FASTLY pass
    return(pass);
}

sub vcl_fetch {
    #FASTLY fetch
    
    # Unset headers that reduce cacheability for image optimization
    if (req.http.X-Fastly-Imageopto-Api) {
        unset beresp.http.Set-Cookie;
        unset beresp.http.Vary;
    }
    
    # Log restarts for debugging
    if (req.restarts > 0) {
        set beresp.http.Fastly-Restarts = req.restarts;
    }
    
    # Don't cache responses with Set-Cookie
    if (beresp.http.Set-Cookie) {
        return(pass);
    }
    
    # Respect private and no-store directives
    if (beresp.http.Cache-Control ~ "(?:private|no-store)") {
        return(pass);
    }
    
    # Set default TTL if none provided
    if (!beresp.http.Expires && !beresp.http.Surrogate-Control ~ "max-age" && !beresp.http.Cache-Control ~ "(?:s-maxage|max-age)") {
        set beresp.ttl = 3600s;
        
        # Longer TTL for Image Optimizer
        if (req.http.X-Fastly-Imageopto-Api) {
            set beresp.ttl = 2592000s; # 30 days
            set beresp.http.Cache-Control = "max-age=2592000, public";
        }
    }
    
    return(deliver);
}

sub vcl_error {
    #FASTLY error
    return(deliver);
}

sub vcl_deliver {
    #FASTLY deliver
    return(deliver);
}

sub vcl_log {
    #FASTLY log
}
```

### Constraints and Limitations

| Item | Limit | Implications |
|------|-------|-------------|
| **URL size** | 8KB | VCL processing skipped, "Too long request string" error |
| **Cookie header** | 32KB | Header unset, `Fastly-Cookie-Overflow` header added |
| **Request headers** | 69KB total, 255 count | Connection closed or 502/503 errors |
| **Response headers** | 69KB total, 96 count | 503 "backend read error" |
| **req.body size** | 8KB | Larger requests have empty req.body |
| **Surrogate key** | 1KB | Purge API requests fail |
| **VCL file size** | 1MB | API upload fails |
| **Total VCL** | 2MB | Service compilation fails |
| **Restarts** | 10 max | 503 error after limit |
| **Dictionary items** | 1000 max, 8KB each | API creation fails |

---

## Working with Custom VCL

### Creating Custom VCL Files

**Steps:**
1. Log in to [manage.fastly.com](https://manage.fastly.com)
2. Select your service
3. **Edit configuration** → **Clone active version**
4. Navigate to **VCL** → **Custom VCL**
5. Click **Upload Custom VCL**
6. Enter name and click **Insert boilerplate code**
7. Edit the boilerplate with your custom logic
8. Click **Add**
9. **Activate** the new version

> **Note**: The first custom VCL file automatically becomes your main VCL file.

### Managing VCL Files

#### Editing Existing Files
1. **VCL** → **Custom VCL** → Select file
2. Click **Edit**
3. Make changes in VCL editor
4. **Save** → **Activate**

#### Downloading VCL
1. Find file in Custom VCL list
2. Click **three dots** → **Download**

#### Uploading VCL Files
1. **Upload custom VCL file**
2. Enter name (must match include references)
3. **Upload config file** → Select file
4. **Add** → **Activate**

### Using Multiple VCL Files

**Setup Process:**
1. **Isolate VCL portions** into separate files
2. **Upload each file** with unique names
3. **Include in main VCL**: `include "Included VCL";`
4. **Set main VCL file** if different from first uploaded

**Example Structure:**
```
main.vcl
├── include "auth-logic";
├── include "caching-rules";  
└── include "logging-config";
```

**Changing Main VCL File:**
1. Click **three dots** next to desired main file
2. Select **Set as main config**
3. **Activate** changes

### VCL Preview and Debugging

#### Previewing Before Activation
1. Navigate to service overview
2. Click **Show VCL**
3. Review complete generated VCL
4. Use **Fullscreen** for better viewing

#### Handling VCL Errors
1. **Warning indicator** appears above VCL tabs
2. Click warning to see error list
3. Click specific error to highlight in code
4. Fix errors and re-activate

**Common Error Types:**
- Syntax errors
- Undefined variables
- Missing macro placeholders
- Invalid subroutine returns

---

## Writing VCL Code

### Manipulating Headers

#### Setting and Unsetting Headers

**Header Patterns:**
- **Client request**: `req.http.{header}` in `vcl_recv`
- **Backend request**: `bereq.http.{header}` in `vcl_miss`/`vcl_pass`
- **Backend response**: `beresp.http.{header}` in `vcl_fetch`  
- **Client response**: `resp.http.{header}` in `vcl_deliver`
- **Synthetic response**: `obj.http.{header}` in `vcl_error`

```vcl
# In vcl_fetch - modify backend response
set beresp.http.Cache-Control = "public, max-age=3600";
unset beresp.http.x-goog-request-id;

# In vcl_deliver - modify client response  
set resp.http.X-Cache-Status = "HIT";
unset resp.http.Server;
```

#### Common Header Use Cases

| Use Case | Location | Example |
|----------|----------|---------|
| Remove credentials | `vcl_recv` | `unset req.http.Cookie;` |
| Add authentication | `vcl_miss` | `set bereq.http.Authorization = "Bearer " + token;` |
| Set browser cache TTL | `vcl_fetch` | `set beresp.http.Cache-Control = "max-age=3600";` |
| Set cookies | `vcl_deliver` | `add resp.http.Set-Cookie = "session=abc123";` |

### URL and Query String Manipulation

#### URL Variables
- **`req.url`**: Complete URL path and query string
- **`req.url.path`**: Path portion only
- **`req.url.qs`**: Query string portion only
- **`req.url.ext`**: File extension

#### Query String Functions
```vcl
# Get query parameter value
set var.user_id = querystring.get(req.url, "user_id");

# Add/modify query parameter
set req.url = querystring.set(req.url, "version", "2.1");

# Remove unwanted parameters (keep only specified ones)
set req.url = querystring.filter(req.url, "param1,param2,param3");
```

#### Backend Routing by URL
```vcl
# Route different paths to different backends
if (req.url.path ~ "^/api/") {
    set req.backend = F_api_backend;
} elsif (req.url.path ~ "^/static/") {
    set req.backend = F_static_backend;
} elsif (req.url.path ~ "^/admin/") {
    set req.backend = F_admin_backend;
} else {
    set req.backend = F_web_backend;
}
```

### Cookie Handling

#### Reading Cookies
```vcl
# Access specific cookie using subfield syntax
if (req.http.Cookie:session_id ~ "^([0-9a-f]+)\.(\d+)\.([\w-]+)$") {
    set req.http.Session-ID = re.group.1;
    set req.http.Credit-Count = re.group.2; 
    set req.http.Display-Name = re.group.3;
}

# Check if cookie exists
if (req.http.Cookie:auth) {
    # Cookie exists, proceed with authentication
    set req.http.Authenticated = "true";
}
```

#### Setting Cookies
```vcl
# In vcl_deliver - set cookies on client response
add resp.http.Set-Cookie = "session_id=abc123; Max-Age=86400; Path=/; Secure; HttpOnly";
add resp.http.Set-Cookie = "preferences=theme:dark; Max-Age=2592000; Path=/";

# Prevent caching when setting cookies
set resp.http.Cache-Control = "private, no-store";
```

### Logging

```vcl
# Basic logging syntax
log "syslog " + req.service_id + " my-endpoint :: " + req.url;

# Log with structured data
log "syslog " + req.service_id + " access-log :: " +
    "method=" + req.method + " " +
    "url=" + req.url + " " +
    "ip=" + client.ip + " " +
    "user_agent=" + req.http.User-Agent;

# Conditional logging
if (req.url ~ "^/api/") {
    log "syslog " + req.service_id + " api-log :: API request: " + req.url;
}
```

### Cache Control

#### Setting Cache TTL
```vcl
# In vcl_fetch - control edge cache
set beresp.ttl = 30m;  # Cache for 30 minutes
set beresp.stale_while_revalidate = 1h;  # Serve stale for 1 hour while revalidating
set beresp.stale_if_error = 24h;  # Serve stale for 24 hours on errors

# Override based on content type
if (beresp.http.Content-Type ~ "image/") {
    set beresp.ttl = 7d;  # Images cached longer
} elsif (beresp.http.Content-Type ~ "text/html") {
    set beresp.ttl = 5m;  # HTML cached shorter
}
```

#### Cache Bypass
```vcl
# In vcl_recv - bypass cache entirely
if (req.method == "POST" || req.url ~ "\?nocache=1") {
    return(pass);
}

# In vcl_fetch - don't cache specific responses  
if (beresp.http.Set-Cookie || beresp.http.Cache-Control ~ "private") {
    return(pass);
}
```

### Synthetic Responses

#### Creating Custom Error Pages
```vcl
# In vcl_recv - trigger custom error
if (req.http.User-Agent ~ "BadBot") {
    error 603 "Blocked";
}

# In vcl_error - handle custom error
if (obj.status == 603) {
    set obj.status = 403;
    set obj.http.Content-Type = "text/html";
    synthetic {"
<!DOCTYPE html>
<html>
<head><title>Access Denied</title></head>
<body>
    <h1>Access Denied</h1>
    <p>Your request has been blocked.</p>
</body>
</html>
    "};
    return(deliver);
}
```

#### JSON API Responses
```vcl
# Generate JSON response
if (req.url == "/api/status") {
    error 200;
}

# In vcl_error
if (obj.status == 200 && req.url == "/api/status") {
    set obj.http.Content-Type = "application/json";
    synthetic {"{"status":"ok","timestamp":"} + now + {""}};
    return(deliver);
}
```

---

## VCL Best Practices

### Code Organization

#### Use Custom Subroutines
```vcl
# Define reusable logic in custom subroutines
sub add_cors_headers {
    set resp.http.Access-Control-Allow-Origin = "*";
    set resp.http.Access-Control-Allow-Methods = "GET, POST, PUT, DELETE";
    set resp.http.Access-Control-Allow-Headers = "Content-Type, Authorization";
}

sub vcl_deliver {
    #FASTLY deliver
    
    # Call custom subroutine
    if (req.http.Origin) {
        call add_cors_headers;
    }
    
    return(deliver);
}
```

#### Comment Your Code
```vcl
# GitHub Issue #123: Add authentication for admin endpoints
# https://github.com/company/project/issues/123
sub authenticate_admin {
    if (!req.http.Authorization) {
        error 401 "Authentication required";
    }
    
    # Verify JWT token (simplified)
    if (req.http.Authorization !~ "^Bearer [A-Za-z0-9\-_]+\.[A-Za-z0-9\-_]+\.[A-Za-z0-9\-_]+$") {
        error 403 "Invalid token format";
    }
}
```

### Choosing the Right PASS Behavior

#### Request Settings (vcl_recv pass)
```vcl
# In vcl_recv - skips cache lookup entirely
if (req.method == "POST" || req.http.Cookie:admin) {
    return(pass);  # No request collapsing, no caching
}
```

**Characteristics:**
- Skips cache lookup
- Disables request collapsing  
- No caching of response
- Best for: Dynamic content, user-specific data

#### Cache Settings (vcl_fetch pass)  
```vcl
# In vcl_fetch - prevents caching but allows request collapsing
if (beresp.http.Set-Cookie) {
    return(pass);  # Creates hit-for-pass object
}
```

**Characteristics:**
- Performs cache lookup first
- Request collapsing still enabled initially
- Creates hit-for-pass object with TTL
- Best for: Responses that occasionally shouldn't be cached

#### Advanced Techniques
```vcl
# Force cache miss but still cache the response
set req.hash_always_miss = true;

# Disable request collapsing but still cache
set req.hash_ignore_busy = true;

# Both together: separate origin requests but still cache responses
set req.hash_always_miss = true;
set req.hash_ignore_busy = true;
```

### Secure Data Extraction

#### ❌ Bad: Using regsub for extraction
```vcl
# DANGEROUS - may leak data if format doesn't match
set var.result = regsub(
    req.http.Cookie:auth, 
    "^.*?:name=([^:]*):.*?$", 
    "\1"
);
```

#### ✅ Good: Using if() function
```vcl
# SAFE - explicit default on failure
set var.result = if(
    req.http.Cookie:auth ~ "^(?:.*:)?name=([^:]*):",
    re.group.1,  # Value if match
    ""           # Default if no match
);
```

#### ✅ Better: Using subfield() function
```vcl
# BEST - purpose-built for key-value extraction
set var.result = subfield(req.http.Cookie:auth, "name", ":");
```

### Header Subfield Operations

#### Reading Subfields
```vcl
# Cookie access
set var.session = req.http.Cookie:session_id;
set var.prefs = req.http.Cookie:preferences;

# Cache-Control directive access
set var.max_age = resp.http.Cache-Control:max-age;
```

#### Writing Subfields
```vcl
# Set Cache-Control max-age without overwriting other directives
set resp.http.Cache-Control:max-age = "3600";

# Add to Vary header without replacing existing values
set resp.http.Vary:Accept-Encoding = "";  # Empty value for token lists
```

### Boolean Logic and Empty Strings

#### ❌ Wrong: Assuming empty strings are falsy
```vcl
if (req.url.qs) {
    # This ALWAYS executes because empty string is truthy in VCL!
}
```

#### ✅ Correct: Explicit checks
```vcl
# Check for non-empty string
if (std.strlen(req.url.qs) > 0) {
    # Only executes when query string exists
}

# Or check for specific content
if (req.url.qs != "") {
    # Also works
}
```

### Language Selection Best Practices

#### ❌ Don't: Use geolocation for language
```vcl
# BAD - Assumes location = language preference
if (client.geo.country_code == "MX") {
    set req.url = querystring.add(req.url, "lang", "es");
}
```

#### ✅ Do: Use Accept-Language header
```vcl
# GOOD - Respects user's actual language preference
set req.url = querystring.add(
    req.url, 
    "lang", 
    accept.language_lookup("en:es:fr:de:pt", "en", req.http.Accept-Language)
);
```

### Cache Control Gotchas

#### Understanding beresp.ttl vs Cache-Control
```vcl
# In vcl_fetch
set beresp.http.Cache-Control = "max-age=3600";  # NO effect on Fastly TTL
set beresp.ttl = 60s;  # DOES affect Fastly TTL

# Correct approach for both edge and browser caching:
set beresp.ttl = 60s;  # Edge cache TTL
set beresp.http.Cache-Control = "max-age=60";  # Browser cache TTL
```

### Default Overrides Awareness

#### Backend Assignment
```vcl
# ❌ WRONG - Default always overrides conditional
if (req.url ~ "^/api/") {
    set req.backend = F_api_backend;
}
set req.backend = F_default_backend;  # This always wins!

# ✅ CORRECT - Use elsif for mutually exclusive conditions
if (req.url ~ "^/api/") {
    set req.backend = F_api_backend;
} elsif (req.url ~ "^/static/") {
    set req.backend = F_static_backend;
} else {
    set req.backend = F_default_backend;
}
```

### Security: Validate Custom Headers

#### ❌ Insecure: Trusting client headers
```vcl
# DANGEROUS - Client can send this header!
if (req.http.Paywall-State == "allow") {
    return(lookup);
}
```

#### ✅ Secure: Validate header source
```vcl
# SAFE - Only trust headers we set ourselves
if (fastly.ff.visits_this_service == 0 && req.restarts == 0) {
    # First time processing this request
    unset req.http.Paywall-State;  # Remove any client-sent header
    call validate_paywall_status;
}

if (req.http.Paywall-State == "allow") {
    return(lookup);
}
```

### Shield-Safe and Restart-Safe Code

#### Making Operations Run Once

**Method 1: Check if going to origin**
```vcl
# Only modify requests going to actual origin
if (req.backend.is_origin) {
    set bereq.url = "/bucket-name" + bereq.url;
}
```

**Method 2: Make operations idempotent**  
```vcl
# Safe to run multiple times
if (bereq.url !~ "^/bucket-name/") {
    set bereq.url = "/bucket-name" + bereq.url;
}
```

**Method 3: Check first execution**
```vcl
# Only run on first Fastly node (edge POP)
if (fastly.ff.visits_this_service == 0) {
    add resp.http.Set-Cookie = "session=abc123";
    set resp.http.Cache-Control = "private";
}
```

**Method 4: Prevent restart loops**
```vcl
# Only restart once
if (beresp.status == 502 && req.restarts == 0) {
    restart;
}

# Or use a flag
if (beresp.status == 502 && !req.http.restarted-for-502) {
    set req.http.restarted-for-502 = "1";
    restart;
}
```

### Guard Conditions Summary

| Use Case | Guard Condition | Purpose |
|----------|----------------|---------|
| **Origin requests only** | `req.backend.is_origin` | Skip shield hops |
| **Idempotent operations** | Content checks | Safe multiple execution |
| **Edge POP only** | `fastly.ff.visits_this_service == 0` | Skip shield processing |
| **First request only** | `req.restarts == 0` | Prevent restart loops |
| **Clean slate** | `fastly.ff.visits_this_service == 0 && req.restarts == 0` | First-time processing |

---

## Regular Expression Cheat Sheet

### Basic Matching

#### Exact vs Contains
```vcl
# Exact match
if (req.url == "/exact-path") {
    # Only matches "/exact-path"
}

# Contains match  
if (req.url ~ "phrase") {
    # Matches any URL containing "phrase"
}
```

#### Anchoring
```vcl
# Start of string
if (req.http.Host ~ "^www") {
    # Starts with "www"
}

# End of string
if (req.url ~ "\.jpg$") {
    # Ends with ".jpg"
}

# Both anchors
if (req.url ~ "^/api/v[0-9]+/users$") {
    # Exact pattern: /api/v1/users, /api/v2/users, etc.
}
```

### Multiple Matches

#### OR Operator (|)
```vcl
# File extensions
if (req.url ~ "\.(png|jpg|gif|webp)$") {
    # Images: .png, .jpg, .gif, or .webp
}

# HTTP methods
if (req.method ~ "^(GET|HEAD|OPTIONS)$") {
    # Safe HTTP methods
}

# Multiple domains
if (req.http.Host ~ "^(www\.)?(example|test)\.com$") {
    # example.com, www.example.com, test.com, www.test.com
}
```

#### Character Classes
```vcl
# Single character options
if (req.url ~ "\.p[dnt]f$") {
    # Matches .pdf, .pnf, .ptf
}

# Ranges
if (req.url ~ "/v[1-3]/") {
    # Matches /v1/, /v2/, /v3/
}

# Negated character classes
if (req.url ~ "/api/[^/]+/users") {
    # /api/{anything-except-slash}/users
}
```

### Wildcards and Quantifiers

#### Dot (.) - Any Character
```vcl
# Single character wildcard
if (req.url ~ "jp.g$") {
    # Matches jpeg, jpag, jp0g, etc. (but not jpg)
}
```

#### Asterisk (*) - Zero or More
```vcl
# Zero or more characters
if (req.url ~ "jp.*g$") {
    # Matches jpg, jpeg, jpaaaag, etc.
}

# Zero or more digits
if (req.url ~ "/page[0-9]*$") {
    # Matches /page, /page1, /page123, etc.
}
```

#### Plus (+) - One or More
```vcl
# One or more digits  
if (req.url ~ "/user/[0-9]+$") {
    # Matches /user/1, /user/123, but not /user/
}

# One or more word characters
if (req.url ~ "/category/\w+$") {
    # Matches /category/tech, /category/news123
}
```

#### Question Mark (?) - Optional
```vcl
# Optional PHP query string
if (req.url ~ "\.php(\?.*)?$") {
    # Matches .php, .php?foo=bar, .php?, but not .phpa
}

# Optional www
if (req.http.Host ~ "^(www\.)?example\.com$") {
    # Matches example.com or www.example.com
}
```

### Capture Groups

#### Basic Capturing
```vcl
set req.http.Test = "user123admin";

if (req.http.Test ~ "^(user)([0-9]+)(admin)$") {
    set resp.http.Group0 = re.group.0;  # "user123admin" (full match)
    set resp.http.Group1 = re.group.1;  # "user"
    set resp.http.Group2 = re.group.2;  # "123"  
    set resp.http.Group3 = re.group.3;  # "admin"
}
```

#### Practical Capture Examples
```vcl
# Extract API version from URL
if (req.url ~ "^/api/v([0-9]+)/") {
    set req.http.API-Version = re.group.1;
}

# Extract query parameter value
if (req.url ~ "[?&]user_id=([^&]*)") {
    set req.http.User-ID = re.group.1;
}

# Parse user agent  
if (req.http.User-Agent ~ "^(\w+)/([0-9.]+)") {
    set req.http.Browser-Name = re.group.1;
    set req.http.Browser-Version = re.group.2;
}
```

#### Using Captures with if() Function
```vcl
# Simplified extraction with ternary operator
set req.http.User-ID = if(
    req.url ~ "[?&]user_id=([^&]*)",
    re.group.1,
    ""
);

# Complex conditional extraction
set req.http.Cache-Key = if(
    req.url ~ "^/api/([^/]+)/([^/?]+)",
    re.group.1 + ":" + re.group.2,
    "default"
);
```

### Text Replacement

#### Basic Replacement with regsub()
```vcl
# Remove leading www
set req.http.Host = regsub(req.http.Host, "^www\.", "");

# Replace www with api subdomain
set req.http.API-Host = regsub(req.http.Host, "^www\.", "api.");
```

#### Global Replacement with regsuball()
```vcl
# Replace all multiple slashes with single slash
set req.url = regsuball(req.url, "/+", "/");

# Remove all non-alphanumeric characters
set req.http.Clean = regsuball(req.http.Dirty, "[^a-zA-Z0-9]", "");

# Replace multiple whitespace with single space
set req.http.Title = regsuball(req.http.Title, "\s+", " ");
```

### Advanced Patterns

#### Case Insensitive Matching
```vcl
# Add (?i) flag at start
if (req.http.User-Agent ~ "(?i)bot|crawler|spider") {
    # Matches Bot, BOT, crawler, SPIDER, etc.
}

# Case insensitive file extensions
if (req.url ~ "(?i)\.(jpe?g|png|gif|webp)$") {
    # Matches .JPG, .jpeg, .PNG, etc.
}
```

#### Non-Greedy Matching
```vcl
# Greedy (default) - matches as much as possible
if (req.url ~ "/(.*)/(.*)/") {
    # In "/a/b/c/d/", first group gets "a/b/c", second gets "d"
}

# Non-greedy - matches as little as possible  
if (req.url ~ "/(.*?)/(.*?)/") {
    # In "/a/b/c/d/", first group gets "a", second gets "b"
}
```

#### Lookahead and Lookbehind
```vcl
# Positive lookahead - match X followed by Y
if (req.url ~ "admin(?=/secure)") {
    # Matches "admin" only when followed by "/secure"
}

# Negative lookahead - match X not followed by Y
if (req.url ~ "\.js(?!\?v=)") {
    # Matches ".js" not followed by "?v="
}

# Word boundaries
if (req.http.User-Agent ~ "\bbot\b") {
    # Matches whole word "bot", not "robot" or "robotics"
}
```

### Common VCL Regex Patterns

#### URL Path Matching
```vcl
# API endpoints
if (req.url.path ~ "^/api/v[0-9]+/") {
    set req.backend = F_api_backend;
}

# Static assets
if (req.url.path ~ "^/(css|js|images|fonts)/") {
    set req.backend = F_static_backend;
    set beresp.ttl = 7d;
}

# Admin sections
if (req.url.path ~ "^/(admin|dashboard|manage)/") {
    call authenticate_user;
}
```

#### File Extension Handling
```vcl
# Images
if (req.url.ext ~ "^(jpe?g|png|gif|webp|svg)$") {
    set beresp.ttl = 30d;
    unset beresp.http.Set-Cookie;
}

# Documents
if (req.url.ext ~ "^(pdf|docx?|xlsx?|pptx?)$") {
    set resp.http.Content-Disposition = "attachment";
}

# Web assets
if (req.url.ext ~ "^(css|js|woff2?|ttf|eot)$") {
    set beresp.ttl = 7d;
    set beresp.http.Cache-Control = "public, immutable";
}
```

#### User Agent Detection
```vcl
# Mobile devices
if (req.http.User-Agent ~ "(?i)(mobile|android|iphone|ipad|tablet)") {
    set req.http.Device-Type = "mobile";
}

# Bots and crawlers
if (req.http.User-Agent ~ "(?i)(bot|crawler|spider|scraper)") {
    set req.http.Is-Bot = "true";
}

# Specific browsers
if (req.http.User-Agent ~ "Chrome/([0-9]+)") {
    set req.http.Chrome-Version = re.group.1;
}
```

#### IP Address Validation
```vcl
# IPv4 address pattern
if (client.ip ~ "^([0-9]{1,3}\.){3}[0-9]{1,3}$") {
    # Basic IPv4 format check
}

# Private IP ranges
if (client.ip ~ "^(10\.|172\.(1[6-9]|2[0-9]|3[0-1])\.|192\.168\.)") {
    set req.http.Is-Private-IP = "true";
}
```

#### Email Validation (Basic)
```vcl
# Simple email pattern
if (req.http.Email ~ "^[^@]+@[^@]+\.[^@]+$") {
    # Very basic email format check
}
```

---

## Quick Reference

### Essential VCL Variables

| Variable | Context | Description |
|----------|---------|-------------|
| **`req.url`** | `vcl_recv`, `vcl_hash` | Full URL path and query |
| **`req.url.path`** | `vcl_recv`, `vcl_hash` | URL path only |
| **`req.url.qs`** | `vcl_recv`, `vcl_hash` | Query string only |
| **`req.method`** | `vcl_recv` | HTTP method (GET, POST, etc.) |
| **`req.http.{name}`** | `vcl_recv` | Request headers |
| **`req.backend`** | `vcl_recv`, `vcl_miss`, `vcl_pass` | Selected backend |
| **`bereq.url`** | `vcl_miss`, `vcl_pass` | Backend request URL |
| **`bereq.http.{name}`** | `vcl_miss`, `vcl_pass` | Backend request headers |
| **`beresp.ttl`** | `vcl_fetch` | Cache TTL |
| **`beresp.http.{name}`** | `vcl_fetch` | Backend response headers |
| **`resp.http.{name}`** | `vcl_deliver` | Client response headers |
| **`client.ip`** | Any | Client IP address |

### Common Functions

| Function | Purpose | Example |
|----------|---------|---------|
| **`std.strlen()`** | String length | `std.strlen(req.url)` |
| **`regsub()`** | Replace first match | `regsub(req.http.Host, "^www\.", "")` |
| **`regsuball()`** | Replace all matches | `regsuball(req.url, "/+", "/")` |
| **`querystring.get()`** | Get query parameter | `querystring.get(req.url, "id")` |
| **`querystring.set()`** | Set query parameter | `querystring.set(req.url, "v", "2")` |
| **`querystring.filter()`** | Keep only specified params | `querystring.filter(req.url, "id,type")` |
| **`table.lookup()`** | Dictionary lookup | `table.lookup(redirects, req.url)` |
| **`accept.language_lookup()`** | Language negotiation | `accept.language_lookup("en:es", "en", req.http.Accept-Language)` |

### VCL Statements

| Statement | Purpose | Example |
|-----------|---------|---------|
| **`set`** | Assign value | `set req.http.Custom = "value";` |
| **`unset`** | Remove variable/header | `unset req.http.Cookie;` |
| **`add`** | Add to multi-value header | `add resp.http.Set-Cookie = "name=value";` |
| **`return()`** | Exit subroutine | `return(pass);` |
| **`error`** | Trigger error | `error 403 "Forbidden";` |
| **`restart`** | Restart request | `restart;` |
| **`log`** | Write to logs | `log "syslog " + req.service_id + " :: message";` |
| **`synthetic`** | Set response body | `synthetic "Hello World";` |
| **`call`** | Call custom subroutine | `call authenticate_user;` |

### HTTP Status Code Ranges

| Range | Purpose | VCL Usage |
|-------|---------|-----------|
| **200-299** | Success | Standard successful responses |
| **300-399** | Redirection | Use with `error` for redirects |
| **400-499** | Client Error | Client-side error responses |
| **500-599** | Server Error | Server-side error responses |
| **600-699** | Custom | Fastly custom error codes for VCL |

### Conditional Patterns

```vcl
# Basic if/elsif/else
if (condition1) {
    # action1
} elsif (condition2) {
    # action2  
} else {
    # default action
}

# Ternary operator with if()
set var.result = if(condition, "true_value", "false_value");

# Switch-like pattern
if (req.url.path ~ "^/api/") {
    set req.backend = F_api;
} elsif (req.url.path ~ "^/static/") {
    set req.backend = F_static;
} elsif (req.url.path ~ "^/admin/") {
    set req.backend = F_admin;
} else {
    set req.backend = F_default;
}
```

### Performance Tips

1. **Use specific conditions first**
   ```vcl
   # Good - specific first
   if (req.url.path == "/api/health") {
       return(pass);
   } elsif (req.url.path ~ "^/api/") {
       set req.backend = F_api;
   }
   ```

2. **Avoid expensive operations in hot paths**
   ```vcl
   # Cache expensive lookups
   declare local var.user_tier STRING;
   set var.user_tier = table.lookup(user_tiers, req.http.User-ID);
   ```

3. **Use early returns**
   ```vcl
   # Exit early when possible
   if (req.method == "OPTIONS") {
       error 200 "OK";
   }
   ```

### Security Checklist

- ✅ **Validate client headers** before trusting
- ✅ **Sanitize user input** in URLs and headers  
- ✅ **Use HTTPS** for sensitive data
- ✅ **Set appropriate CORS** headers
- ✅ **Remove sensitive headers** from responses
- ✅ **Implement rate limiting** for APIs
- ✅ **Log security events** for monitoring
- ✅ **Use secure cookie attributes** (HttpOnly, Secure, SameSite)

### Debugging Techniques

#### Add Debug Headers
```vcl
# In vcl_deliver
set resp.http.X-Debug-Backend = req.backend;
set resp.http.X-Debug-Restarts = req.restarts;
set resp.http.X-Debug-FF-Visits = fastly.ff.visits_this_service;
```

#### Conditional Logging
```vcl
# Log only specific conditions
if (req.http.Debug == "1") {
    log "syslog " + req.service_id + " debug :: " + 
        "url=" + req.url + " backend=" + req.backend;
}
```

#### Use VCL Comments for Temporary Debug
```vcl
# TODO: Remove after debugging issue #123
set resp.http.X-Temp-Debug = req.http.User-Agent;
```

### Migration from Generated VCL

When converting from UI-generated VCL to custom VCL:

1. **Export current VCL** via "Show VCL"
2. **Start with boilerplate** template
3. **Copy relevant logic** into appropriate subroutines
4. **Remove UI objects** that conflict with custom logic
5. **Test thoroughly** before activating
6. **Use version control** for VCL files

### Common Gotchas

1. **Empty strings are truthy**
   ```vcl
   # Wrong
   if (req.url.qs) { }  # Always true!
   
   # Right  
   if (std.strlen(req.url.qs) > 0) { }
   ```

2. **beresp.http.Cache-Control doesn't affect Fastly TTL**
   ```vcl
   # Wrong
   set beresp.http.Cache-Control = "max-age=3600";  # No effect on Fastly
   
   # Right
   set beresp.ttl = 3600s;  # Controls Fastly TTL
   ```

3. **Default assignments override conditionals**
   ```vcl
   # Wrong
   if (req.url ~ "^/api/") { set req.backend = F_api; }
   set req.backend = F_default;  # This always wins!
   
   # Right - use elsif pattern
   ```

4. **Shield and restart safety**
   ```vcl
   # Shield-safe header modification
   if (fastly.ff.visits_this_service == 0) {
       set resp.http.Set-Cookie = "session=abc";
   }
   
   # Restart-safe error handling
   if (beresp.status == 502 && req.restarts == 0) {
       restart;
   }
   ```

### Resources and Tools

- **[Fastly VCL Reference](https://www.fastly.com/documentation/reference/vcl/)** - Complete VCL syntax reference
- **[Fastly Fiddle](https://fiddle.fastlylabs.com/)** - Interactive VCL testing tool
- **[Code Examples Gallery](https://www.fastly.com/documentation/solutions/examples/)** - Common use case implementations
- **[VCL Snippets Library](https://github.com/fastly/fastly-vcl-examples)** - Community VCL examples
- **[Fastly CLI](https://github.com/fastly/cli)** - Command-line interface for VCL management

---

## Conclusion

This comprehensive guide covers the essential aspects of working with Fastly VCL, from basic concepts to advanced techniques. Remember:

- **Start simple** with VCL generative objects or snippets
- **Use custom VCL** for complex logic requiring full control  
- **Follow best practices** for security, performance, and maintainability
- **Test thoroughly** using preview and staging environments
- **Monitor and log** VCL behavior in production
- **Keep learning** from the official documentation and community examples

VCL is a powerful tool that enables sophisticated edge computing logic while maintaining high performance. With practice and adherence to best practices, you can build robust, secure, and maintainable edge applications that scale globally with Fastly's network.

---

*Last Updated: January 2025*