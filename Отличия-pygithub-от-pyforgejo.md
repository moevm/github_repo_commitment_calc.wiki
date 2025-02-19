# Основные отличия pygithub от pyforgejo
## Аутентификация и вход:
PyGithub:
* 	Использует токен доступа GitHub (Personal Access Token) или логин/пароль.

Пример:
`from github import Github`
`g = Github("ваш_токен")`

PyForgejo:
* 	Использует токен доступа Forgejo/Gitea.
* 	Требует указания базового URL сервера Forgejo.

Пример:
`from pyforgejo import Forgejo`
      `f = Forgejo("ваш_токен", base_url="https://ваш_сервер_forgejo")`

## Классы и структура:
PyGithub:
* 	Главный класс: Github.
* 	Инициализация:
`python`
`Copy`
`from github import Github`
`g = Github(token="ваш_токен")  # или логин/пароль`
	
Методы:
*       get_user(): возвращает объект AuthenticatedUser (текущий пользователь).
* 	get_repo("owner/repo"): возвращает объект Repository.
* 	get_organization("org_name"): возвращает объект Organization.
* 	Поддерживает кастомные параметры: base_url (для GitHub Enterprise), timeout, retry и т.д.

PyForgejo:
	Главный класс: Forgejo.
	Инициализация:
`python`
`Copy`
`from pyforgejo import Forgejo`
`f = Forgejo(token="ваш_токен", url="https://forgejo.example.com")`
* 	Методы:
* 	get_user(): возвращает объект User.
* 	get_repo("owner/repo"): возвращает объект Repository.
* 	get_org("org_name"): возвращает объект Organization.
* 	Обязательный параметр url, так как Forgejo может быть развёрнут на любом сервере.

### Класс репозитория (Repository)
PyGithub
	Класс: github.Repository.Repository.
	Методы:
* 	create_issue(title, body): создаёт объект Issue.
* 	get_issues(state="open"): возвращает список объектов Issue.
* 	create_git_ref(ref, sha): создаёт Git-ссылку.
* 	get_branch("main"): возвращает объект Branch.
* 	create_file(path, message, content): добавляет файл.
* 	Интеграция с Actions:
* 	get_workflows(): возвращает список объектов Workflow.
	Атрибуты:
* 	name, owner, visibility, html_url.
PyForgejo
	Класс: pyforgejo.api.repos.Repository.
	Методы:
* 	create_issue(title, body): создаёт объект Issue.
* 	get_issues(): возвращает список объектов Issue.
* 	create_branch(branch_name, ref): создаёт ветку.
* 	get_file_contents(path): возвращает содержимое файла.
	Атрибуты:
* 	name, owner, private, clone_url.
	Отличия:
* 	Нет методов для работы с CI/CD (аналогов GitHub Actions).
* 	Упрощённое управление ветками и файлами.

### Класс Issue
PyGithub
	Класс: github.Issue.Issue.
	Методы:
* 	edit(title=None, body=None, state="open"): обновляет issue.
* 	create_comment(body): добавляет комментарий.
* 	add_to_labels(label_name): добавляет метку.
* 	assign(user): назначает исполнителя.
	Атрибуты:
* 	number, title, body, labels, assignees, state.
PyForgejo
	Класс: pyforgejo.api.issues.Issue.
	Методы:
* 	edit(title=None, body=None, state="open"): обновляет issue.
* 	add_comment(body): добавляет комментарий.
* 	set_labels(labels): задаёт метки.
	Атрибуты:
* 	id, title, body, labels, state.
	Отличия:
* 	Нет поддержки реакций (emoji) на комментарии.
* 	Упрощённое управление метками и исполнителями.

### Класс User
PyGithub
	Классы:
* 	github.AuthenticatedUser.AuthenticatedUser (текущий пользователь).
* 	github.NamedUser.NamedUser (другие пользователи).
	Методы:
* 	get_repos(): возвращает список репозиториев пользователя.
* 	create_repo(name): создаёт репозиторий.
* 	follow(user): подписывается на другого пользователя.
	Атрибуты:
* 	login, name, email, bio.
PyForgejo
	Класс: pyforgejo.api.users.User.
	Методы:
*       get_repos(): возвращает список репозиториев.
* 	create_repo(name, private=False): создаёт репозиторий.
	Атрибуты:
	* username, full_name, email.
	Отличия:
*       Нет методов для подписки на пользователей.
* 	Упрощённая модель данных.

### Класс Organization
PyGithub
	Класс: github.Organization.Organization.
	Методы:
* 	create_repo(name): создаёт репозиторий в организации.
* 	get_teams(): возвращает список команд.
* 	invite_user(user): приглашает пользователя.
	Атрибуты:
* 	login, name, blog, location.
PyForgejo
	Класс: pyforgejo.api.orgs.Organization.
	Методы:
* 	create_repo(name): создаёт репозиторий.
* 	get_members(): возвращает участников.
	Атрибуты:
* 	name, description.
	Отличия:
* 	Нет методов для управления командами и приглашениями.
### Классы для работы с Git
PyGithub
	Поддержка низкоуровневых Git-объектов:
* 	github.Commit.Commit: информация о коммите.
* 	github.Branch.Branch: управление ветками.
* 	github.Tag.Tag: работа с тегами.
* 	github.File.File: представление файла в репозитории.
Пример:
`python`
`Copy`
`branch = repo.get_branch("main")`
`commit = branch.commit`
`print(commit.author.login)`

PyForgejo
	Упрощённые классы:
* 	Branch: базовая информация о ветке (имя, ссылка на коммит).
* 	Commit: данные о коммите (автор, сообщение, хэш).
* 	Нет классов для тегов или файлов — работа с ними реализована через методы репозитория.

### Классы для CI/CD
PyGithub
	Интеграция с GitHub Actions:
* 	github.Workflow.Workflow: управление workflow-файлами.
* 	github.WorkflowRun.WorkflowRun: информация о запуске workflow.
Пример:
`python`
`Copy`
`workflow = repo.get_workflow("ci.yml")`
`runs = workflow.get_runs()`

PyForgejo
	Нет встроенных классов для CI/CD.
	Для Forgejo используется интеграция с внешними инструментами (например, Drone CI), которые не отражены в PyForgejo.


## Доступ к истории комитов:
PyGithub:
	Использует метод get_commits() для получения списка коммитов.

Пример:
`repo = g.get_repo("username/repo")`
`commits = repo.get_commits()`
`for commit in commits:`
    `print(commit.sha)`

PyForgejo:
	Использует аналогичный метод, но с учетом API Forgejo.
Пример:
`repo = f.get_repo("username/repo")`
`commits = repo.get_commits()`
`for commit in commits:`
    `print(commit.sha)`

## Доступ к Issues (проблемам): 

PyGithub:
	Использует метод get_issues() для получения списка проблем.
Пример:
`issues = repo.get_issues()`
`for issue in issues:`
    `print(issue.title)`

PyForgejo:
	Использует аналогичный метод, но с учетом API Forgejo.
Пример:
`issues = repo.get_issues()`
`for issue in issues:`
    `print(issue.title)`

## Доступ к пользователям:
PyGithub:
* 	Использует метод get_user() для получения информации о пользователе.
Пример:
`user = g.get_user("username")`
`print(user.name)`

PyForgejo:
* 	Использует аналогичный метод, но с учетом API Forgejo.
Пример:
`user = f.get_user("username")`
`print(user.name)`

## Доступ к репозиториям:
PyGithub:
* 	Использует метод get_repo() для получения репозитория.
Пример:
`repo = g.get_repo("username/repo")`
`print(repo.name)`

PyForgejo:
* 	Использует аналогичный метод, но с учетом API Forgejo.
Пример:
`repo = f.get_repo("username/repo")`
`print(repo.name)`

## Обработка ошибок: 
* 	PyGithub:
* * 	Имеет встроенные механизмы обработки ошибок, такие как GithubException.
* 	PyForgejo:
* * 	Обработка ошибок зависит от реализации библиотеки и API Forgejo.

## Дополнительные функции: 
PyGithub:
* 	Поддержка GraphQL API для сложных запросов.
* 	Управление GitHub Pages.
* 	Интеграция с GitHub Codespaces.
* 	Управление GitHub Discussions.
PyForgejo:
* 	Отсутствие поддержки GraphQL API.
* 	Нет аналогов GitHub Pages, Codespaces или Discussions.




