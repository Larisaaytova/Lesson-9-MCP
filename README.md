# Lesson 9 MCP

Материалы и практическая работа к уроку 9 — подключение GitHub MCP-сервера.

## Описание

[MCP (Model Context Protocol)](https://modelcontextprotocol.io/) — протокол, который позволяет AI-агентам подключаться к внешним инструментам и работать с ними. В рамках урока подключён официальный [GitHub MCP Server](https://github.com/github/github-mcp-server), который даёт модели инструменты для работы с репозиториями, issues, pull requests и другой функциональностью GitHub.

## Что сделано

- Подключён GitHub MCP-сервер к OpenCode через `opencode.json`
- Токен аутентификации хранится в локальном файле `.env`
- Создан данный репозиторий с README
