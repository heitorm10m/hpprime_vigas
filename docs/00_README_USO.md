# Pacote de handoff para Codex — HP Prime VIGAS 01

Este pacote foi preparado para orientar o Codex a continuar, corrigir e concluir
o aplicativo **VIGAS 01** da **HP Prime**, escrito em **HP PPL**.

## Arquivos deste pacote

- `00_README_USO.md` — instruções de uso do pacote.
- `01_MANIFESTO_PROJETO.md` — visão geral do projeto, escopo e objetivo final.
- `02_ESTADO_ATUAL_E_BUGS.md` — auditoria técnica do estado atual e bugs já identificados.
- `03_ROADMAP_IMPLEMENTACAO.md` — ordem de trabalho recomendada.
- `04_ESPECIFICACAO_TECNICA.md` — definição do que deve ser implementado e como estruturar o núcleo.
- `05_PROMPT_MESTRE_CODEX.md` — prompt consolidado para ser enviado ao Codex.
- `06_CHECKLIST_VALIDACAO.md` — critérios de aceitação e validação.

## Como usar no Codex

1. Envie para o Codex:
   - o arquivo-fonte extraído `vigas01_source.txt`;
   - se possível, também o `.hpappprgm` original;
   - todos os arquivos deste pacote.

2. Peça explicitamente para o Codex:
   - **não reescrever tudo do zero**;
   - preservar a lógica útil existente;
   - corrigir o núcleo antes de expandir;
   - documentar cada alteração;
   - sempre indicar em que função mexeu e por quê.

3. Trabalhe em fases curtas. A melhor sequência é:
   - Fase 1: correção dos bugs certos;
   - Fase 2: padronização do motor geométrico;
   - Fase 3: implementação de tensões;
   - Fase 4: implementação da linha elástica;
   - Fase 5: inclusão de novas geometrias.

## Estrutura de organização recomendada

Se estiver usando um repositório ou pasta local, recomenda-se algo assim:

```text
hp-prime-vigas/
├─ original/
│  ├─ vigas01.hpappprgm
│  └─ vigas01_source.txt
├─ docs/
│  ├─ 01_MANIFESTO_PROJETO.md
│  ├─ 02_ESTADO_ATUAL_E_BUGS.md
│  ├─ 03_ROADMAP_IMPLEMENTACAO.md
│  ├─ 04_ESPECIFICACAO_TECNICA.md
│  └─ 06_CHECKLIST_VALIDACAO.md
├─ prompts/
│  └─ 05_PROMPT_MESTRE_CODEX.md
└─ changelog/
   └─ ALTERACOES.md
```
