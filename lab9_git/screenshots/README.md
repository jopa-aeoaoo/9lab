# Скриншоты к практическому заданию 9

В этой папке лежат **заглушки**. Замените каждый файл настоящим скриншотом
терминала или страницы GitHub. Имена файлов менять не нужно — отчёт
`README.md` уже ссылается на них.

| Файл | Что снять |
|------|-----------|
| `01-status.png` | Первый `git status` в `lab9_git` и первый коммит с `README.md`. |
| `02-log.png` | `git log` (или `git log --oneline`) в начале работы. |
| `03-sort.png` | Созданный `sort.c` и `git status` (изменения файла). |
| `03-sort-2.png` | `git log --oneline -- lab9_git/sort.c` — история изменений файла. |
| `04-branches.png` | Страница GitHub с ветками `master`, `mybranch`, `branch1`, `Mergesort-Impl`. |
| `05-files.png` | `file1.txt`, `file2.txt`, вывод `git diff mybranch master`. |
| `06-diff-staged.png` | `git diff`, `git diff --staged` до и после `git add`. |
| `07-ff-merge.png` | `git restore sort.c`, `git merge feature/uppercase` (fast-forward), `cat greeting.txt`. |
| `08-conflict-file.png` | `git merge branch1`, `git status`, `cat file.txt` с маркерами, разрешённый файл. |
| `09-conflict-mergesort.png` | `git merge Mergesort-Impl`, `git status`, маркеры конфликта в `mergesort.py`. |
| `10-final-log.png` | Итоговый `git log --oneline --graph --all` и `git branch`. |
| `11-branch-create.png` | `git branch mybranch`, `git branch`, `git switch mybranch`, `git branch --show-current`. |
| `12-log-graph.png` | `git log --oneline --graph --all` — история разошлась на две ветки. |
| `13-push.png` | `git push -u origin mybranch` и `git push -u origin master`. |
| `14-restore-staged.png` | `git status` с `sort.c` дважды, `git restore --staged sort.c`, `git status`. |
| `15-merge-commit.png` | `git merge mybranch` и merge-коммит `Merge branch 'mybranch'`. |
| `15-merge-message.png` | Файл `.git/MERGE_MSG` с текстом сообщения merge-коммита. |
| `16-mergesort-run.png` | `python3 mergesort.py` → `[1, 2, 3]` и `[0, 1, 2, 3, 4, 7]`. |

## Как сделать скриншот

- **Ubuntu/GNOME:** клавиша `Print Screen` (весь экран) или `Shift+Print Screen`
  (выделенная область). Файл появится в `~/Pictures`.
- **Windows:** `Win+Shift+S`, затем выделить область; скриншот попадёт в буфер,
  вставить его можно в Paint и сохранить.
- **macOS:** `Cmd+Shift+4`.

Сохраняйте скриншоты под теми же именами, что в таблице, и кладите в эту папку.

После замены всех файлов выполните:

```bash
git add screenshots
git commit -m "Add screenshots to report"
git push origin master
```

Если главная ветка называется `main`, замените `master` на `main`.
