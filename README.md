<div align="center">

# Moments (Angular)

Português | [English](README.en.md)

Meu primeiro projeto em **Angular**: o Moments, uma rede para publicar momentos com imagem e receber comentários, feito no curso do Matheus Battisti (Hora de Codar).

![Angular](https://img.shields.io/badge/Angular_14-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Sass](https://img.shields.io/badge/SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)

</div>

## Sobre

Projeto de estudo. O front em Angular consome a API em AdonisJS disponibilizada pelo curso ([repositório da API](https://github.com/matheusbattisti/curso_adonis_api_yt)), rodando em `http://localhost:3333`.

## Como funciona

- Rotas para início, sobre, novo momento, edição e página do momento (`/moments/:id`).
- Home com a lista de momentos e busca.
- Formulário reutilizável com Reactive Forms e validação, usado tanto na criação quanto na edição, com envio de imagem.
- Página do momento com exclusão e seção de comentários.
- Serviço de mensagens para feedback ao usuário.

## Tecnologias e o que pratiquei

| Tecnologia | O que pratiquei |
|---|---|
| Angular 14 + TypeScript | Componentes, módulos, rotas e serviços |
| Reactive Forms | `FormGroup`, `FormControl` e `Validators` |
| HttpClient | Comunicação com a API de momentos e comentários |
| Font Awesome (angular-fontawesome) | Ícones |
| SCSS | Estilos por componente |

## Como executar

1. Suba a API do curso na porta 3333.
2. Rode o front:

```bash
cd web
npm install
npm start
```

## Autor

**Gabriel Valentim Xavier de Arruda**, desenvolvedor de software Full Stack e Tech Lead, com foco em Frontend.

[![Portfólio](https://img.shields.io/badge/Portfólio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
