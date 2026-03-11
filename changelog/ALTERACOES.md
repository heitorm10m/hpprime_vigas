# Alterações do Projeto

## Formato de registro

Para cada alteração relevante, registrar:

- data;
- função alterada;
- problema encontrado;
- correção aplicada;
- impacto esperado;
- validação realizada.

## Histórico

### 2026-03-11

- Estrutura inicial do projeto criada.
- Arquivos originais do app copiados para `original/`.
- Documentação-base e `AGENTS.md` adicionados.
- Início da Fase 1 sobre a cópia de trabalho em `novo/`.
- Corrigido bug da seção `U` em `CALCULA_VIGA_U`:
  - `YN:=((Y1*A2)+(Y2*A2)+(Y3*A3))/AT;`
  - para
  - `YN:=((Y1*A1)+(Y2*A2)+(Y3*A3))/AT;`
- Corrigido bug de sobrescrita de reações em `FAZ_VETOR2`:
  - atribuições diretas foram trocadas por soma acumulada em `V2(CONT)`.
- Corrigido bug de variável errada em `FAZ_VIGA`:
  - `M1(1,1):=0;`
  - para
  - `MATRIZ(1,1):=0;`
- Trechos marcados como `DAR UMA OLHADA` em cargas triangulares permanecem pendentes de validação estática específica antes de alteração.
- Auditoria complementar da Fase 1 realizada nas rotinas geométricas de 2 e 3 áreas e na montagem dos vetores.
- Não foi identificado outro bug confirmado com o mesmo nível de evidência dos três anteriores.
- O reaproveitamento de `CALCULA_VIGA_EM_T` no menu da seção `⊥` foi mantido:
  - a rotina se comporta como cálculo genérico de duas áreas empilhadas;
  - nesta etapa não há evidência suficiente para tratar isso como erro.
- Início da Fase 2 com validação geométrica mínima das seções retangulares:
  - `FAZ_VIGA_QUADRADA` agora rejeita largura ou altura menores ou iguais a zero;
  - `FAZ_VIGA_QUADRADA_F` agora rejeita dimensões nulas/negativas e geometrias vazadas colapsadas (`2*D >= A` ou `2*C >= B`).
