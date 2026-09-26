# eazybank-configserver

## Spring Cloud Config — Encrypted Configuration Setup

This guide summarizes the steps for setting up encrypted properties in a Spring Boot / Spring Cloud Config Server using **Git-backed configuration** and **symmetric encryption**.

## 1. Configure the Config Server

Assuming the Config Server already uses a Git backend:

```yaml
server:
  port: 8071

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-user/config-repo
```

The Config Server should also have:

```java
@SpringBootApplication
@EnableConfigServer
public class ConfigServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(ConfigServerApplication.class, args);
    }
}
```

---

## 2. Generate an encryption key

For a demo, use a randomly generated symmetric key.

With OpenSSL:

```bash
openssl rand -base64 32
```

Example output:

```text
q8v4wP2nL7xK9mQ1sR6tY3uI5oA0bCzD...
```

You generate this key yourself. Spring Cloud Config does not provide a predefined key.

### Important

Keep the same key for as long as encrypted configuration values need to remain decryptable.

If you encrypt a value with key A and later start the Config Server with key B, the existing ciphertext cannot be decrypted.

---

## 3. Store the key outside Git

Do **not** put the encryption key directly into the Git configuration repository.

Configure the Config Server to read it from an environment variable:

```yaml
encrypt:
  key: ${ENCRYPT_KEY}
```

Then set the environment variable.

### Linux/macOS

```bash
export ENCRYPT_KEY='your-generated-key'
```

### Windows PowerShell

```powershell
$env:ENCRYPT_KEY = "your-generated-key"
```

Then start/restart the Config Server.

For production, the key should normally come from a proper secret-management mechanism such as Kubernetes Secrets, a cloud secret manager, or Vault rather than being hard-coded in configuration.

---

## 4. Verify the Config Server encryption endpoints

Spring Cloud Config exposes:

```text
POST /encrypt
POST /decrypt
```

These endpoints use the configured encryption key.

For example:

```bash
curl -X POST localhost:8888/encrypt   --data-urlencode "myDatabasePassword123"
```

The response will be an encrypted value similar to:

```text
682bc583f4641835fa2db009355293665d2647dade3375c0ee201de2a49f7bda
```

The exact value will differ.

---

## 5. Test decryption

Take the encrypted value and send it to `/decrypt`:

```bash
curl -X POST localhost:8888/decrypt   --data-urlencode "682bc583f4641835fa2db009355293665d2647dade3375c0ee201de2a49f7bda"
```

The result should be:

```text
myDatabasePassword123
```

This verifies that the Config Server has the correct encryption key.

---

## 6. Put the encrypted value in the Git repository

Suppose the original configuration was:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: myDatabasePassword123
```

Replace the plaintext password with the encrypted value and add the `{cipher}` prefix:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: '{cipher}682bc583f4641835fa2db009355293665d2647dade3375c0ee201de2a49f7bda'
```

The `{cipher}` prefix tells Spring Cloud Config that the value is encrypted and needs to be decrypted.

Commit and push the configuration:

```bash
git add application.yml
git commit -m "Encrypt database password"
git push
```

The Git repository now contains ciphertext rather than the actual password.

---

## 7. How the request works

When a Config Client requests its configuration:

```text
Microservice
     |
     | GET /order-service/default
     v
Config Server
     |
     | reads configuration
     v
Git repository
     |
     | password={cipher}ABC...
     v
Config Server
     |
     | decrypts using ENCRYPT_KEY
     v
Microservice
     |
     | receives plaintext password
     v
password = myDatabasePassword123
```

The important security boundary is:

```text
Git
 |
 | encrypted value
 v
Config Server
 |
 | encryption key
 v
decrypted configuration
 |
 v
Config Client
```

---

## 8. Encrypt only sensitive properties

You do not need to encrypt the entire configuration file.

For example:

```yaml
server:
  port: 8081

spring:
  application:
    name: order-service

  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: '{cipher}...'

external:
  payment:
    url: https://payment.example.com
    username: api-user
    api-key: '{cipher}...'
```

Only sensitive values need to be encrypted.

---

## 9. YAML syntax

For YAML, use quotes around the `{cipher}` value:

```yaml
password: '{cipher}ABC123...'
```

For `.properties` files, use:

```properties
password={cipher}ABC123...
```

Be careful with quoting in `.properties` files because the value must be recognized correctly by Spring Cloud Config.

---

## 10. Protect `/encrypt` and `/decrypt`

The `/encrypt` and especially `/decrypt` endpoints should not be exposed to unauthorized users.

For a local demo, they can initially be left unsecured while testing.

For anything exposed beyond a local development environment, secure the Config Server with Spring Security and restrict access to these endpoints.

---

## 11. Symmetric encryption vs. RSA

This guide uses **symmetric encryption**:

```text
             same key
          +------------+
          |            |
       encrypt      decrypt
          |            |
          +-----+------+
                |
             secret key
```

The Config Server uses the same key to encrypt and decrypt values.

Spring Cloud Config also supports **asymmetric/RSA encryption** using a keystore:

```text
Public key  -> encryption
Private key -> decryption
```

RSA/keystore-based encryption is more appropriate when the security requirements justify the additional complexity.

For a demo microservices application, symmetric encryption is a good way to understand the mechanism first.

---

# Complete Minimal Configuration

## Config Server `application.yml`

```yaml
server:
  port: 8888

spring:
  cloud:
    config:
      server:
        git:
          uri: https://github.com/your-user/config-repo

encrypt:
  key: ${ENCRYPT_KEY}
```

## Environment variable

Linux/macOS:

```bash
export ENCRYPT_KEY='your-generated-random-key'
```

Windows PowerShell:

```powershell
$env:ENCRYPT_KEY = "your-generated-random-key"
```

## Git configuration

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders
    username: orders
    password: '{cipher}<encrypted-value>'
```

## Generate ciphertext

```bash
curl -X POST localhost:8888/encrypt   --data-urlencode "your-secret-value"
```

## Verify decryption

```bash
curl -X POST localhost:8888/decrypt   --data-urlencode "<encrypted-value>"
```

---

# Key Points to Remember

1. **You generate the encryption key yourself.**
2. Use a strong random key, for example:
   ```bash
   openssl rand -base64 32
   ```
3. Keep the key **outside Git**.
4. Configure the Config Server with:
   ```yaml
   encrypt:
     key: ${ENCRYPT_KEY}
   ```
5. Use `/encrypt` to generate ciphertext.
6. Store the ciphertext in Git with the `{cipher}` prefix.
7. The Config Server decrypts `{cipher}...` values before returning configuration to the Config Client.
8. Do not change the encryption key while existing encrypted values are still in use.
9. Secure `/encrypt` and `/decrypt` outside local development.
10. For production, consider a dedicated secret-management solution and/or a stronger key-management architecture.

