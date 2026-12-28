POCO CLICKER — Android project

Внутри:
- app/src/main/assets/index.html — POCO Clicker с новыми обоями (основная игра APK)
- app/src/main/assets/maxim-clicker.html — вторая версия «Максим Clicker» с теми же обоями
- .github/workflows/android-apk.yml — автоматическая сборка APK через GitHub Actions

Как получить APK без компьютера:
1. Создай репозиторий на github.com и загрузи в него ВСЕ файлы и папки из этого архива, включая скрытую папку .github.
2. Открой вкладку Actions в репозитории.
3. Выбери Build Android APK и нажми Run workflow.
4. После завершения открой запуск workflow и скачай artifact poco-clicker-apk.
5. Распакуй скачанный ZIP и установи app-debug.apk на Android.

APK не включён в архив: его собирает GitHub Actions. Веб-версии уже готовы отдельно.
