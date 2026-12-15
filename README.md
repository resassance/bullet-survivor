# Survivor: Ethereal

Браузерный прототип на TypeScript и Three.js. В лагере можно рассмотреть станции и персонажей; сражения проходят в отдельной сцене. [Заметки об освещении и постановке](docs/presentation/README.md) показывают, как разделены источники света в лагере и на КПП.

[![Лагерь на компьютере](docs/camp/desktop.webp)](docs/camp/desktop.webp)

[Лагерь на телефоне](docs/camp/mobile.webp) · [Описание локации](docs/camp/README.md)

## Запуск

Используйте Node.js 24 и npm. Из корня проекта:

```sh
npm ci
npm run dev
```

Откройте локальный адрес из вывода Vite. Команда `npm test` запускает [тесты финального боя](tests/finalBossFight.test.ts), а `npm run build` проверяет TypeScript и собирает клиент.
