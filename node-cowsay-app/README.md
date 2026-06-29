# Docker Cowsay App

Простое Node.js приложение, упакованное в Docker-контейнер, которое выводит информацию о системе с помощью `cowsay`.

## Как запустить

1. Собрать образ:

```bash
docker build -t my-cowsay-app .
```

2. Запустить контейнер:

```bash
docker run --rm my-cowsay-app
```
