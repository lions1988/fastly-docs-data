# Fastly VCL Operators Reference Guide

## Table of Contents
1. [Introduction to VCL Operators](#introduction-to-vcl-operators)
2. [Operator Precedence](#operator-precedence)
3. [String Operations](#string-operations)
4. [Conditional Operators](#conditional-operators)
5. [Comparison Operators](#comparison-operators)
6. [Assignment Operators](#assignment-operators)
7. [Arithmetic Operations](#arithmetic-operations)
8. [Bitwise Operations](#bitwise-operations)
9. [Logical Operations](#logical-operations)
10. [Special Cases and Edge Conditions](#special-cases-and-edge-conditions)
11. [Practical Examples](#practical-examples)
12. [Best Practices](#best-practices)
13. [Quick Reference](#quick-reference)

---

## Introduction to VCL Operators

VCL operators are symbols that perform operations on operands (variables, literals, expressions). They enable you to manipulate data, make comparisons, perform calculations, and control program flow.

**Key Characteristics:**
- **Type-aware**: Different operators work with different VCL types
- **Precedence rules**: Define order of evaluation in complex expressions
- **Short-circuit evaluation**: Some operators optimize execution by skipping unnecessary evaluations
- **Assignment variants**: Many operators have compound assignment forms

---

## Operator Precedence

Understanding precedence prevents unexpected behavior in complex expressions.

### Precedence Table (Highest to Lowest)

| Precedence | Operator | Name | Associativity | Example |
|------------|----------|------|---------------|---------|
| **1** | `( )` | Grouping | Left to right | `(a + b) * c` |
| **2** | `!` | Boolean NOT | Right to left | `!condition` |
| **3** | `&&` | Boolean AND | Left to right | `a && b && c` |
| **4** | `||` | Boolean OR | Left to right | `a || b || c` |

### Precedence Examples
```vcl
# Without parentheses: a || b && c reads as a || (b && c)
if (req.method == "GET" || req.method == "POST" && req.url ~ "^/api/") {
    # This means: GET OR (POST AND api path)
}

# With explicit parentheses for clarity
if ((req.method == "GET" || req.method == "POST") && req.url ~ "^/api/") {
    # This means: (GET OR POST) AND api path
}

# Complex expression breakdown
if (client.ip ~ allowed_ips || 
    req.http.Authorization && 
    req.http.X-API-Key ~ "^premium_") {
    # Evaluates as: client.ip ~ allowed_ips || 
    #               (req.http.Authorization && req.http.X-API-Key ~ "^premium_")
}
```

### Best Practice: Use Parentheses
```vcl
# ❌ Unclear precedence
if (a || b && c || d && e) { }

# ✅ Explicit and clear
if (a || (b && c) || (d && e)) { }
```

---

## String Operations

### String Concatenation

#### Implicit Concatenation
```vcl
# Adjacent strings are automatically concatenated
set req.http.Message = "Hello" "World";  # Results in "HelloWorld"
set req.http.Path = "/api" "/v1" "/users"; # Results in "/api/v1/users"
```

#### Explicit Concatenation with `+`
```vcl
# Using + operator
set req.http.Full-URL = "https://" + req.http.Host + req.url;
set req.http.User-Info = "User: " + req.http.X-User-ID + " from " + client.ip;
```

#### Mixed Type Concatenation
```vcl
# Automatic type conversion in concatenation
set req.http.Debug = "Port: " + server.port;  # INTEGER to STRING
set req.http.Stats = "Restarts: " + req.restarts + ", Time: " + now;
```

### Practical String Concatenation Examples

#### Building URLs
```vcl
# Construct redirect URLs
set var.redirect_url = "https://" + req.http.Host + "/new-path" + req.url.qs;

# API endpoint construction
set bereq.url = "/v1/api" + req.url.path + "?key=" + var.api_key;
```

#### Logging and Debug Headers
```vcl
# Comprehensive debug information
set resp.http.X-Debug = "Backend: " + req.backend + 
                       ", IP: " + client.ip + 
                       ", UA: " + req.http.User-Agent;

# Structured logging
log "REQUEST: " + req.method + " " + req.url + 
    " FROM: " + client.ip + 
    " UA: " + req.http.User-Agent;
```

#### Content Assembly
```vcl
# Build JSON response
synthetic {"{"} + 
          {"\"status\":\"ok\","} +
          {"\"timestamp\":\""} + now + {"\""}
          {"}"};

# HTML response building
synthetic "<!DOCTYPE html>" +
          "<html><head><title>" + var.page_title + "</title></head>" +
          "<body><h1>" + var.heading + "</h1></body></html>";
```

---

## Conditional Operators

### Boolean Logic Operators

#### AND Operator (`&&`)
```vcl
# Both conditions must be true
if (req.method == "POST" && req.url ~ "^/api/") {
    # Handle POST to API endpoints
}

# Multiple conditions
if (client.ip ~ corporate_ips && 
    req.http.Authorization && 
    req.url ~ "^/admin/") {
    # Corporate user with auth accessing admin
}
```

#### OR Operator (`||`)
```vcl
# Any condition can be true
if (req.method == "GET" || req.method == "HEAD") {
    # Handle safe methods
}

# Complex alternatives
if (req.http.X-Forwarded-For || 
    req.http.X-Real-IP || 
    client.ip ~ trusted_proxies) {
    # Handle various proxy scenarios
}
```

#### NOT Operator (`!`)
```vcl
# Negate boolean expressions
if (!req.http.Authorization) {
    error 401 "Authentication required";
}

# Negate complex conditions
if (!(req.method == "GET" || req.method == "HEAD")) {
    return(pass);  # Don't cache non-safe methods
}
```

### Short-Circuit Evaluation

**Important**: VCL uses short-circuit evaluation for performance.

```vcl
# Short-circuit AND: if first condition false, second not evaluated
if (req.http.Authorization && expensive_function()) {
    # expensive_function() only called if Authorization header exists
}

# Short-circuit OR: if first condition true, second not evaluated  
if (req.method == "GET" || complex_validation()) {
    # complex_validation() only called for non-GET requests
}
```

### Practical Conditional Examples

#### Authentication Logic
```vcl
sub vcl_recv {
    # Multi-level authentication check
    if (req.url ~ "^/admin/" && 
        !(req.http.Authorization && validate_admin_token()) ||
        client.ip !~ admin_ips) {
        error 403 "Access denied";
    }
    
    # API access control
    if (req.url ~ "^/api/" && 
        (!req.http.X-API-Key || 
         !table.contains(valid_keys, req.http.X-API-Key))) {
        error 401 "Invalid API key";
    }
}
```

#### Content Routing
```vcl
# Smart backend selection
if ((req.url ~ "^/static/" && req.method == "GET") ||
    (req.url.ext ~ "^(css|js|jpg|png)$")) {
    set req.backend = F_static_backend;
} elsif (req.url ~ "^/api/" && 
         (req.method == "GET" || req.method == "POST")) {
    set req.backend = F_api_backend;
} else {
    set req.backend = F_web_backend;
}
```

---

## Comparison Operators

### Equality Operators

#### Equal (`==`)
```vcl
# Exact equality
if (resp.status == 200) {
    set beresp.ttl = 3600s;
}

# String comparison
if (req.http.Host == "api.example.com") {
    set req.backend = F_api_backend;
}

# Note: Only == exists, not ===
```

#### Not Equal (`!=`)
```vcl
# Inequality check
if (req.method != "GET") {
    return(pass);
}

# Multiple exclusions
if (resp.status != 200 && resp.status != 301) {
    set beresp.ttl = 60s;  # Short TTL for errors
}
```

### Pattern Matching

#### Regex Match (`~`)
```vcl
# Pattern matching
if (req.url ~ "^/products/[0-9]+$") {
    set req.http.Content-Type = "product";
}

# User agent detection
if (req.http.User-Agent ~ "(?i)bot|spider|crawler") {
    set req.http.Is-Bot = "true";
}

# File extension matching
if (req.url.path ~ "\.(jpg|png|gif|webp)$") {
    set beresp.ttl = 2592000s;  # 30 days
}
```

#### Regex Non-Match (`!~`)
```vcl
# Negative pattern matching
if (req.url !~ "^/api/") {
    # Not an API request
    set req.http.Request-Type = "web";
}

# Security filtering
if (req.http.User-Agent !~ "^(curl|wget|HTTPie)") {
    # Not a command-line tool
    set req.http.Browser-Request = "true";
}
```

### ACL Matching

#### IP in ACL (`~`)
```vcl
# Check if IP is in ACL
if (client.ip ~ trusted_ips) {
    set req.http.Trusted-Client = "true";
}

# Corporate network check
if (client.ip ~ corporate_networks) {
    set req.backend = F_internal_backend;
}
```

#### IP not in ACL (`!~`)
```vcl
# Check if IP is NOT in ACL
if (client.ip !~ blocked_ips) {
    # Process normal request
    return(lookup);
} else {
    error 403 "Blocked";
}
```

### Numerical Comparisons

#### Greater Than (`>`)
```vcl
# Restart limit
if (req.restarts > 3) {
    error 503 "Too many restarts";
}

# Response size check
if (beresp.body_bytes_written > 1048576) {  # 1MB
    set beresp.ttl = 86400s;  # Long TTL for large files
}
```

#### Less Than (`<`)
```vcl
# Small response optimization
if (beresp.body_bytes_written < 1024) {  # 1KB
    set beresp.ttl = 300s;  # Short TTL for small responses
}

# Time comparison
if (now < var.expiry_time) {
    set req.http.Not-Expired = "true";
}
```

#### Greater/Less Than or Equal (`>=`, `<=`)
```vcl
# HTTP status ranges
if (resp.status >= 400 && resp.status < 500) {
    set resp.http.Error-Type = "client";
} elsif (resp.status >= 500) {
    set resp.http.Error-Type = "server";
}

# Probability-based logic
if (randomint(1, 100) <= 10) {  # 10% chance
    set req.backend = F_experimental_backend;
}
```

### Practical Comparison Examples

#### Content Classification
```vcl
# Multi-condition content routing
if (req.url ~ "^/api/v[1-9]/" && 
    req.method ~ "^(GET|POST|PUT|DELETE)$") {
    set req.backend = F_api_backend;
    set req.http.Content-Type = "api";
} elsif (req.url.path ~ "\.(html|php)$" && 
         req.method == "GET") {
    set req.backend = F_web_backend;
    set req.http.Content-Type = "web";
} elsif (req.url.path ~ "\.(css|js|jpg|png|gif|svg|woff2?)$") {
    set req.backend = F_static_backend;
    set req.http.Content-Type = "static";
    set beresp.ttl = 2592000s;  # 30 days
}
```

#### Security Validation
```vcl
# Comprehensive security checks
sub security_check {
    # Block known bad patterns
    if (req.url ~ "(\.\./|<script|javascript:|vbscript:)" ||
        req.http.User-Agent ~ "(sqlmap|nmap|nikto)" ||
        req.http.Referer ~ "(poker|casino|pharmacy)") {
        error 403 "Blocked";
    }
    
    # Rate limiting by pattern
    if (req.url ~ "^/(login|register|password-reset)" &&
        req.method == "POST") {
        # Apply stricter rate limiting
        set req.http.High-Risk = "true";
    }
}
```

---

## Assignment Operators

### Simple Assignment (`=`)
```vcl
# Basic assignment
set var.user_id = "12345";
set req.http.Custom-Header = "custom-value";
set beresp.ttl = 3600s;
```

### Arithmetic Assignment

#### Addition Assignment (`+=`)
```vcl
# Add to existing value
set var.counter = 10;
set var.counter += 5;  # Now 15

# String concatenation
set var.message = "Hello";
set var.message += " World";  # Now "Hello World"

# Practical example: building query strings
set var.params = "?version=1";
if (req.http.X-Debug) {
    set var.params += "&debug=1";
}
if (req.http.X-Format) {
    set var.params += "&format=" + req.http.X-Format;
}
```

#### Subtraction Assignment (`-=`)
```vcl
# Subtract from value
set var.timeout = 60;
set var.timeout -= 10;  # Now 50

# Practical: decrementing retry counter
set var.retries = 3;
set var.retries -= 1;  # Decrement
```

#### Multiplication Assignment (`*=`)
```vcl
# Multiply value
set var.base_ttl = 300;
if (req.http.X-Cache-Boost) {
    set var.base_ttl *= 2;  # Double the TTL
}
set beresp.ttl = var.base_ttl + "s";
```

#### Division Assignment (`/=`)
```vcl
# Divide value
set var.large_number = 1000;
set var.large_number /= 10;  # Now 100

# Practical: rate limiting calculation
set var.rate_limit = 1000;
if (req.http.X-User-Tier == "basic") {
    set var.rate_limit /= 10;  # 100 for basic users
}
```

#### Remainder Assignment (`%=`)
```vcl
# Modulus operation
set var.number = 17;
set var.number %= 5;  # Now 2 (17 mod 5)

# Practical: load balancing
set var.server_id = std.atoi(substr(digest.hash_md5(client.ip), 0, 8));
set var.server_id %= 3;  # 0, 1, or 2
```

### Bitwise Assignment

#### Bitwise OR Assignment (`|=`)
```vcl
# Set specific bits
set var.flags = 0;
set var.flags |= 1;   # Set bit 0
set var.flags |= 4;   # Set bit 2, now flags = 5
```

#### Bitwise AND Assignment (`&=`)
```vcl
# Clear specific bits using mask
set var.permissions = 255;  # All bits set
set var.permissions &= 240; # Keep only upper 4 bits
```

#### Bitwise XOR Assignment (`^=`)
```vcl
# Toggle specific bits
set var.toggle = 5;   # Binary: 101
set var.toggle ^= 3;  # XOR with 011, result: 110 (6)
```

### Shift and Rotate Assignment

#### Left Shift Assignment (`<<=`)
```vcl
# Multiply by powers of 2
set var.value = 5;
set var.value <<= 2;  # Shift left 2 positions: 5 * 4 = 20
```

#### Right Shift Assignment (`>>=`)
```vcl
# Divide by powers of 2
set var.value = 20;
set var.value >>= 2;  # Shift right 2 positions: 20 / 4 = 5
```

#### Rotate Left Assignment (`rol=`)
```vcl
# Rotate bits left
set var.bits = 0x12345678;
set var.bits rol= 4;  # Rotate left 4 positions
```

#### Rotate Right Assignment (`ror=`)
```vcl
# Rotate bits right
set var.bits = 0x12345678;
set var.bits ror= 4;  # Rotate right 4 positions
```

### Logical Assignment

#### Logical AND Assignment (`&&=`)
```vcl
# Combine boolean conditions
set var.is_valid = true;
set var.is_valid &&= (req.http.Authorization != "");
set var.is_valid &&= (client.ip ~ allowed_ips);

# Short-circuit: second condition only evaluated if first is true
```

#### Logical OR Assignment (`||=`)
```vcl
# Set default values
set var.use_cache = false;
set var.use_cache ||= (req.method == "GET");
set var.use_cache ||= (req.method == "HEAD");

# Short-circuit: second condition only evaluated if first is false
```

### Practical Assignment Examples

#### Configuration Building
```vcl
# Build cache configuration
declare local var.cache_ttl INTEGER;
declare local var.cache_key STRING;

set var.cache_ttl = 300;  # Base TTL

# Adjust TTL based on content type
if (req.url.ext == "css" || req.url.ext == "js") {
    set var.cache_ttl *= 24;  # 24x longer for assets
} elsif (req.url.path ~ "^/api/") {
    set var.cache_ttl /= 5;   # 5x shorter for API
}

# Build cache key
set var.cache_key = req.url.path;
set var.cache_key += "|";
set var.cache_key += req.http.Accept-Language;

if (req.http.X-Mobile) {
    set var.cache_key += "|mobile";
}
```

#### Feature Flag Processing
```vcl
# Feature flag accumulation
declare local var.features INTEGER;
set var.features = 0;

# Set feature bits
if (table.lookup_bool(feature_flags, "new_ui", false)) {
    set var.features |= 1;  # Bit 0: new UI
}

if (table.lookup_bool(feature_flags, "beta_api", false)) {
    set var.features |= 2;  # Bit 1: beta API
}

if (req.http.Cookie ~ "premium=true") {
    set var.features |= 4;  # Bit 2: premium features
}

set req.http.X-Features = var.features;
```

---

## Arithmetic Operations

### Basic Arithmetic in Assignments

VCL doesn't have standalone arithmetic expressions, but supports arithmetic in assignment contexts:

```vcl
# Basic operations
set var.result = 10;
set var.result += 5;   # Addition: 15
set var.result -= 3;   # Subtraction: 12  
set var.result *= 2;   # Multiplication: 24
set var.result /= 4;   # Division: 6
set var.result %= 4;   # Remainder: 2
```

### Practical Arithmetic Examples

#### Cache TTL Calculations
```vcl
# Dynamic TTL based on content type and user tier
declare local var.base_ttl INTEGER;
set var.base_ttl = 300;  # 5 minutes base

if (req.url.path ~ "\.(css|js|jpg|png)$") {
    set var.base_ttl *= 288;  # 24 hours for static assets
} elsif (req.url.path ~ "^/api/") {
    set var.base_ttl /= 5;    # 1 minute for API
}

# User tier multiplier
if (req.http.X-User-Tier == "premium") {
    set var.base_ttl *= 2;    # 2x longer for premium users
} elsif (req.http.X-User-Tier == "basic") {
    set var.base_ttl /= 2;    # 2x shorter for basic users
}

set beresp.ttl = var.base_ttl + "s";
```

#### Load Balancing Calculations
```vcl
# Hash-based load balancing with weighted distribution
declare local var.hash_value INTEGER;
declare local var.server_weight INTEGER;

# Generate hash from client IP
set var.hash_value = std.atoi(substr(digest.hash_md5(client.ip), 0, 8));

# Apply modulo for server selection
set var.hash_value %= 100;  # 0-99 range

# Weighted server selection
if (var.hash_value < 50) {
    set req.backend = F_server_1;  # 50% traffic
} elsif (var.hash_value < 80) {
    set req.backend = F_server_2;  # 30% traffic
} else {
    set req.backend = F_server_3;  # 20% traffic
}
```

#### Rate Limiting Mathematics
```vcl
# Calculate rate limit based on user tier and time of day
declare local var.base_limit INTEGER;
declare local var.time_multiplier INTEGER;
declare local var.current_hour INTEGER;

set var.base_limit = 100;  # Base rate limit
set var.current_hour = std.atoi(std.strftime(now, "%H"));

# Time-based adjustment (higher during business hours)
if (var.current_hour >= 9 && var.current_hour <= 17) {
    set var.base_limit *= 2;  # Double during business hours
} else {
    set var.base_limit /= 2;  # Half during off-hours
}

# User tier adjustment
if (req.http.X-User-Tier == "premium") {
    set var.base_limit *= 10;
} elsif (req.http.X-User-Tier == "standard") {
    set var.base_limit *= 5;
}
# Basic users keep the base limit

set req.http.X-Rate-Limit = var.base_limit;
```

---

## Bitwise Operations

### Bitwise Logical Operations

#### Bitwise OR (`|=`)
```vcl
# Set specific permission bits
declare local var.permissions INTEGER;
set var.permissions = 0;

# Grant read permission (bit 0)
set var.permissions |= 1;

# Grant write permission (bit 1)  
set var.permissions |= 2;

# Grant execute permission (bit 2)
set var.permissions |= 4;

# Now permissions = 7 (binary: 111)
```

#### Bitwise AND (`&=`)
```vcl
# Remove specific bits using mask
declare local var.flags INTEGER;
set var.flags = 255;  # All 8 bits set (binary: 11111111)

# Keep only lower 4 bits
set var.flags &= 15;  # Mask: 00001111, result: 15
```

#### Bitwise XOR (`^=`)
```vcl
# Toggle specific bits
declare local var.status INTEGER;
set var.status = 5;   # Binary: 101

# Toggle bits 0 and 1
set var.status ^= 3;  # XOR with 011, result: 110 (6)
```

### Shift Operations

#### Left Shift (`<<=`) - Multiply by Powers of 2
```vcl
# Efficient multiplication by powers of 2
declare local var.value INTEGER;
set var.value = 5;

set var.value <<= 1;  # Multiply by 2: 5 → 10
set var.value <<= 2;  # Multiply by 4: 10 → 40
set var.value <<= 3;  # Multiply by 8: 40 → 320
```

#### Right Shift (`>>=`) - Divide by Powers of 2
```vcl
# Efficient division by powers of 2
declare local var.value INTEGER;
set var.value = 320;

set var.value >>= 3;  # Divide by 8: 320 → 40
set var.value >>= 2;  # Divide by 4: 40 → 10
set var.value >>= 1;  # Divide by 2: 10 → 5
```

### Rotate Operations

#### Left Rotate (`rol=`)
```vcl
# Rotate bits left (bits wrap around)
declare local var.data INTEGER;
set var.data = 0x12345678;  # 32-bit value

set var.data rol= 4;  # Rotate left 4 positions
# High 4 bits move to low end, others shift up
```

#### Right Rotate (`ror=`)
```vcl
# Rotate bits right (bits wrap around)
declare local var.data INTEGER;
set var.data = 0x12345678;  # 32-bit value

set var.data ror= 4;  # Rotate right 4 positions
# Low 4 bits move to high end, others shift down
```

### Practical Bitwise Examples

#### Feature Flag Management
```vcl
# Use bitwise operations for efficient feature flags
declare local var.user_features INTEGER;
set var.user_features = 0;

# Define feature constants (powers of 2)
declare local var.FEATURE_NEW_UI INTEGER;
declare local var.FEATURE_BETA_API INTEGER;
declare local var.FEATURE_PREMIUM INTEGER;

set var.FEATURE_NEW_UI = 1;    # Bit 0: 2^0 = 1
set var.FEATURE_BETA_API = 2;  # Bit 1: 2^1 = 2  
set var.FEATURE_PREMIUM = 4;   # Bit 2: 2^2 = 4

# Enable features based on user properties
if (req.http.Cookie ~ "new_ui=true") {
    set var.user_features |= var.FEATURE_NEW_UI;
}

if (req.http.X-Beta-User == "true") {
    set var.user_features |= var.FEATURE_BETA_API;
}

if (req.http.X-User-Tier == "premium") {
    set var.user_features |= var.FEATURE_PREMIUM;
}

# Check if specific feature is enabled
if (var.user_features & var.FEATURE_NEW_UI) {
    set req.http.X-New-UI = "enabled";
}

# Disable a feature
set var.user_features &= ~var.FEATURE_BETA_API;  # Clear beta API bit
```

#### Hash-based Routing
```vcl
# Use bit manipulation for consistent hash routing
declare local var.client_hash INTEGER;
declare local var.server_mask INTEGER;

# Generate hash from client identifier
set var.client_hash = std.atoi(substr(
    digest.hash_md5(client.ip + req.http.User-Agent), 
    0, 8
));

# Use lower bits for server selection (power of 2 servers)
set var.server_mask = 3;  # Binary: 11 (for 4 servers: 0,1,2,3)
set var.client_hash &= var.server_mask;

# Route based on hash result
if (var.client_hash == 0) {
    set req.backend = F_server_0;
} elsif (var.client_hash == 1) {
    set req.backend = F_server_1;
} elsif (var.client_hash == 2) {
    set req.backend = F_server_2;
} else {
    set req.backend = F_server_3;
}
```

---

## Logical Operations

### Boolean Assignment Operations

#### Logical AND Assignment (`&&=`)
```vcl
# Accumulate boolean conditions
declare local var.is_authorized BOOL;
set var.is_authorized = true;

# All conditions must remain true
set var.is_authorized &&= (req.http.Authorization != "");
set var.is_authorized &&= (client.ip ~ allowed_ips);
set var.is_authorized &&= (req.url ~ "^/api/");

if (var.is_authorized) {
    # All conditions passed
    set req.http.X-Authorized = "true";
}
```

#### Logical OR Assignment (`||=`)
```vcl
# Set flag if any condition is true
declare local var.should_cache BOOL;
set var.should_cache = false;

# Cache if any condition is met
set var.should_cache ||= (req.method == "GET");
set var.should_cache ||= (req.method == "HEAD");
set var.should_cache ||= (req.url.path ~ "\.(css|js|jpg|png)$");

if (var.should_cache) {
    return(lookup);
} else {
    return(pass);
}
```

### Practical Logical Examples

#### Multi-Criteria Validation
```vcl
# Complex authorization logic
sub validate_api_access {
    declare local var.has_auth BOOL;
    declare local var.valid_method BOOL;
    declare local var.allowed_ip BOOL;
    
    # Initialize checks
    set var.has_auth = false;
    set var.valid_method = false;
    set var.allowed_ip = false;
    
    # Check authentication methods
    set var.has_auth ||= (req.http.Authorization ~ "^Bearer ");
    set var.has_auth ||= (req.http.X-API-Key != "");
    set var.has_auth ||= (req.http.Cookie ~ "session_token=");
    
    # Check HTTP method
    set var.valid_method ||= (req.method == "GET");
    set var.valid_method ||= (req.method == "POST");
    set var.valid_method ||= (req.method == "PUT");
    set var.valid_method ||= (req.method == "DELETE");
    
    # Check IP restrictions
    set var.allowed_ip ||= (client.ip ~ corporate_ips);
    set var.allowed_ip ||= (client.ip ~ partner_ips);
    set var.allowed_ip ||= (req.http.X-Forwarded-For ~ trusted_proxies);
    
    # Combine all checks
    if (var.has_auth && var.valid_method && var.allowed_ip) {
        set req.http.X-API-Access = "granted";
    } else {
        error 