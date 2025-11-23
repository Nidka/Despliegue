# 🔒 Guía de Seguridad - Sistema Hotelero

## ⚠️ IMPORTANTE: Configuración de Producción

### 1. Variables de Entorno

**NUNCA** subir al repositorio:
- Contraseñas de base de datos
- JWT Secret Keys
- API Keys de servicios (Culqi, Google Maps)

### 2. Configuración con Variables de Entorno

#### En `application.properties` cambiar:

```properties
# ❌ MAL (Producción)
spring.datasource.password=123
jwt.secret=5367566B59703373367639792F423F4528482B4D6251655468576D5A71347437

# ✅ BIEN (Producción)
spring.datasource.password=${DB_PASSWORD:default_password}
jwt.secret=${JWT_SECRET:change_this_in_production}
```

#### Configurar variables de entorno:

**Windows (PowerShell):**
```powershell
$env:DB_PASSWORD="tu_password_seguro"
$env:JWT_SECRET="tu_secret_key_256_bits"
```

**Linux/Mac:**
```bash
export DB_PASSWORD="tu_password_seguro"
export JWT_SECRET="tu_secret_key_256_bits"
```

**Docker/Docker-Compose:**
```yaml
environment:
  - DB_PASSWORD=tu_password_seguro
  - JWT_SECRET=tu_secret_key_256_bits
```

### 3. Generar JWT Secret Seguro

**Java:**
```java
import io.jsonwebtoken.SignatureAlgorithm;
import io.jsonwebtoken.security.Keys;
import java.util.Base64;

Key key = Keys.secretKeyFor(SignatureAlgorithm.HS512);
String secret = Base64.getEncoder().encodeToString(key.getEncoded());
System.out.println(secret); // Usar este valor
```

**Online (usar con precaución):**
- https://www.allkeysgenerator.com/Random/Security-Encryption-Key-Generator.aspx
- Seleccionar: 256-bit, Hex

### 4. Seguridad de CORS

**En producción**, cambiar en `application.properties`:

```properties
# ❌ Desarrollo
cors.allowed-origins=http://localhost:4200,http://localhost:8080

# ✅ Producción
cors.allowed-origins=https://tudominio.com,https://www.tudominio.com
```

### 5. HTTPS/SSL en Producción

Configurar certificado SSL:

```properties
# application-prod.properties
server.port=8443
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=${SSL_KEYSTORE_PASSWORD}
server.ssl.key-store-type=PKCS12
server.ssl.key-alias=tomcat
```

### 6. Checklist de Seguridad Pre-Producción

- [ ] JWT Secret cambiado y en variable de entorno
- [ ] Contraseñas de DB en variables de entorno
- [ ] CORS configurado solo para dominios de producción
- [ ] HTTPS/SSL configurado
- [ ] API Keys de Culqi en variables de entorno
- [ ] Logging de producción configurado (no mostrar stack traces)
- [ ] `spring.jpa.show-sql=false` en producción
- [ ] Rate limiting configurado (prevenir ataques DDoS)
- [ ] Backups de base de datos automatizados
- [ ] Monitoreo de seguridad activo

### 7. Características de Seguridad Implementadas

✅ **Autenticación JWT**
- Token HS512 de 256 bits
- Expiración de 24h (access token)
- Refresh token de 7 días
- Validación de expiración en frontend y backend

✅ **Autorización por Roles**
- `@PreAuthorize` en todos los endpoints sensibles
- AuthGuard valida roles en frontend
- 3 roles: ADMIN, HOST, GUEST

✅ **Prevención XSS**
- Sanitización de inputs en frontend
- Escape de HTML en templates

✅ **Prevención SQL Injection**
- Uso de JPA/Hibernate (prepared statements automáticos)
- Validación de patrones SQL peligrosos

✅ **Validación de Datos**
- `@Valid`, `@NotNull`, `@Size`, `@Email` en backend
- Validaciones en frontend antes de enviar

✅ **Manejo de Errores**
- GlobalExceptionHandler que NO expone stack traces
- Mensajes amigables al usuario
- Logging interno para debugging

✅ **CORS Configurado**
- Solo orígenes permitidos
- Credentials habilitado
- Headers controlados

✅ **Password Hashing**
- BCrypt con cost factor 10
- Nunca se almacenan passwords en texto plano

### 8. Monitoreo y Logs

**Importante:** En producción configurar:

```properties
# Logs de seguridad
logging.level.org.springframework.security=INFO
logging.level.com.example.PROYECTO.FINAL_WEB=INFO
logging.file.name=logs/application.log
logging.pattern.file=%d{yyyy-MM-dd HH:mm:ss} - %msg%n

# No mostrar SQL en producción
spring.jpa.show-sql=false
```

### 9. Contacto en Caso de Vulnerabilidad

Si encuentras una vulnerabilidad de seguridad:
- **NO** crear issue público
- Contactar directamente al equipo de desarrollo
- Esperar 90 días antes de divulgación pública

---

**Última actualización:** 2 de noviembre de 2025
