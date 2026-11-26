# Skill `atualizar-lattes` (CNPq) para Antigravity

Skill reutilizável para auditar, alimentar e publicar atualizações em **qualquer Currículo Lattes (CNPq)** aberto e logado no Google Chrome via Chrome DevTools.

## O que ela faz

- Conecta-se à aba do Currículo Lattes já aberta e logada no Chrome (lendo dinamicamente nome e `Lattes ID` do titular).
- Audita o currículo atual (`Imprimir currículo → Completo` e listas internas) para evitar duplicidades.
- Lê certificados em pastas do Google Drive ou arquivos locais (incluindo PDFs multipágina) e verifica publicações na web (DOI, ISSN, ISBN e *ficha catalográfica*).
- Aplica as regras e limitações reais do sistema `cvlattesweb` (limite de 75 caracteres em *Formação complementar*, uso de `Ouvinte` vs `Participante`, variações de nome em citações para validação de DOI, limpeza do `Resumo` em PT e EN).
- Nunca contorna login/CAPTCHA e nunca publica (`Enviar`) sem confirmação explícita do usuário.

## Como instalar

### Uso global (disponível em qualquer projeto)
Copie a pasta `atualizar-lattes/` para:
- **Windows:** `C:\Users\<seu-usuario>\.gemini\config\skills\atualizar-lattes\`
- **Linux / macOS:** `~/.gemini/config/skills/atualizar-lattes/`

### Uso por projeto
Copie a pasta `atualizar-lattes/` para `.agents/skills/atualizar-lattes/` na raiz do projeto.

## Pré-requisitos no Chrome

1. Abrir o [Currículo Lattes](https://lattes.cnpq.br/) no Chrome e fazer **login + CAPTCHA manualmente**.
2. Ativar a depuração remota em `chrome://inspect/#remote-debugging`.
