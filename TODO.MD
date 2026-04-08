0.1
базовый template engine
рендер шаблона в строку
переменные в шаблоне
HTML escaping по умолчанию
явный raw/safe вывод для доверенного HTML
include для partials
загрузка шаблонов из файлов
простой in-memory cache шаблонов
ошибки с указанием файла и строки
минимальные helper-функции для views
0.5
layouts
blocks для layout-based шаблонов
includes/partials с передачей локального контекста
if / else
for
доступ к вложенным полям (user.name, post.title)
базовые filters/helpers (default, join, lower, upper)
dev-режим без жёсткого кеша шаблонов
preload шаблонов из директории
snapshot-тесты рендера
1.0
components
macros или их упрощённый аналог
slots
named slots
typed helpers for views
типизированные входные данные для шаблонов
compile/build-time генерация Gleam-модулей из шаблонов
runtime mode + compiled mode
рендер отдельных fragments/partials/components
расширяемый registry для helpers
нормальная документация и примеры для SSR-first стека
1.5
dependency graph шаблонов
incremental rebuild только изменённых шаблонов
watch mode
source mapping ошибок из generated code обратно в template
linting шаблонов
проверка отсутствующих переменных
проверка отсутствующих slots/blocks
предупреждения про небезопасный raw HTML
namespaced components
form helpers для admin/CMS
SafeHtml/UnsafeString типы
hooks для i18n
2.0
compiled templates как основной режим
полноценный typed API для всех шаблонов и компонентов
context-aware escaping
scoped slots
advanced composition для layouts/components
адаптеры под Mist/Wisp и другие web-стеки
asset helpers (manifest, hashed files, preload)
инструменты для CMS/admin UI
render profiling и debug tools
стабильная публичная API/semver policy
полноценный test toolkit для шаблонов и компонентов