# Spring Dependency Injection Examples

A compact Spring Boot console app that shows the main ways to inject dependencies in Spring, plus profiles, qualifiers and the full bean lifecycle.

![Java](https://img.shields.io/badge/Java-11-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.2.2-6DB33F?logo=springboot&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5-25A162?logo=junit5&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-wrapper-C71A36?logo=apachemaven&logoColor=white)

## Overview

I built this learning project (2019 to 2021) while taking the *Spring Framework 5: Beginner to Guru* course by Spring Framework Guru. On startup, the app loads the Spring context, calls each controller, and prints the output of every injection style to the console. You can see the differences side by side.

## What It Demonstrates

| Concept | Where |
|---|---|
| `@Primary` bean selection | `MyController` + `PrimaryGreetingService` |
| Constructor injection with `@Qualifier` | `ConstructorInjectedController` |
| Setter injection | `SetterInjectedController` |
| Field (property) injection | `PropertyInjectorController` |
| Profile-based beans (`EN` / `ES` / `default`) | `I18nController`, `I18nEnglishGreetingService`, `I18nSpanishGreetingService` |
| Bean lifecycle callbacks: `*Aware` interfaces, `InitializingBean`, `DisposableBean`, `@PostConstruct`, `@PreDestroy` | `LifeCycleDemoBean` |
| Custom `BeanPostProcessor` hooks | `CustomBeanPostProcessor` |
| Plain unit tests without a Spring context | `src/test/.../controllers/*Test.java` |

## Tech Stack

| Area | Technology |
|---|---|
| Language | Java 11 |
| Framework | Spring Boot 2.2.2 (`spring-boot-starter`) |
| Testing | JUnit 5, Spring Boot Test |
| Build | Maven (wrapper included) |

## Project Structure

```
src/main/java/guru/springframework/sfgdi/
├── SfgDiApplication.java     # Boots the context and prints each demo
├── controllers/              # One controller per injection style
└── services/                 # GreetingService implementations, lifecycle bean, post-processor
```

## Getting Started

```bash
./mvnw spring-boot:run        # runs with the ES profile (see application.properties)
./mvnw test                   # unit tests for the injection styles
```

To switch the greeting language, change `spring.profiles.active` in `src/main/resources/application.properties` to `EN`, or remove the line to use the `default` profile.

---

Built by [Pankaj Tiwari](https://github.com/accessallow) · [Portfolio](https://accessallow.github.io)
