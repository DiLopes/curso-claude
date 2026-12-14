# CLAUDE.md

Instruções para o Claude ao trabalhar neste repositório.

## Sobre o projeto

Repositório de estudo do curso de Claude. Guarda as configurações que uso com o Claude, como as skills personalizadas.

## Estrutura

- `CLAUDE.md` contém estas instruções.
- `.claude/skills/linkedin-post/SKILL.md` é a skill que define como escrever posts para o LinkedIn (tom, tamanho, formato e o que é proibido).
- `.gitignore` deixa de fora arquivos que não devem ir para o repositório, como o `.env`.

## Como trabalhar aqui

- Responda e escreva sempre em português do Brasil.
- Quando eu pedir um post para o LinkedIn, siga a skill `linkedin-post`.
- Nunca coloque segredos (chaves de API, tokens, senhas) em arquivos versionados. Eles ficam no `.env`, que não é enviado para o GitHub.
- Antes de commitar, confira com `git status` que nenhum arquivo sensível foi incluído.
- Mensagens de commit curtas, em português, no imperativo (ex.: "Adiciona skill de post do LinkedIn").
