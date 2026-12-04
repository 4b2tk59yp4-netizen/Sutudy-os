# STUDY OS v1.1 — Сборка `.ipa` для SideStore

В этом архиве уже лежит исправленный `www/index.html` (починена ширина полей времени `Начало`/`Конец` и обрезка текста в селекторе цвета на iPhone), а также готовая конфигурация для автоматической сборки `.ipa` через GitHub Actions.

## Как получить `StudyOS.ipa` за 5 минут (без Mac):

1. Создай новый репозиторий на [GitHub](https://github.com/new) (можно приватный).
2. Загрузи в него все файлы из этого архива, сохраняя структуру папок:
   - `www/index.html`
   - `package.json`
   - `capacitor.config.json`
   - `.github/workflows/build-ipa.yml`
3. Открой вкладку **Actions** в репозитории GitHub — сборка запустится автоматически (или нажми **Build Unsigned IPA for SideStore** → **Run workflow**).
4. Через 4–5 минут внизу страницы завершённой сборки появится файл **StudyOS-SideStore-IPA**.
5. Скачай его на iPhone, распакуй zip и открой `StudyOS.ipa` через **SideStore**.
