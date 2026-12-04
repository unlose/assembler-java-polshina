# Польшина — Hack Assembler на Java

Учебный двухпроходный ассемблер для компьютера Hack из Nand2Tetris (глава 6).
Преобразует текст `.asm` в `.hack`: по одной 16-битной двоичной инструкции на строку.

Перенос Python-проекта [Олега Косарева](https://gitverse.ru/oleg.v.kosarev/nand2tetris_spmi)
на Java. Исходная версия: `7a4ff3a9d02ca9d91ca2139c10623112a3ba661a`.
Код Java подготовлен с помощью ИИ-агента; происхождение проекта и эталонов — в NOTICE.

## Требования и запуск

Нужен **JDK 17 или новее** (`java -version`, `javac -version`).
Сторонних Java-библиотек и Maven нет.

В терминале macOS/Linux из папки проекта:

```sh
sh scripts/test.sh
sh scripts/assemble.sh tests/asm/Add.asm build/Add.hack
cat build/Add.hack
```

Скрипт собирает проект и запускает ассемблер. Без второго аргумента результат
записывается рядом с исходником с расширением `.hack`.

После сборки можно запускать JAR напрямую:

```sh
sh scripts/build.sh
java -jar build/assembler.jar tests/asm/Max.asm build/Max.hack
```

На Windows в PowerShell (без shell-скриптов):

```powershell
New-Item -ItemType Directory -Force build/classes, build/test-classes | Out-Null
javac --release 17 -encoding UTF-8 -d build/classes src/hackasm/*.java
java -cp build/classes hackasm.Main tests/asm/Add.asm build/Add.hack
javac --release 17 -encoding UTF-8 -cp build/classes -d build/test-classes tests/java/*.java
java -cp 'build/classes;build/test-classes' hackasm.AssemblerTest
```

## Пример

```asm
@2
D=A
@3
D=D+A
@0
M=D
```

Эта программа складывает 2 и 3 и сохраняет результат в RAM[0]. Ассемблер
переводит её в машинный код; для исполнения нужен отдельный эмулятор Hack.

```text
0000000000000010
1110110000010000
0000000000000011
1110000010010000
0000000000000000
1110001100001000
```

## Как устроен перевод

1. `Parser` удаляет комментарии `//` и пробелы, разбирает команды с номерами строк.
2. Первый проход `HackAssembler` записывает метки `(LOOP)` в таблицу адресов ROM.
3. Второй проход назначает переменным RAM начиная с 16 и кодирует команды.
4. `Main` читает UTF-8 и записывает результат после успешной сборки всего текста.

| Файл в `src/hackasm/` | Назначение |
| --- | --- |
| `Instruction.java` | Типы A-команд, C-команд и меток |
| `Parser.java` | Разбор исходного текста |
| `SymbolTable.java` | Метки, переменные, предопределённые символы |
| `CodeGenerator.java` | Таблицы Hack и 16-битное кодирование |
| `HackAssembler.java` | Два прохода, метод `assemble(String)` |
| `AssemblyException.java` | Ошибки с номером строки |
| `Main.java` | Файлы и командная строка |

A-команда `@value` загружает адрес 0..32767. C-команда имеет форму
`dest=comp;jump`, части `dest=` и `;jump` необязательны. Метки не занимают
место в машинном коде. Символы: `R0`–`R15`, `SP`, `LCL`, `ARG`, `THIS`,
`THAT`, `SCREEN` (16384), `KBD` (24576). Повторные и зарезервированные метки отклоняются.
Ошибки: `Error: input.asm:2: unknown comp 'Q'`, код завершения 1.

## Проверки

```sh
sh scripts/test.sh
```

Семь программ Add, Max, MaxL, Rect, RectL, Pong и PongL сравниваются с эталонами
из проекта преподавателя (нормализуется окончание строк). Дополнительно проверяются
диапазоны адресов, метки вперёд, переменные, символы, BOM, пробелы, диагностика,
коды выхода и сохранность выходного файла при ошибках ассемблирования.
Проверки также запускаются в GitHub Actions на JDK 17.

## Демонстрация в VS Code

1. Открыть папку проекта: **File → Open Folder**.
2. **Terminal → Run Task → Проверить ассемблер** — показать тесты.
3. **Terminal → Run Task → Собрать Add.asm** — получить `build/Add.hack`.
4. Открыть `tests/asm/Add.asm`, `build/Add.hack` и `src/hackasm/HackAssembler.java`.
5. Открыть расширение Codex (если оно установлено), войти в свой аккаунт и
   поставить агенту одну из задач ниже. Агент получает доступ к текущей папке проекта.

Примеры запросов агенту:

- «Объясни на примере Max.asm, почему ассемблер использует два прохода».
- «Добавь тест, который проверяет, что две разные переменные получают адреса 16 и 17».
- «Добавь пример программы, вычисляющей разность 7 и 4, и проверь машинный код».
- «Добавь параметр --stats с количеством A- и C-команд; сначала напиши тесты».

Задачи VS Code настроены для macOS/Linux. Расширение Java необязательно для
сборки; для подсказок и отладки можно установить Extension Pack for Java.

## Лицензия

MIT. Уведомление об авторских правах Олега Косарева сохранено в LICENSE.
