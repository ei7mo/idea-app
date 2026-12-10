# Idea App

Idea App is a personal workspace for capturing ideas and turning them into actionable plans. Create an account, organize ideas by status, and keep notes, steps, useful links, and an optional featured image together.

![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777BB4?logo=php&logoColor=white)
![Laravel 13](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

**[Live Demo](https://idea-app.wasmer.app/)**

![Screenshot](https://i.postimg.cc/SxVj1ZSh/image.png)

## Features

- Register, sign in, and manage your own ideas
- Create, edit, and delete ideas with a title and description
- Track progress with **Pending**, **In Progress**, and **Completed** statuses
- Add actionable steps and mark them complete
- Save related URLs and an optional featured image
- Filter the ideas list by status
- Use the responsive interface on desktop or mobile

## Technology

| Area     | Technology                       |
| -------- | -------------------------------- |
| Backend  | PHP 8.3+, Laravel 13             |
| Frontend | Blade, Alpine.js, Tailwind CSS 4 |
| Database | Mysql                            |
| Assets   | Vite, Node.js, npm               |

## Project Structure

```text
app/
├── Actions/            # Idea create and update workflows
├── Http/               # Controllers and request validation
└── Models/             # Idea, step, and user models
database/
├── factories/          # Model factories
└── migrations/         # Database schema
resources/
└── views/              # Blade pages and reusable components
routes/
└── web.php             # Web routes
tests/
├── Browser/            # Browser-level tests
└── Unit/               # Unit tests
```
