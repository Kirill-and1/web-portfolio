# Учебное портфолио Кирилла Андреева

Сайт на Hugo Extended с темой Blowfish, подключённой как Git submodule.

## Локальный запуск

В PowerShell из папки проекта:

```powershell
& "$env:LOCALAPPDATA\hugo-portfolio\hugo.exe" server -D
```

Откройте адрес из вывода команды. Для сборки замените `server -D` на `--gc --minify`.

При клонировании используйте `git clone --recurse-submodules АДРЕС_РЕПОЗИТОРИЯ` или выполните `git submodule update --init --recursive`.

## GitHub Pages

Создайте репозиторий в нужном аккаунте, загрузите в него проект вместе с подмодулем и выберите в Settings → Pages → Build and deployment → Source пункт **GitHub Actions**. После отправки в ветку `main` workflow соберёт и опубликует сайт. Адрес определяется автоматически.

Материалы работ добавляются в `content/works/` в формате Markdown. Указывайте авторство и источники каждого материала.
