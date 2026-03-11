# Estado Atual e Bugs Confirmados — HP Prime VIGAS 01

## 1. Estado geral do código

O arquivo extraído `vigas01_source.txt` mostra que o aplicativo já possui uma base funcional relevante. O projeto está além de um protótipo simples, pois contém:

- interface com menus;
- rotinas de desenho de seções;
- rotinas de desenho da viga;
- cadastro de cargas e apoios;
- cálculo de reações;
- construção de dados para cortante;
- construção de dados para momento fletor;
- gráficos.

No entanto, a arquitetura é fortemente monolítica, com muitas variáveis globais e bastante repetição de lógica, o que aumenta o risco de inconsistência.

## 2. Conclusão geral da auditoria

O projeto **não deve ser descartado**.  
O projeto **deve ser saneado e continuado**.

A prioridade técnica correta é:

1. corrigir bugs confirmados;
2. validar fórmulas das seções já existentes;
3. padronizar a saída do motor geométrico;
4. implementar tensões;
5. implementar linha elástica;
6. só depois expandir com novas geometrias.

---

## 3. Bugs e problemas confirmados

### 3.1 Bug confirmado na seção U

Na rotina `CALCULA_VIGA_U`, a expressão do eixo neutro foi escrita com área incorreta.

Trecho observado:

```text
YN:=((Y1*A2)+(Y2*A2)+(Y3*A3))/AT;
```

Isso é inconsistente. O primeiro termo deve usar `A1`, não `A2`.

Forma correta esperada:

```text
YN:=((Y1*A1)+(Y2*A2)+(Y3*A3))/AT;
```

#### Impacto

Esse erro contamina:

- eixo neutro;
- distância ao eixo neutro;
- momento de inércia por teorema dos eixos paralelos;
- momento estático associado à seção U.

#### Prioridade

Crítica. Corrigir imediatamente.

#### Status

Corrigido na cópia de trabalho `novo/vigas01_source.txt`.

### 3.2 Bug confirmado na montagem do vetor com reações

Na rotina `FAZ_VETOR2`, no caso de viga biapoiada, as reações são atribuídas diretamente ao vetor, em vez de somadas a ele.

Trecho observado:

```text
V2(CONT):= M1(2,1);
...
V2(CONT):= M1(2,2);
```

Isso pode apagar cargas previamente existentes na mesma coordenada.

Forma correta esperada:

```text
V2(CONT):=V2(CONT)+M1(2,1);
...
V2(CONT):=V2(CONT)+M1(2,2);
```

#### Impacto

Se houver coincidência entre posição de apoio e posição de outra ação cadastrada, o vetor final pode ficar errado.

#### Prioridade

Crítica. Corrigir imediatamente.

#### Status

Corrigido na cópia de trabalho `novo/vigas01_source.txt`.

### 3.3 Bug confirmado de variável errada em validação de apoios

Na rotina `FAZ_VIGA`, existe um trecho em que, ao validar o primeiro apoio, a variável zerada é `M1(1,1)` em vez de `MATRIZ(1,1)`.

Isso indica erro de edição ou cópia.

#### Impacto

Pode gerar comportamento incorreto no cadastro dos apoios ou inconsistência entre a entrada do usuário e a matriz interna.

#### Prioridade

Alta. Corrigir logo após os bugs críticos.

#### Status

Corrigido na cópia de trabalho `novo/vigas01_source.txt`.

### 3.4 Trechos explicitamente marcados pelo autor como duvidosos

Existem comentários do tipo “DAR UMA OLHADA” nas rotinas associadas aos momentos equivalentes de cargas distribuídas triangulares.

Isso é um indício de que o próprio autor não considerava essa parte validada.

#### Impacto

Possível erro no braço do centroide e, portanto, no cálculo do momento resultante de certas cargas distribuídas.

#### Prioridade

Alta. Revalidar com base em estática clássica.

#### Status

Revisado na Fase 1. Os braços `2L/3` e `L/3` usados nos trechos marcados como
`DAR UMA OLHADA` estão coerentes com o centróide da parcela triangular do
carregamento distribuído linear. Nesta etapa, o código foi mantido sem alteração
nesses pontos até que se faça uma validação funcional mais ampla na calculadora.

## 4. Funcionalidades prometidas no menu mas incompletas

### 4.1 Cálculo das tensões

A opção aparece no menu, mas o código indica apenas mensagem placeholder do tipo “Pronto na versão 1.0.1”.

#### Estado

Não implementado de fato.

### 4.2 Tensões combinadas

Também aparece no menu, mas está apenas como promessa futura.

#### Estado

Não implementado de fato.

### 4.3 Linha elástica

A opção existe no menu, mas não está integrada de modo funcional no fluxo principal.

#### Estado

Ausente ou incompleta.

## 5. Limitações estruturais do código atual

### 5.1 Acoplamento fraco entre geometria e esforços

O programa calcula propriedades da seção e, em outra parte, calcula esforços na viga. Porém não existe ainda uma ponte robusta entre esses módulos para pós-processamento de tensões e deflexão.

#### Consequência

As grandezas geométricas não estão organizadas de forma padronizada para uso posterior.

### 5.2 Falta de padronização entre seções

Cada geometria parece ter sido implementada com lógica própria, sem uma interface comum. Isso dificulta:

- revisão matemática;
- adição de novas geometrias;
- cálculo genérico de `Q(y)` e `b(y)`;
- pós-processamento uniforme.

### 5.3 Dependência excessiva de variáveis globais

O código faz uso intensivo de estado global. Isso torna mais difícil:

- depuração;
- manutenção;
- rastreamento de efeitos colaterais;
- expansão segura.

## 6. Hipóteses técnicas recomendadas para a continuação

Para evitar crescimento descontrolado, recomenda-se que a continuação do projeto mantenha, por enquanto, estas hipóteses:

- vigas em um plano;
- material homogêneo e linear elástico;
- pequenas deformações;
- seção constante ao longo do comprimento;
- módulo de elasticidade constante;
- cisalhamento tratado por teoria clássica de vigas:

\[
\tau(x,y)=\frac{V(x)Q(y)}{I\,b(y)}
\]

## 7. Diagnóstico estratégico

O principal problema do projeto não é falta de funcionalidade, mas falta de consolidação.

Há base suficiente para concluir o app, desde que se faça:

- saneamento do núcleo;
- padronização do motor geométrico;
- integração entre propriedades da seção e resposta estrutural.

## 8. Regra de trabalho para o Codex

O Codex deve seguir esta ordem:

- corrigir os bugs confirmados sem alterar desnecessariamente a estrutura;
- documentar cada correção;
- revisar e validar as fórmulas das seções existentes;
- criar uma interface padronizada para as propriedades geométricas;
- implementar tensões;
- implementar linha elástica;
- somente então incluir novas geometrias.

Qualquer tentativa de “refazer tudo” ou “modernizar tudo de uma vez” deve ser evitada, pois aumenta o risco de regressão e perda da lógica já funcional.

## 9. Fechamento provisório da Fase 1

Após a correção dos três bugs confirmados e a revisão complementar das rotinas
geométricas e dos vetores, não foi identificado outro erro confirmado com o
mesmo nível de evidência.

Observações desta revisão:

- os pontos marcados como `DAR UMA OLHADA` nas cargas triangulares foram
  reavaliados e os braços `2L/3` e `L/3` estão coerentes com o centroide da
  parcela triangular;
- o reaproveitamento da rotina `CALCULA_VIGA_EM_T` pela seção `⊥` foi mantido,
  pois a rotina funciona como cálculo genérico para duas áreas empilhadas e não
  há, por ora, evidência suficiente de bug matemático;
- a próxima etapa recomendada continua sendo a revisão matemática das geometrias
  já existentes antes da implementação de tensões.
