# Smart House — Ionic mobile app

Mobile client of the Smart House project: sign in, then browse floors and rooms and control their devices.

![Ionic](https://img.shields.io/badge/Ionic-6-3880FF) ![Angular](https://img.shields.io/badge/Angular-13-DD0031) ![Capacitor](https://img.shields.io/badge/Capacitor-native-119EFF)

Built with Ionic 6, Angular 13 and Capacitor; it calls the Spring Boot API (`/device`, `/floor`, `/room` endpoints) and protects routes with guards and an HTTP interceptor.

## The Smart House project

| Repository | Role |
|---|---|
| [smartHousePartieServer](https://github.com/MohssineElAttari/smartHousePartieServer) | Spring Boot REST API (MongoDB, Spring Security) |
| [Smart_House_Angular_final](https://github.com/MohssineElAttari/Smart_House_Angular_final) | Angular web dashboard — [live demo](https://smarthouse.m-elattari.com) |
| [smart-house-Mobile-App-Ionic](https://github.com/MohssineElAttari/smart-house-Mobile-App-Ionic) | Ionic / Angular mobile app |
| [smarthouse-microservice](https://github.com/MohssineElAttari/smarthouse-microservice) | Spring Cloud microservices version |

Case study: [https://m-elattari.com/en/projects/smart-home/](https://m-elattari.com/en/projects/smart-home/)

## Run locally

```bash
npm ci
npx ionic serve
```

## Author

**Mohssine Elattari** — Full Stack Java (Spring Boot) & Angular developer, Casablanca.
[Portfolio](https://m-elattari.com/en/) · [LinkedIn](https://www.linkedin.com/in/mohssine-elattari-6b3876231/) · contact@m-elattari.com
