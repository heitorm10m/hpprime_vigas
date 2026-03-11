# Roadmap de Implementação — HP Prime VIGAS 01

## Objetivo

Concluir o aplicativo **VIGAS 01** com o menor risco possível de regressão, preservando a base útil existente e expandindo o projeto de forma controlada.

A regra central é:

**corrigir antes de expandir**.

---

## Fase 0 — Preservação e baseline

Antes de qualquer alteração, deve-se congelar uma baseline do código atual.

### Tarefas
- preservar o arquivo original sem alterações;
- preservar a versão extraída legível;
- registrar os bugs já confirmados;
- evitar “refatoração estética” prematura;
- definir um pequeno conjunto de casos de teste manuais.

### Saída esperada
- baseline preservada;
- lista inicial de testes;
- escopo de trabalho estabilizado.

---

## Fase 1 — Correção dos bugs confirmados

Esta é a primeira fase obrigatória.

### Tarefas
1. corrigir o erro da seção U:
   - substituir o uso indevido de `A2` por `A1` na expressão do eixo neutro;

2. corrigir a montagem do vetor de reações em `FAZ_VETOR2`:
   - trocar atribuições por soma acumulada;

3. corrigir a variável errada no cadastro/validação de apoio em `FAZ_VIGA`;

4. revisar os trechos marcados pelo autor como “DAR UMA OLHADA”, especialmente em cargas distribuídas triangulares;

5. revisar rapidamente se há outros erros análogos de cópia e cola nas rotinas geométricas.

### Critério de saída
- bugs confirmados corrigidos;
- sem perda de funcionalidade existente;
- reações, cortante e momento ainda funcionando.

---

## Fase 2 — Revisão matemática das geometrias existentes

Depois dos bugs certos, é necessário validar a matemática do que já existe.

### Tarefas
- revisar seção por seção;
- conferir:
  - área total;
  - eixo neutro;
  - momento de inércia;
  - momento estático;
- verificar coerência física para casos simples;
- adicionar validações geométricas de entrada.

### Exemplos de validação
- dimensões não podem ser negativas;
- espessuras não podem exceder limites físicos;
- geometrias vazadas não podem colapsar a seção;
- larguras e alturas devem manter compatibilidade geométrica.

### Critério de saída
- seções atuais matematicamente auditadas;
- entradas inválidas rejeitadas;
- erros grosseiros eliminados.

---

## Fase 3 — Padronização do motor geométrico

Esta é a fase mais importante para viabilizar as próximas.

### Objetivo
Fazer com que toda seção devolva a mesma estrutura mínima de propriedades.

### Estrutura-alvo mínima
Cada seção deve disponibilizar:

- `AT` — área total;
- `YN` — posição do eixo neutro;
- `IT` — momento de inércia em relação ao eixo de flexão;
- `c_sup` — distância até a fibra superior;
- `c_inf` — distância até a fibra inferior;
- `y_min`;
- `y_max`;
- mecanismo para obter `b(y)`;
- mecanismo para obter `Q(y)`.

### Tarefas
- padronizar saída das rotinas geométricas;
- reduzir duplicação desnecessária;
- organizar melhor o armazenamento das propriedades;
- preparar base para cálculo de tensões.

### Critério de saída
- qualquer seção ativa pode alimentar o módulo de tensões com interface única.

---

## Fase 4 — Implementação das tensões

Com o motor geométrico consolidado, entra o pós-processamento.

### 4.1 Tensão normal de flexão

Implementar:

\[
\sigma(x,y)=-\frac{M(x)}{I}\,(y-Y_N)
\]

### 4.2 Tensão de cisalhamento transversal

Implementar:

\[
\tau(x,y)=\frac{V(x)\,Q(y)}{I\,b(y)}
\]

### Escopo inicial recomendado
Implementar primeiro:

- tensão normal na fibra superior;
- tensão normal na fibra inferior;
- cisalhamento máximo;
- consulta em um ponto \(y\) escolhido pelo usuário.

### Critério de saída
- opção de menu “Cálculo das tensões” funcional;
- resultados coerentes para seções simples.

---

## Fase 5 — Tensões combinadas

Depois da tensão normal e do cisalhamento, implementar combinação.

### Implementação recomendada
- tensões principais no ponto;
- tensão equivalente de von Mises:

\[
\sigma_{vm}=\sqrt{\sigma^2+3\tau^2}
\]

### Critério de saída
- opção “Mostrar tensões combinadas” funcional.

---

## Fase 6 — Linha elástica

Com esforços e propriedades geométricas já organizados, implementar deflexão.

### Base física
Resolver:

\[
EI\,v''(x)=M(x)
\]

e obter:

\[
\theta(x)=v'(x)
\]

\[
v(x)
\]

com condições de contorno apropriadas.

### Escopo inicial recomendado
- viga biapoiada;
- viga com engaste;
- \(E\) constante;
- \(I\) constante ao longo da viga.

### Critério de saída
- opção “Linha elástica” funcional;
- deslocamentos e rotações coerentes para casos clássicos.

---

## Fase 7 — Inclusão de novas geometrias

Somente após a consolidação das fases anteriores.

### Estratégia recomendada
Novas geometrias devem entrar já obedecendo à interface padronizada da Fase 3.

### Prioridade sugerida
1. seções mais comuns e úteis didaticamente;
2. seções ainda representáveis por composição simples;
3. só depois seções mais exóticas.

### Regra
Nenhuma nova geometria deve ser adicionada “isoladamente”, sem já devolver:
- `AT`
- `YN`
- `IT`
- `c_sup`
- `c_inf`
- `b(y)`
- `Q(y)`

---

## Fase 8 — Polimento e confiabilidade

### Tarefas
- revisar mensagens ao usuário;
- melhorar validações;
- revisar menus;
- padronizar unidades exibidas;
- reduzir ambiguidade na interface;
- registrar limitações do modelo.

### Critério de saída
- app mais confiável e menos sujeito a erro de uso.

---

## Ordem final resumida

A ordem correta de desenvolvimento é:

1. baseline;
2. bugs confirmados;
3. revisão matemática das seções atuais;
4. padronização do motor geométrico;
5. tensões;
6. tensões combinadas;
7. linha elástica;
8. novas geometrias;
9. polimento.

---

## O que deve ser evitado

O Codex **não deve**:

- refazer o programa inteiro sem necessidade;
- substituir toda a arquitetura logo no início;
- expandir o escopo antes da correção do núcleo;
- adicionar geometrias antes da padronização;
- mexer em tudo ao mesmo tempo.

---

## Regra de execução por ciclo

Cada ciclo de trabalho com o Codex deve entregar:

1. funções alteradas;
2. motivo técnico da alteração;
3. patch proposto;
4. impacto esperado;
5. testes manuais sugeridos;
6. riscos de regressão.

Isso reduz a chance de o trabalho se perder.
