# hi, this is freewrite

a simple, open-source mac app to freewrite.

download latest version [here](https://www.freewrite.io/)

![img](https://i.imgur.com/2ucbtff.gif)

if you wanna make an addition + pr,
or just wanna remix the app for yourself go for it.

- clone repo.
- open in xcode.
- click build.
- done -- you're up and running.

make changes on a pr and i'll run on my end and then build a new version :).


## Glossary

| Term | Definition |
|------|------------|
| **Aggregate** | Cluster of domain entities treated as one unit |
| **Repository** | Data access abstraction — Spring Data interface |
| **DTO** | Data Transfer Object — shape for API I/O |
| **Entity** | Persistent domain object (JPA `@Entity`) |
| **Service** | Business logic layer |
| **Controller** | HTTP endpoint handler |
| **Persistence** | Database/storage concerns |
| **Projection** | Optimized read model for specific queries |


## IDE Setup

### IntelliJ IDEA (Recommended)
Install these plugins:
- ✅ **Lombok** (required)
- ✅ **Spring Boot** (bundled in Ultimate)
- ✅ **Database Tools & SQL**
- ✅ **Docker**
- ✅ **GitToolBox** (optional, but nice)

Run configuration → VM options:
```
-Dspring.profiles.active=dev
-Xms512m -Xmx2048m
```

### VS Code
Extensions:
- ✅ Language Support for Java by Red Hat
- ✅ Spring Boot Extension Pack
- ✅ Lombok Annotations Support
- ✅ Docker

Debug launch configs included in `.vscode/`.
