## Definition of Done

- Implementiert ([SOLID](https://en.wikipedia.org/wiki/SOLID), [Clean Architecture](https://betterprogramming.pub/the-clean-architecture-beginners-guide-e4b7058c1165)) ([Erklärungsvideo](https://www.youtube.com/watch?v=Cch7uZegyr8))
- Getestet
- Dokumentiert (freier Stil? Spezifizieren)
- Genehmigt

## Branching mit Git

- [Gitflow](https://about.gitlab.com/topics/version-control/what-is-git-workflow/)
- Merge Request
	- main
	- developer
	- Genehmigung über 2 Personen (nicht der Entwickler)
		1. Funktionalitätstest
		2. Codeüberprüfung
- naming: feature/bug/... Taskname

```mermaid
gitGraph
    commit
    branch developer
    checkout developer
    commit
    branch feature/hotfix/bug
    checkout feature/hotfix/bug
    commit
    commit
    checkout developer
    merge feature/hotfix/bug
    checkout main
    merge developer
```