# Currículo Online — Maria Eduarda

Este repositório é um **template** para a atividade prática individual da disciplina DS881. O objetivo é aplicar conceitos de conteinerização, automação de pipeline CI/CD e governança de código em um cenário de projeto real (seu currículo ou portfólio profissional).

## Link em Produção

https://mariaeferreirac.github.io/ds881-curriculo-GRR20241549

## Executar Localmente

### Pré-requisito

- [Docker](https://www.docker.com/)

### Passos

```bash
docker compose up --build
```

Acesse no navegador:
```http
http://localhost:8080
```

Para parar o container:
```bash
docker compose down
```

## Branch Protection

A branch `main` foi configurada com as seguintes regras em **Settings → Branches → Add classic branch protection rules**:

- Require a pull request before merging
- Require approvals
- Require status checks to pass before merging
- Require conversation resolution before merging
- Do not allow bypassing the above settings

### Evidência

![Configuração da Branch Protection - Main](config-branch-main1.png)
