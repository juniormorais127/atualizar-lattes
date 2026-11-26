---
name: atualizar-lattes
description: >-
  Use whenever the user asks to inspect, audit, populate, update, improve the summary of,
  or publish any Currículo Lattes (CNPq) — including reading certificates from Google Drive
  or local files, finding published articles/ebooks/conference papers online, adding internships
  or work experience, or checking existing CV sections in Chrome.
---

# Atualizar Currículo Lattes (CNPq)

Workflow genérico para auditar, alimentar e publicar atualizações em **qualquer Currículo Lattes** aberto e logado no Google Chrome via Chrome DevTools.

---

## Regras Inegociáveis de Segurança e Integridade

1. **Nunca contornar login ou CAPTCHA:** se o Lattes, Gov.br, Google Drive ou qualquer site exibir tela de login, verificação de segurança ou CAPTCHA (`reCAPTCHA`, `DataDome`, `Turnstile` etc.), **pare imediatamente** e peça ao usuário para concluir manualmente no navegador.
2. **Nunca inventar dados:** não fabrique títulos de apresentação, datas, cidades, cargas horárias ou autoria. Se um dado não estiver no certificado, PDF oficial ou resposta do usuário, deixe em branco (quando opcional) ou confirme antes.
3. **Nunca clicar em `Enviar` (publicar no CNPq) sem ordem explícita do usuário:** salve cada registro individualmente (`Salvar`), valide o resultado e só clique em `Enviar` quando o usuário revisar ou mandar publicar (`"publique"`, `"envie"`).
4. **Integridade de autoria em e-books e livros:** sempre inspecione a *ficha catalográfica* e a página de *copyright* do PDF. Só cadastre em `Livros publicados/organizados` ou `Capítulos de livros` se o titular do currículo figurar como autor, coautor, organizador ou autor de capítulo. Créditos como membro de equipe, criação visual ou cartografia devem ir para `Produção técnica` (ex.: `Cartas, mapas ou similares`) ou constar no `Resumo`.

---

## Passo a Passo do Fluxo

### 1. Conectar ao Chrome e Identificar o Currículo Aberto
- Delegue a interação web ao subagente `browser` (mantendo uma aba/subagente dedicado ao Lattes e outro separado caso precise abrir Google Drive ou páginas de publicações).
- Verifique se o editor do Currículo Lattes (`https://wwws.cnpq.br/cvlattesweb/...`) já está aberto e logado no Chrome e **leia dinamicamente** da tela: nome do titular, `Lattes ID`, data da última atualização/publicação e nome em citações bibliográficas.
- Se o subagente falhar com erro de conexão (`DevToolsActivePort` não encontrado), oriente o usuário a abrir `chrome://inspect/#remote-debugging` no Chrome e ativar a depuração remota.
- Se a sessão tiver expirado ou pedir login/CAPTCHA, peça ao usuário para entrar manualmente no Chrome antes de continuar.

### 2. Auditar o Estado Atual do Lattes (Anti-duplicidade)
- Abra **`Imprimir currículo → Modelo: Completo`** (com todas as caixas marcadas) para mapear tudo o que já está salvo/publicado e verificar lacunas (ex.: `Resumo`, `Áreas de atuação`, `Atuação profissional`, `Projetos`, `Produções`, `Eventos`).
- Confira também diretamente as listas internas de seções que ocultam rascunhos vazios na impressão, especialmente **`Atuação → Atuação profissional`** (`pkg_ativ.lista`), **`Formação complementar`** (`pkg_formacao_compl.lista`) e **`Eventos`** (`pkg_evento.lista`).

### 3. Coletar e Verificar Novas Fontes
- **Google Drive ou arquivos locais:**
  - Abra links do Drive em uma **nova aba** sem fechar ou sair da aba do Lattes.
  - Role toda a lista de arquivos, confira o total de páginas (`Página X / Y`) de cada PDF e leia **todas** as páginas.
  - Detecte arquivos duplicados, certificados com nome em branco ou eventos fora do escopo acadêmico (ex.: esportivos) para confirmar com o usuário.
- **Publicações na Web (`artigos`, `anais`, `ebooks`):**
  - Busque pelo nome completo e variações de citação do titular do currículo (`search_web` + inspeção das páginas oficiais e PDFs via navegador) para confirmar título exato, ordem dos autores, ano, periódico/evento, volume, número, páginas/ID eletrônico, DOI e ISSN/ISBN.
  - Descarte falsos positivos de resumos automáticos de busca confirmando diretamente no PDF ou na página da editora.
- **Estágios e atuação profissional:**
  - Extraia nome oficial da instituição, tipo de vínculo, datas de início/fim, carga horária e atividades exercidas.

### 4. Classificar e Confirmar com o Usuário (Quando Houver Dúvidas)
- Apresente um resumo organizado antes de preencher quando houver:
  - Itens com anomalia (ex.: certificado sem nome preenchido) ou fora da área acadêmica;
  - Dúvidas de período/status atual (ex.: se um estágio citado no resumo já encerrou);
  - Proposta de melhoria do `Resumo` (em 3ª pessoa acadêmica objetiva, Português e Inglês) e correções em `Áreas de atuação` ou `Projetos`.
- Se o usuário confirmar (`"inclua tudo"`, `"pode cadastrar"`), siga para o preenchimento.

### 5. Regras Técnicas e Peculiaridades do `cvlattesweb`
- **`Formação complementar` (`pkg_formacao_compl`):**
  - Campo **`Nome do curso`** tem limite máximo de **75 caracteres** (ajuste de forma limpa sem cortar palavras no meio).
  - Opções disponíveis em **`Nível`**: `Curso De Curta Duração`, `Extensão Universitária`, `Mba`, `Outros`.
  - Ao cadastrar nova instituição brasileira, **`UF`** é obrigatório quando `País = Brasil`.
- **`Participação em eventos` (`PKG_EVENTO.form`):**
  - Selecionar `Forma de participação = Participante` torna **`Título da apresentação` obrigatório**. Quando não houver apresentação de trabalho/pôster, use **`Ouvinte`** para não inventar título.
  - `Cidade` aceita valor em branco quando o certificado não informa o município.
- **Publicações com DOI (`Artigos` / `Trabalhos em anais`):**
  - Se o Lattes recusar o DOI por divergência do nome do autor com os metadados do CrossRef, verifique a grafia usada no DOI e adicione essa variação exata em **`Identificação → Nome em citações bibliográficas`** mantendo o nome principal intacto.
  - O autopreenchimento por DOI pode concatenar título em português + inglês no mesmo campo; revise `Título` e `Traduções` antes de salvar.
- **`Resumo` (`Dados gerais → Resumo`):**
  - Limite de **4000 caracteres** por idioma.
  - Atualize **`Texto inicial` (PT)** e **`Tradução` (EN)** sem entidades HTML residuais (como `#8203;`) ou falhas de pontuação.
- **Padronização de coautores (`Menu secundário → Autores citados no Currículo`):**
  - Permite corrigir a grafia de um coautor uma única vez e propagar para todos os projetos e produções vinculados.

### 6. Salvar, Conferir e Publicar
- Divida lotes grandes no subagente `browser` (ex.: 4–5 itens por vez) para evitar falhas por excesso de etapas.
- Após salvar todos os itens (`Salvar`), valide tudo em **`Imprimir currículo → Completo`**.
- Só clique em **`Enviar`** quando o usuário confirmar ou mandar publicar explicitamente; aceite a declaração padrão se não houver CAPTCHA e confirme a mensagem `"O currículo foi enviado para publicação."` junto às novas datas de **`Última atualização`** e **`Última publicação`**.
