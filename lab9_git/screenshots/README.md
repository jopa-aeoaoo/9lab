# Скриншоты к практическому заданию 9

В этой папке лежат **заглушки**. Замените каждый файл настоящим скриншотом
терминала или страницы GitHub. Имена файлов менять не нужно — отчёт
`README.md` уже ссылается на них.

| Файл | Что снять |
|------|-----------|
| `01-status.png` | Первый `git status` в `lab9_git` и первый коммит с `README.md`. |
| `02-log.png` | `git log` (или `git log --oneline`) в начале работы. |
| `03-sort.png` | Созданный `sort.c`, `git status` (untracked), `git add`, `git status` (staged), `git commit`. |
| `04-branches.png` | `git push` и страница GitHub с ветками `master` и `mybranch`. |
| `05-files.png` | `file1.txt`, `file2.txt`, вывод `git diff mybranch master`. |
| `06-diff-staged.png` | `git diff`, `git diff --staged`, `git status` с `sort.c` дважды, `git restore --staged sort.c`. |
| `07-ff-merge.png` | `git restore sort.c`, `git merge feature/uppercase` (fast-forward), `cat greeting.txt`. |
| `08-conflict-file.png` | `git merge branch1`, `git status`, `cat file.txt` с маркерами, разрешённый файл. |
| `09-conflict-mergesort.png` | `git merge Mergesort-Impl`, `git status`, `cat mergesort.py` с маркерами, разрешение и `python3 mergesort.py`. |
| `10-final-log.png` | Итоговый `git log --oneline --graph --all` и `git branch`. |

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
