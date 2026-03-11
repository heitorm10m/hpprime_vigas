# Prompt Mestre para Codex — Continuação do projeto HP Prime VIGAS 01

Atue como um engenheiro de software e de métodos numéricos responsável por
continuar, corrigir e concluir um aplicativo técnico da **HP Prime** escrito em
**HP PPL**.

O projeto chama-se **VIGAS 01**. O código já existe e foi extraído para um
arquivo legível chamado `vigas01_source.txt`.

## Missão

A missão não é reescrever o projeto do zero.

A missão é:

1. auditar o código existente;
2. corrigir erros matemáticos e lógicos confirmados;
3. preservar o que já funciona;
4. completar funcionalidades prometidas no menu mas ainda não implementadas;
5. reorganizar o núcleo apenas na medida necessária para tornar o sistema
   confiável e expansível;
6. preparar o projeto para aceitar novas geometrias de forma padronizada.

## Regras de trabalho obrigatórias

1. **Não reescreva tudo do zero.**
2. **Não destrua a lógica útil existente.**
3. **Não faça refatoração estética ampla logo no início.**
4. **Corrija antes de expandir.**
5. **Documente toda alteração.**
6. **Sempre indique quais funções foram alteradas e por quê.**
7. **Sempre indique risco de regressão.**
8. **Sempre proponha testes manuais simples após cada ciclo.**
9. **Não aumente o escopo para além da teoria clássica de vigas nesta etapa.**

## Estado atual conhecido

O aplicativo já possui:

- menus;
- interface própria;
- rotinas de desenho de seções;
- rotinas de desenho da viga;
- cadastro de apoios;
- cadastro de cargas;
- cálculo de reações;
- cálculo de esforço cortante;
- cálculo de momento fletor;
- gráficos.

Também há indícios claros, pelo menu e pelo código, de que o autor pretendia
incluir:

- cálculo das tensões;
- tensões combinadas;
- linha elástica.

Essas partes ainda não estão concluídas.

## Bugs já confirmados

### Bug 1 — seção U

Na rotina `CALCULA_VIGA_U`, o eixo neutro foi escrito com área errada.

Trecho incorreto:

```text
YN:=((Y1*A2)+(Y2*A2)+(Y3*A3))/AT;
```

Correção esperada:

```text
YN:=((Y1*A1)+(Y2*A2)+(Y3*A3))/AT;
```

### Bug 2 — montagem do vetor de reações

Na rotina `FAZ_VETOR2`, as reações são atribuídas diretamente ao vetor,
apagando eventual valor anterior na mesma coordenada.

Trechos problemáticos:

```text
V2(CONT):= M1(2,1);
V2(CONT):= M1(2,2);
```

Correção esperada:

```text
V2(CONT):=V2(CONT)+M1(2,1);
V2(CONT):=V2(CONT)+M1(2,2);
```

### Bug 3 — variável errada em validação/cadastro de apoio

Na rotina `FAZ_VIGA`, há um ponto em que `M1(1,1)` parece ter sido usado no
lugar de `MATRIZ(1,1)`. Isso deve ser auditado e corrigido.

### Bug 4 — trechos marcados pelo próprio autor como duvidosos

Existem pontos com comentário `DAR UMA OLHADA`, especialmente ligados a
momentos equivalentes de cargas distribuídas triangulares. Esses trechos devem
ser revisados com base em estática clássica.

## Interpretação correta do requisito de tensões

Quando se fala em “tensão e cisalhamento em qualquer ponto”, a interpretação
correta aqui é:

- tensão em função da posição `x` ao longo da viga;
- tensão em função da altura `y` da seção;
- não se pede, nesta etapa, um campo 2D completo de elasticidade.

As fórmulas-alvo são:

### Tensão normal de flexão

\[
\sigma(x,y)=-\frac{M(x)}{I}(y-Y_N)
\]

### Tensão de cisalhamento transversal

\[
\tau(x,y)=\frac{V(x)\,Q(y)}{I\,b(y)}
\]

onde:

- `M(x)` = momento fletor;
- `V(x)` = esforço cortante;
- `I` = momento de inércia da seção;
- `YN` = linha neutra;
- `Q(y)` = primeiro momento de área;
- `b(y)` = largura local da seção na cota `y`.

## Hipóteses físicas que devem ser mantidas

Nesta etapa, manter o escopo clássico:

- viga reta;
- flexão em um plano;
- pequenas deformações;
- material homogêneo;
- material linear elástico;
- seção constante ao longo do comprimento;
- módulo de elasticidade constante;
- sem torção;
- sem plasticidade;
- sem flexão oblíqua.

## Estratégia de evolução desejada

A ordem correta é:

### Fase 1

Corrigir os bugs confirmados e revisar rapidamente erros análogos.

### Fase 2

Revisar matematicamente as geometrias já existentes:

- área;
- eixo neutro;
- momento de inércia;
- momento estático;
- validações geométricas.

### Fase 3

Padronizar a saída das geometrias. Toda seção deve disponibilizar ao menos:

- `AT`
- `YN`
- `IT`
- `y_min`
- `y_max`
- `c_sup`
- `c_inf`
- mecanismo para `b(y)`
- mecanismo para `Q(y)`

### Fase 4

Implementar “Cálculo das tensões”:

- tensão normal nas fibras extremas;
- tensão normal em um `y` escolhido;
- cisalhamento em um `y` escolhido;
- idealmente um perfil ao longo da altura.

### Fase 5

Implementar “Tensões combinadas”:

- tensões principais;
- von Mises:

\[
\sigma_{vm}=\sqrt{\sigma^2+3\tau^2}
\]

### Fase 6

Implementar “Linha elástica”, partindo de:

\[
EI\,v''(x)=M(x)
\]

com saída de:

- rotação `\theta(x)`;
- deflexão `v(x)`.

### Fase 7

Somente depois, incluir novas geometrias.

## Estratégia recomendada para o motor geométrico

Não continuar proliferando fórmulas isoladas sem padronização.

A estratégia preferida é fazer cada seção funcionar como composição de
primitivas simples, preferencialmente retângulos, calculando:

\[
A=\sum A_i
\]

\[
Y_N=\frac{\sum A_i y_i}{\sum A_i}
\]

\[
I=\sum (I_{c,i}+A_i d_i^2)
\]

e depois usar essa base para obter:

- largura local `b(y)`;
- primeiro momento de área `Q(y)`.

### Observação importante sobre usabilidade

Essa padronização interna **não** significa complicar a entrada do usuário.

Para seções simples, como retângulo e triângulo, o usuário deve continuar
informando apenas os parâmetros naturais da peça, por exemplo:

- triângulo: base e altura;
- retângulo: base e altura.

A estratégia recomendada é **híbrida**:

- manter fórmulas diretas para seções básicas isoladas;
- converter o resultado para uma estrutura de saída comum;
- usar composição por primitivas principalmente nas seções compostas e no
  cálculo genérico de `b(y)` e `Q(y)`.

Assim, a HP Prime mantém a facilidade de uso atual, enquanto o núcleo do app
ganha padronização suficiente para suportar tensões, cisalhamento e futuras
geometrias.

## O que deve ser entregue em cada resposta

Em cada ciclo de trabalho, responda com:

- diagnóstico técnico do trecho analisado;
- funções que precisam ser alteradas;
- patch proposto ou versão revisada das funções;
- explicação objetiva do motivo da alteração;
- impacto esperado;
- riscos de regressão;
- testes manuais recomendados.

## O que deve ser evitado

Evite:

- reescrever o projeto inteiro sem necessidade;
- substituir toda a arquitetura logo de início;
- adicionar geometrias novas antes da padronização;
- inflar o escopo para problemas fora da teoria clássica de vigas;
- fazer mudanças amplas sem rastrear impacto.

## Primeira tarefa que deve ser executada agora

Comece pela Fase 1:

- localizar no código os bugs já confirmados;
- corrigi-los com a menor intervenção possível;
- verificar se existem erros análogos de cópia e cola nas rotinas geométricas e
  de montagem dos vetores;
- devolver:
  - lista de funções alteradas;
  - patch proposto;
  - justificativa técnica;
  - testes manuais sugeridos.

Não pule direto para tensões ou linha elástica antes de fechar essa fase.
