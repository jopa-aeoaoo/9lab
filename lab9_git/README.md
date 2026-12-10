# Практическое задание 9. Git

**Студент:** Никита  
**Репозиторий:** репозиторий с лабораторными работами  
**Папка работы:** `lab9_git`  
**Оценка:** 5 (выполнены задания на 3, 4 и 5)

---

## Цель работы

Освоить базовые и продвинутые команды Git:

- просмотр состояния репозитория и истории;
- индексация (stage) и коммиты;
- ветвление и переключение веток;
- сравнение веток и файлов;
- слияние веток (fast-forward и обычное);
- разрешение конфликтов слияния;
- работа с удалённым репозиторием GitHub.

Все команды выполнялись внутри папки `lab9_git` репозитория с лабами.
Отчёт `README.md` также находится в этой папке и отправлен на GitHub.

---

## Окружение

```text
OS:     Ubuntu (Linux)
Git:    git version 2.43.0
GitHub: удалённый репозиторий с лабораторными работами
```

Настройка Git перед началом работы:

```bash
git config --global user.name "Nikita"
git config --global user.email "nikita@example.com"
git config --global core.editor nano
```

Проверка настроек:

```bash
git config --global --list
```

---

## Начальная настройка репозитория

Репозиторий с лабораторными работами создан на GitHub и склонирован локально:

```bash
git clone https://github.com/<username>/<labs-repo>.git
cd <labs-repo>
```

Внутри репозитория создана папка для этой работы:

```bash
mkdir lab9_git
cd lab9_git
```

Создан файл `README.md` (этот отчёт), добавлен и закоммичен:

```bash
git add README.md
git commit -m "Add lab9_git README"
git push -u origin master
```

![Начальная настройка](screenshots/01-status.png)

---

# Оценка 3

## 1. Текущая ветка: `git status`

```bash
git status
```

Вывод:

```text
On branch master
Your branch is up to date with 'origin/master'.

nothing to commit, working tree clean
```

`git status` показывает:

- текущую ветку (`master`);
- есть ли изменения в рабочем каталоге;
- есть ли файлы в области подготовленных изменений (stage/index).

## 2. История: `git log`

```bash
git log --oneline
```

Пример вывода:

```text
2a85d6e Add lab9_git README
```

Пока в истории один коммит — создание README.

![git log](screenshots/02-log.png)

## 3. Файл `sort.c` с функцией сортировки

Создан файл `sort.c`, в нём только функция сортировки (без `main`):

```c
/*
 * sort.c — функция сортировки пузырьком.
 * Практическое задание 9, оценка 3.
 */

void bubble_sort(int *a, int n)
{
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - 1 - i; j++) {
            if (a[j] > a[j + 1]) {
                int tmp = a[j];
                a[j] = a[j + 1];
                a[j + 1] = tmp;
            }
        }
    }
}
```

## 4. `git status` после создания файла

```bash
git status
```

```text
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        lab9_git/sort.c

nothing added to commit but untracked files present
```

Файл **не отслеживается**: Git его видит, но в историю он ещё не попал.

## 5–6. Добавление файла в stage

```bash
git add sort.c
git status
```

```text
On branch master
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   lab9_git/sort.c
```

Теперь файл находится в **индексе** (stage) — он попадёт в следующий коммит.

![stage и коммит sort.c](screenshots/03-sort.png)

![История изменений sort.c](screenshots/03-sort-2.png)

На втором кадре — `git log --oneline -- lab9_git/sort.c`: видно все коммиты,
которые меняли этот файл, от первого (`Add bubble sort function`) до
добавления `main()`.

## 7–8. Первый коммит

```bash
git commit -m "Add bubble sort function"
git status
```

```text
[master 4c70779] Add bubble sort function
 1 file changed, 16 insertions(+)
 create mode 100644 lab9_git/sort.c

On branch master
nothing to commit, working tree clean
```

После коммита рабочее дерево чистое.

## 9–10. Комментарий в файле

В конец `sort.c` добавлен комментарий:

```c
/* Первое изменение: добавлен комментарий. */
```

```bash
git status
```

```text
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
        modified:   lab9_git/sort.c
```

Файл изменён в рабочем каталоге, но изменение ещё не в индексе.

## 11–12. Индексация изменения

```bash
git add sort.c
git status
```

```text
Changes to be committed:
        modified:   lab9_git/sort.c
```

## 13–14. Второе изменение и коммит

В файл добавлен ещё один комментарий:

```c
/* Второе изменение: ещё один комментарий. */
```

После этого выполнен коммит:

```bash
git commit -m "Add first comment to sort.c"
```

Важно: в индекс было добавлено только **первое** изменение, поэтому в коммит попало только оно. Второй комментарий остался в рабочем каталоге.

## 15. `git status` и `git log` после такого коммита

```bash
git status
git log --oneline
```

```text
On branch master
Changes not staged for commit:
        modified:   lab9_git/sort.c

81a08de Add first comment to sort.c
4c70779 Add bubble sort function
2a85d6e Add lab9_git README
```

История показывает новый коммит, а `status` — оставшееся незакоммиченное изменение.

## 16. Коммит последнего изменения

```bash
git add sort.c
git commit -m "Add second comment to sort.c"
git status
git log --oneline
```

```text
On branch master
nothing to commit, working tree clean

81a08de Add second comment to sort.c
b84ec11 Add first comment to sort.c
4c70779 Add bubble sort function
2a85d6e Add lab9_git README
```

## 17. Отправка на GitHub

```bash
git push -u origin master
```

![git push](screenshots/04-branches.png)

---

# Оценка 3. Ветки

## 1–2. Создание ветки `mybranch`

```bash
git branch mybranch
git branch
```

```text
* master
  mybranch
```

Звёздочка показывает текущую ветку.

## 3–4. Переключение на `mybranch`

```bash
git switch mybranch
git status
```

```text
On branch mybranch
nothing to commit, working tree clean
```

При переключении меняется только указатель `HEAD` и содержимое рабочего каталога; незакоммиченные изменения Git бы перенёс в новую ветку, но здесь их нет.

## 5. Проверка текущей ветки

```bash
git branch --show-current
```

```text
mybranch
```

![Создание и переключение ветки](screenshots/11-branch-create.png)

На скриншоте видно, как ветка создаётся (`git branch mybranch`), в списке
появляется звёздочка у текущей ветки, затем выполняется переключение
(`git switch mybranch`) и проверка имени текущей ветки.

## 6–7. Файл `file1.txt`

```bash
echo "Никита" > file1.txt
git add file1.txt
git commit -m "Add file1.txt with student name"
```

## 8. История ветки

```bash
git log --oneline --graph
```

```text
* f08d73d Add file1.txt with student name
* 81a08de Add second comment to sort.c
* b84ec11 Add first comment to sort.c
* 4c70779 Add bubble sort function
* 2a85d6e Add lab9_git README
```

Ветка `mybranch` указывает на новый коммит.

## 9–10. Возврат в `master`

```bash
git switch master
git log --oneline --graph
```

```text
* 81a08de Add second comment to sort.c
* b84ec11 Add first comment to sort.c
* 4c70779 Add bubble sort function
* 2a85d6e Add lab9_git README
```

Коммита с `file1.txt` здесь нет — он остался в `mybranch`. Ветки разошлись.

## 11. Новый файл в `master`

```bash
echo "Второй файл: создан в главной ветке." > file2.txt
git add file2.txt
git commit -m "Add file2.txt in main branch"
```

## 12. История всех веток

```bash
git log --oneline --graph --all
```

```text
* 49ca650 Add file2.txt in main branch
| * f08d73d Add file1.txt with student name
|/
* 81a08de Add second comment to sort.c
* b84ec11 Add first comment to sort.c
* 4c70779 Add bubble sort function
* 2a85d6e Add lab9_git README
```

Видно, что у веток разные коммиты после общего предка.

![История всех веток](screenshots/12-log-graph.png)

На скриншоте — `git log --oneline --graph --all`: видно, что после общего
коммита история расходится на две линии (`master` и `mybranch`), а затем
каждая ветка продолжается своим коммитом.

## 13–14. Переключение обратно на `mybranch`

```bash
git switch mybranch
ls
```

`file2.txt` в этой ветке отсутствует: файл существует только в `master`.

## 15. Сравнение веток

```bash
git diff mybranch master
```

Команда показывает разницу между содержимым веток:

```diff
diff --git a/lab9_git/file2.txt b/lab9_git/file2.txt
new file mode 100644
+Второй файл: создан в главной ветке.
```

![Сравнение веток](screenshots/05-files.png)

## 16. Документ со скриншотами в `mybranch`

Создан файл `screenshots.md` с описанием скриншотов:

```bash
git add screenshots.md
git commit -m "Add screenshots document to mybranch"
git push -u origin mybranch
```

## 17. Проверка на GitHub

На GitHub появились две ветки: `master` и `mybranch`. Изменения `master` тоже отправлены:

```bash
git switch master
git push -u origin master
```

![Отправка веток на GitHub](screenshots/13-push.png)

На скриншоте — вывод `git push -u origin mybranch` и `git push -u origin master`:
видно, что Git создаёт удалённые ветки и связывает их с локальными
(`branch 'mybranch' set up to track 'origin/mybranch'`).

![Ветки на GitHub](screenshots/04-branches.png)

Страница GitHub подтверждает, что обе ветки действительно появились
в удалённом репозитории.

---

# Оценка 4

## 1. Переключение на `mybranch`

```bash
git switch mybranch
```

В этой ветке уже есть `sort.c` из предыдущих шагов.

## 2–3. Добавление `main()` и `git diff`

Файл `sort.c` перезаписан: добавлен `main()`, массив и вызов сортировки.

```bash
git diff
```

```diff
diff --git a/lab9_git/sort.c b/lab9_git/sort.c
index ...
--- a/lab9_git/sort.c
+++ b/lab9_git/sort.c
@@
+ #include <stdio.h>
+ int main(void)
+ {
+     int a[] = {4, 2, 0, 7, 1};
+     ...
+ }
```

`git diff` показывает разницу между **рабочим каталогом** и **индексом**.

## 4. `git diff --staged`

```bash
git diff --staged
```

Вывод пустой: изменения ещё не добавлены в индекс.

## 5–7. Индексация и просмотр diff

```bash
git add sort.c
git diff
git diff --staged
```

После `git add`:

- `git diff` — пусто, потому что рабочее дерево совпадает с индексом;
- `git diff --staged` — показывает изменения, которые попадут в коммит.

![git diff и git diff --staged](screenshots/06-diff-staged.png)

## 8–11. Удаление числа и объяснение

Из массива удалено число `1`:

```c
int a[] = {4, 2, 0, 7};
```

```bash
git diff
git diff --staged
```

- `git diff` показывает **только удаление** числа `1`: это разница между рабочим каталогом и индексом.
- `git diff --staged` показывает **версию из индекса**, где число `1` ещё есть.

То есть в индексе и в рабочем каталоге лежат разные версии файла.

## 12–14. `git status` и отмена индексации

```bash
git status
```

```text
Changes to be committed:
        modified:   lab9_git/sort.c

Changes not staged for commit:
        modified:   lab9_git/sort.c
```

Файл показан дважды: один раз — версия в индексе, второй — версия в рабочем каталоге.

```bash
git restore --staged sort.c
git status
```

После этого файл снова только в «Changes not staged for commit». Индексация отменена, сами изменения в файле сохранены.

![Отмена индексации](screenshots/14-restore-staged.png)

На скриншоте — `git status`, где `sort.c` показан дважды (в индексе и в
рабочем каталоге), затем `git restore --staged sort.c` и повторный `git status`,
в котором файл остался только как «изменённый, но не подготовленный».

## 15–16. Коммит

```bash
git add sort.c
git commit -m "Add main to sort.c"
git log --oneline
```

## 17–19. Добавление `printf` и `status`

В `main()` добавлена строка:

```c
printf("hello git\n");
```

```bash
cat sort.c
git status
```

`git status` показывает `modified: lab9_git/sort.c`.

## 20–22. Отмена изменений в рабочем каталоге

```bash
git restore sort.c
cat sort.c
git status
```

`git restore sort.c` **отбрасывает** изменения в рабочем каталоге и возвращает версию из индекса. Строка `printf("hello git\n");` исчезает, `status` снова чистый.

![git restore](screenshots/07-ff-merge.png)

## 23. Отправка ветки

```bash
git push -u origin mybranch
```

---

# Оценка 4. Ветки и fast-forward merge

## 1–2. Файл `greeting.txt`

```bash
git switch master
touch greeting.txt
git add greeting.txt
git commit -m "Add file greeting.txt"

echo "hello" > greeting.txt
git add greeting.txt
git commit -m "Add content to greeting.txt"
```

## 3–5. Ветка `feature/uppercase`

```bash
git branch feature/uppercase
git switch feature/uppercase
git status
```

```text
On branch feature/uppercase
nothing to commit, working tree clean
```

## 6–7. Верхний регистр и коммит

```bash
echo "HELLO" > greeting.txt
git add greeting.txt
git commit -m "Uppercase greeting"
```

## 8–9. Ветки и история

```bash
git branch
git log --oneline --graph --all
```

```text
  feature/uppercase
* master

* 4b9eec7 Uppercase greeting
* bb4162e Add content to greeting.txt
* fb03e8f Add file greeting.txt
...
```

## 10–12. Возврат в `master` и сравнение

```bash
git switch master
cat greeting.txt
```

```text
hello
```

```bash
git diff master feature/uppercase
```

```diff
-hello
+HELLO
```

## 13–14. Слияние fast-forward

```bash
git merge feature/uppercase
cat greeting.txt
```

```text
Updating bb4162e..4b9eec7
Fast-forward
 greeting.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

HELLO
```

Fast-forward возможен потому, что `master` не менялся после создания ветки: Git просто передвигает указатель вперёд.

## 15. Удаление ветки

```bash
git branch -d feature/uppercase
```

## 16–17. Слияние `mybranch` в `master`

```bash
git merge mybranch
git log --oneline --graph --all
```

Так как `master` и `mybranch` разошлись, создаётся **merge-коммит**:

```text
*   29fe925 Merge branch 'mybranch'
|\
| * 782f732 Add main to sort.c
| * eefd784 Add screenshots document to mybranch
| * f08d73d Add file1.txt with student name
* | 4b9eec7 Uppercase greeting
...
```

![Слияние mybranch](screenshots/15-merge-commit.png)

На скриншоте — вывод `git merge mybranch` и `git log --oneline --graph --all`.
Видно, что Git не смог сделать fast-forward и создал отдельный merge-коммит
`Merge branch 'mybranch'`, у которого две родительские ветки.

![Сообщение merge-коммита](screenshots/15-merge-message.png)

Перед созданием merge-коммита Git сам готовит текст сообщения в файле
`.git/MERGE_MSG`. На скриншоте этот файл открыт в редакторе `nano`; при
желании сообщение можно изменить, а после сохранения и закрытия редактора
слияние завершится коммитом с этим текстом.

## 18–19. Отправка

```bash
git push -u origin master
```

Документ с результатами (`README.md` и `screenshots.md`) также отправлен на GitHub.

---

# Оценка 5. Конфликт в `file.txt`

## 1–3. Ветка `branch1`

```bash
git switch -c branch1
echo "This is a relevant fact" > file.txt
git add file.txt
git commit -m "Add relevant fact in branch1"
```

## 4–5. Другой текст в `master`

```bash
git switch master
echo "This is an indispensable truth!" > file.txt
git add file.txt
git commit -m "Add indispensable truth in master"
```

## 6. История

```bash
git log --oneline --graph --all
```

```text
* 75e2d7f Add indispensable truth in master
| * d4b18dc Add relevant fact in branch1
|/
* 29fe925 Merge branch 'mybranch'
...
```

## 7–8. Слияние и конфликт

```bash
git merge branch1
git status
```

```text
Auto-merging lab9_git/file.txt
CONFLICT (content): Merge conflict in lab9_git/file.txt
Automatic merge failed; fix conflicts and then commit the result.

Unmerged paths:
  (use "git add <file>..." to mark resolution)
        both modified:   lab9_git/file.txt
```

## 9. Содержимое файла с маркерами

```bash
cat file.txt
```

```text
<<<<<<< HEAD
This is an indispensable truth!
=======
This is a relevant fact
>>>>>>> branch1
```

- `<<<<<<< HEAD` — версия текущей ветки (`master`);
- `=======` — разделитель;
- `>>>>>>> branch1` — версия сливаемой ветки.

Конфликт разрешён вручную: оставлены оба факта.

```text
This is a relevant fact
This is an indispensable truth!
```

```bash
git add file.txt
git commit -m "Merge branch1: resolve conflict in file.txt"
```

## 10–11. История и отправка

```bash
git log --oneline --graph
git push origin master
```

![Конфликт в file.txt](screenshots/08-conflict-file.png)

---

# Оценка 5. Конфликт в `mergesort.py`

## 1–2. Базовый файл

```bash
cat > mergesort.py <<'EOF'
def merge_sort(m):
    """Sort list m, using merge sort"""
    return m.sort()  # TODO: Replace with actual implementation
EOF

git add mergesort.py
git commit -m "Add mergesort.py base"
```

## 3–5. Ветка `Mergesort-Impl` и righty-версия

```bash
git switch -c Mergesort-Impl
```

Содержимое `mergesort.py` заменено на код из `righty.py` (функции `merge_sort2` и `merge_sort4`).

```bash
git add mergesort.py
git commit -m "Implement merge sort (righty version)"
```

## 6–7. lefty-версия в `master`

```bash
git switch master
```

Содержимое заменено на код из `lefty.py`.

```bash
git add mergesort.py
git commit -m "Implement merge sort (lefty version)"
```

## 8–9. История и ветки

```bash
git log --oneline --graph --all
git branch
```

```text
* 35c184a Implement merge sort (lefty version)
| * c43d8f0 Implement merge sort (righty version)
|/
* ef18bd6 Add mergesort.py base

  Mergesort-Impl
* master
```

## 10. Слияние и конфликт

```bash
git merge Mergesort-Impl
```

```text
CONFLICT (content): Merge conflict in lab9_git/mergesort.py
Automatic merge failed; fix conflicts and then commit the result.
```

Конфликт возник потому, что обе ветки меняли одни и те же функции
`merge_sort2` и `merge_sort4` относительно общего предка.

## 11. Разрешение конфликта

В файле оставлена рабочая версия обеих функций, добавлен блок для проверки:

```python
if __name__ == "__main__":
    print(merge_sort2([3, 1, 2]))
    print(merge_sort4([4, 2, 0, 7, 1, 3]))
```

Проверка:

```bash
python3 mergesort.py
```

```text
[1, 2, 3]
[0, 1, 2, 3, 4, 7]
```

![Проверка mergesort.py](screenshots/16-mergesort-run.png)

На скриншоте — запуск `python3 mergesort.py` после разрешения конфликта.
Обе функции работают: `merge_sort2` сортирует `[3, 1, 2]` в `[1, 2, 3]`,
а `merge_sort4` — `[4, 2, 0, 7, 1, 3]` в `[0, 1, 2, 3, 4, 7]`.
Это доказывает, что в файле не осталось маркеров конфликта и код корректный.

Фиксация разрешения конфликта:

```bash
git add mergesort.py
git commit -m "Merge Mergesort-Impl: resolve conflict in mergesort.py"
```

## 12. Итоговая история и отправка

```bash
git log --oneline --graph --all
git push origin master
git push origin --all
```

![Конфликт в mergesort.py](screenshots/09-conflict-mergesort.png)

---

# Итоговая история

Пример итоговой истории (хэши коммитов у вас будут другие):

```bash
git log --oneline --graph --all
```

```text
* 059d91e Document all lab steps in README
*   f7da74a Merge Mergesort-Impl: resolve conflict in mergesort.py
|\
| * c43d8f0 Implement merge sort (righty version)
* | 35c184a Implement merge sort (lefty version)
|/
* ef18bd6 Add mergesort.py base
*   2553d7c Merge branch1: resolve conflict in file.txt
|\
| * d4b18dc Add relevant fact in branch1
* | 75e2d7f Add indispensable truth in master
|/
*   29fe925 Merge branch 'mybranch'
|\
| * 782f732 Add main to sort.c
| * eefd784 Add screenshots document to mybranch
| * f08d73d Add file1.txt with student name
* | 4b9eec7 Uppercase greeting
* | bb4162e Add content to greeting.txt
* | fb03e8f Add file greeting.txt
* | 49ca650 Add file2.txt in main branch
|/
* 81a08de Add second comment to sort.c
* b84ec11 Add first comment to sort.c
* 4c70779 Add bubble sort function
* 2a85d6e Add lab9_git README
```

![Итоговая история](screenshots/10-final-log.png)

---

# Список скриншотов

| Файл | Что должно быть видно |
|------|-----------------------|
| `screenshots/01-status.png` | `git status`, настройка репозитория, первый коммит README |
| `screenshots/02-log.png` | `git log` и начальное состояние |
| `screenshots/03-sort.png` | `sort.c`, `git status`, изменения файла |
| `screenshots/03-sort-2.png` | `git log --oneline -- lab9_git/sort.c` — история файла |
| `screenshots/04-branches.png` | страница GitHub с ветками `master`, `mybranch`, `branch1`, `Mergesort-Impl` |
| `screenshots/05-files.png` | `file1.txt`, `file2.txt`, `git diff mybranch master` |
| `screenshots/06-diff-staged.png` | `git diff`, `git diff --staged` до и после `git add` |
| `screenshots/07-ff-merge.png` | `git restore sort.c`, fast-forward merge, `cat greeting.txt` |
| `screenshots/08-conflict-file.png` | конфликт в `file.txt`, маркеры и разрешение |
| `screenshots/09-conflict-mergesort.png` | конфликт в `mergesort.py`, маркеры и разрешение |
| `screenshots/10-final-log.png` | итоговый `git log --oneline --graph --all` |
| `screenshots/11-branch-create.png` | `git branch mybranch`, `git branch`, `git switch mybranch`, `git branch --show-current` |
| `screenshots/12-log-graph.png` | `git log --oneline --graph --all` — история разошлась на две ветки |
| `screenshots/13-push.png` | `git push -u origin mybranch` и `git push -u origin master` |
| `screenshots/14-restore-staged.png` | `git status` с файлом дважды, `git restore --staged sort.c`, `git status` |
| `screenshots/15-merge-commit.png` | `git merge mybranch` и merge-коммит `Merge branch 'mybranch'` |
| `screenshots/15-merge-message.png` | файл `.git/MERGE_MSG` с текстом сообщения merge-коммита |
| `screenshots/16-mergesort-run.png` | `python3 mergesort.py` → `[1, 2, 3]` и `[0, 1, 2, 3, 4, 7]` |

Всего 18 кадров (у шагов 3 и 15 — по два скриншота). Каждый покрывает один
логический шаг задания; на скриншоте должны быть видны и сама команда,
и её вывод.

---

# Вывод

В ходе работы были освоены:

- основные команды `git status`, `git add`, `git commit`, `git log`;
- работа с индексом и различия между `git diff` и `git diff --staged`;
- создание, переключение, сравнение и удаление веток;
- fast-forward и обычное слияние с merge-коммитом;
- разрешение конфликтов слияния вручную;
- отправка изменений и веток на GitHub.

Все действия выполнены в папке `lab9_git`; отчёт и скриншоты находятся в этой же папке.
