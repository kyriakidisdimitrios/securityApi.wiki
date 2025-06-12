# 🔐 Welcome to the `securityApi` Wiki

This project is a lightweight Spring Boot application that demonstrates a simple security-enabled API with support for user login, admin book management, and cart functionality using Thymeleaf, MySQL, and REST endpoints.

---

## 📦 Features

- ✅ Customer registration and login
- ✅ Admin access with role-based logic
- ✅ Book listing, adding, editing, and deletion (admin only)
- ✅ Shopping cart with AJAX-based updates
- ✅ Thymeleaf for dynamic views
- ✅ MySQL integration
- ✅ Maven deploy to GitHub Packages

---

## 📚 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/kyriakidisdimitrios/securityApi.git
   ```
2. Import into IntelliJ or your favorite IDE as a **Maven Project**
3. Set your MySQL credentials in `application.properties`
4. Run:
   ```bash
   mvn spring-boot:run
   ```

---

## 🧪 Testing

Run tests with:

```bash
mvn test
```

---

## 🚀 Deployment

Artifacts are published to GitHub Packages:
```xml
<dependency>
  <groupId>io.github.kyriakidisdimitrios</groupId>
  <artifactId>securityApi</artifactId>
  <version>0.0.1</version>
</dependency>
```

Ensure your `~/.m2/settings.xml` is configured with a GitHub token for access.

---

## 🔗 Links

- [Repository](https://github.com/kyriakidisdimitrios/securityApi)
- [Releases](https://github.com/kyriakidisdimitrios/securityApi/releases)
- [Maven Package](https://github.com/kyriakidisdimitrios/securityApi/packages)

---

## ✍️ Author

Developed by **Kyriakidis Dimitrios**  
GitHub: [@kyriakidisdimitrios](https://github.com/kyriakidisdimitrios)
