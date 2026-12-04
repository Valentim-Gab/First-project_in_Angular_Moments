<div align="center">

# Moments (Angular)

[Português](README.md) | English

My first **Angular** project: Moments, a small network to post moments with an image and receive comments, built in Matheus Battisti's course (Hora de Codar).

![Angular](https://img.shields.io/badge/Angular_14-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

</div>

## About

A study project. The Angular front end consumes the AdonisJS API provided by the course ([API repository](https://github.com/matheusbattisti/curso_adonis_api_yt)), running at `http://localhost:3333`.

## How it works

- Routes for home, about, new moment, edit and the moment page (`/moments/:id`).
- Home with the list of moments and search.
- A reusable form with Reactive Forms and validation, used for both create and edit, with image upload.
- Moment page with deletion and a comments section.
- A messages service for user feedback.

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Angular 14 + TypeScript | Components, modules, routes and services |
| Reactive Forms | `FormGroup`, `FormControl` and `Validators` |
| HttpClient | Talking to the moments and comments API |
| Font Awesome (angular-fontawesome) | Icons |
| SCSS | Per-component styles |

## Getting started

1. Start the course API on port 3333.
2. Run the front end:

```bash
cd web
npm install
npm start
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
