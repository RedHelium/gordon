
# Инструкции для ИИ агента:

## О проекте
HTML templates / server-side rendering Что это: template engine layouts includes/partials escaping components/macros slots maybe typed helpers for views Зачем: Если ты целишься в Django/Wagtail-подобный стек, HTML-шаблоны это не “ну потом как-нибудь”, это базовый слой. Что важно: лучше делать SSR-first без попытки сразу стать React/JSX/SPA-комбайном API должен быть простым для admin и CMS


## Зависимости:
- simplifile
- houdini
- htmgrrrl

## Архитектура проекта:

ast/

Вся внутренняя модель шаблона:

text node
element node
expression node
if/for/block/include/component/slot node
source position

lexer/ и parser/
Разделяй сразу:
lexer режет поток на токены
parser собирает AST
Это потом спасёт тебя, когда захочешь:
нормальные ошибки
linting
source mapping
compile-time codegen

template/
Семантика шаблонов:
layouts
blocks
includes
components
slots
registry зависимостей шаблонов

render/
Runtime execution:
context
scope stack
escaping
safe html
string output
fragment output

loader/
Работа с шаблонами как файлами:
root dirs
include resolution
template lookup
caching
file invalidation

helpers/
Все встроенные helper/filter функции.
Очень важно не размазывать helpers по parser/render слоям.

typed/
Слой под typed assigns:
описание входных данных
валидация/контракты
bridge между runtime values и typed views

codegen/
Понадобится не сразу, но место под него лучше держать с первого дня:
шаблон -> .gleam модуль
генерация typed render signatures
manifest generated files

dev/
DX-инструменты:
watch
reload
красивые diagnostics
debug dump AST


internal/
Всё, что не должно торчать наружу