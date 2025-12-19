
# OWASP API Top-10 Explained with .NET 8 (Minimal APIs)
**Level: Senior / Software Architect & Security Expert**

---

## 📌 Introduction: Why OWASP API Top-10 Matters More Than Ever

Public and private APIs are now the **core of the business**: they expose data, execute logic, and authorize critical actions.

OWASP created the **API Security Top-10** because API risks are **not the same** as traditional web application risks.

> 🔥 **Key fact**  
> More than **70% of API incidents do not exploit bugs** — they exploit **incorrect authorization designs**.

---

## 🧠 OWASP API Security Top-10 (2023)

---

## API1 — Broken Object Level Authorization (BOLA)

### ❌ The Problem

The API does **not verify that the user has permission over the specific object**.

```http
GET /api/orders/1001   ✅
GET /api/orders/1002   ❌ (but still returns data)
```

**The attacker:**
- Is authenticated  
- Does not break anything  
- Simply changes IDs  

### 💥 Impact
- Massive data exfiltration  
- Compliance violations (GDPR, HIPAA)  
- Silent data breaches  

### ❌ Vulnerable Example (.NET 8)

```csharp
app.MapGet("/orders/{id:int}", async (int id, AppDb db) =>
{
    return await db.Orders.FindAsync(id);
});
```

### ✅ Secure Example (Resource-Based Authorization)

```csharp
app.MapGet("/orders/{id:int}", async (
    int id,
    ClaimsPrincipal user,
    AppDb db) =>
{
    var userId = user.FindFirst("sub")!.Value;

    var order = await db.Orders
        .SingleOrDefaultAsync(o => o.Id == id && o.OwnerId == userId);

    return order is null ? Results.Forbid() : Results.Ok(order);
});
```

🔐 **Golden Rule:**  
**Authorize data, not endpoints.**

---

## API2 — Broken Authentication

### ❌ The Problem
- Long-lived tokens  
- Poor JWT validation  
- Misconfigured OAuth  
- No MFA  

### 💥 Impact
- Account takeover  
- Persistent unauthorized access  

### ❌ Common Mistake

```csharp
// ❌ Only validates signature, not audience/issuer
services.AddAuthentication().AddJwtBearer();
```

### ✅ Correct Configuration (.NET 8)

```csharp
builder.Services.AddAuthentication("Bearer")
.AddJwtBearer(options =>
{
    options.Authority = "https://login.microsoftonline.com/{tenant}";
    options.Audience = "api://my-api";
    options.RequireHttpsMetadata = true;
});
```

---

## API3 — Broken Object Property Level Authorization

### ❌ The Problem

You authorize the object, but **not its properties**.

```json
{
  "id": 1,
  "email": "user@corp.com",
  "isAdmin": true ❌
}
```

### 💥 Impact
- Privilege escalation  
- Mass assignment vulnerabilities  

### ❌ Vulnerable Example

```csharp
app.MapPut("/users/{id}", (User input) =>
{
    db.Users.Update(input);
    db.SaveChanges();
});
```

### ✅ Solution: DTO + Whitelist

```csharp
record UpdateUserDto(string Email);

app.MapPut("/users/{id}", async (int id, UpdateUserDto dto) =>
{
    var user = await db.Users.FindAsync(id);
    user.Email = dto.Email;
    await db.SaveChangesAsync();
});
```

---

## API4 — Unrestricted Resource Consumption

### ❌ The Problem

Expensive endpoints without limits:
- Exports  
- Searches  
- Reports  

### 💥 Impact
- Logical DoS  
- Increased cloud costs  

### ❌ Vulnerable

```csharp
app.MapGet("/reports", () => GenerateHugeReport());
```

### ✅ Rate Limiting (.NET 8)

```csharp
builder.Services.AddRateLimiter(opt =>
{
    opt.AddFixedWindowLimiter("fixed", l =>
    {
        l.Window = TimeSpan.FromSeconds(10);
        l.PermitLimit = 20;
    });
});

app.UseRateLimiter();
```

---

## API5 — Broken Function Level Authorization (BFLA)

### ❌ The Problem

Users can access administrative functions.

### ❌ Vulnerable

```csharp
app.MapDelete("/admin/users/{id}", DeleteUser);
```

### ✅ Policy-Based Authorization

```csharp
app.MapDelete("/admin/users/{id}",
    [Authorize(Roles = "Admin")] DeleteUser);
```

---

## API6 — Unrestricted Access to Sensitive Business Flows (NEW)

### ❌ The Problem

Critical flows without controls:
- Payments  
- Password reset  
- Onboarding  

### 💥 Impact
- Fraud  
- Automated abuse  

### ✅ Defense
- Rate limiting per user  
- Idempotency keys  
- State validation  

---

## API7 — Server-Side Request Forgery (SSRF) (NEW)

### ❌ The Problem

The API performs requests using user-provided URLs.

```json
{ "url": "http://169.254.169.254" }
```

### 💥 Impact
- Cloud secrets theft  
- Internal network access  

### ✅ Defense

```csharp
bool IsAllowed(Uri uri)
{
    return uri.Host.EndsWith("trusted.com");
}
```

---

## API8 — Security Misconfiguration

### Examples
- Open CORS (`AllowAnyOrigin`)  
- Debug enabled  
- Insecure headers  

### ✅ Checklist
- Mandatory HTTPS  
- HSTS  
- Restrictive CORS  
- Secrets stored in Key Vault  

---

## API9 — Improper Inventory Management

### ❌ The Problem
- Zombie APIs  
- Old versions  
- Hidden endpoints  

### 💥 Impact
- Attacks against forgotten APIs  

### ✅ Defense
- Continuous inventory  
- Real deprecation strategy  
- API discovery  

---

## API10 — Unsafe Consumption of APIs (NEW)

### ❌ The Problem

Blind trust in external APIs.

### 💥 Impact
- Data poisoning  
- Supply chain attacks  

### ✅ Defense
- Validate responses  
- Timeouts  
- Circuit breakers  
- Never trust external schemas  

---

## 🏗️ Recommended Architecture (Summary)

- API Gateway (authentication, rate limiting, WAF)  
- OAuth 2.0 / OpenID Connect  
- Zero Trust  
- Resource-based authorization  
- Observability and alerts  
- Async processing with queues  
- API inventory management  

---

## 🧠 Conclusion (Architect Level)

> **API security is not achieved with libraries —  
> it is achieved with design.**

OWASP API Top-10 clearly shows:

- The biggest risk is **authorization**  
- Attackers use **valid requests**  
- Real defense = **architecture + policies + visibility**
