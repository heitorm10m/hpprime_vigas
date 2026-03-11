# Manifesto do Projeto — HP Prime VIGAS 01

## 1. Identificação

Projeto: **VIGAS 01**  
Plataforma: **HP Prime**  
Linguagem: **HP PPL**  
Autor original identificado no app: **Cássio S. Paiva**  
Versão observada no código: **0.5.1**

## 2. Natureza do projeto

O projeto é um aplicativo técnico para HP Prime voltado a **Resistência dos Materiais** e **Estática das Vigas**.

O programa não é apenas uma rotina isolada. Trata-se de um app com:

- interface própria;
- menus;
- desenho esquemático de seções;
- desenho da viga e carregamentos;
- rotinas de cálculo geométrico;
- rotinas de cálculo estático;
- gráficos de esforço cortante e momento fletor.

## 3. Objetivo atual do projeto

O objetivo não é reescrever o programa do zero.

O objetivo é:

1. **auditar o código existente**;
2. **corrigir erros matemáticos e lógicos**;
3. **preservar a estrutura útil já implementada**;
4. **completar as funcionalidades prometidas mas não concluídas**;
5. **preparar a base para inclusão futura de novas geometrias**.

## 4. Funcionalidades já existentes

O código atual já implementa, com diferentes níveis de maturidade:

### 4.1 Propriedades geométricas de seções

Há suporte, ao menos em parte, para seções como:

- I
- C
- H
- U
- T
- Π
- retangular maciça
- retangular vazada
- outras variantes desenhadas por caracteres no menu

As rotinas geométricas calculam grandezas como:

- área total;
- áreas parciais;
- posição do eixo neutro;
- momento de inércia;
- momento estático \(Q\).

### 4.2 Estática de vigas

O código já possui rotinas para:

- definição do comprimento da viga;
- definição de apoios;
- inserção de cargas pontuais;
- inserção de momentos concentrados;
- inserção de cargas distribuídas;
- cálculo de reações de apoio;
- montagem de vetor associado ao cortante;
- montagem de vetor associado ao momento;
- geração de gráfico de esforço cortante;
- geração de gráfico de momento fletor.

## 5. Funcionalidades ainda não concluídas

O código e o menu indicam intenção clara de incluir:

- cálculo das tensões;
- exibição de tensões combinadas;
- linha elástica.

Essas partes aparecem no menu, mas estão incompletas ou ausentes na implementação.

## 6. Visão de produto final desejado

A versão final desejada deve transformar o aplicativo em uma ferramenta completa, porém ainda compatível com as limitações da HP Prime.

### 6.1 Escopo mínimo desejado para a versão final

A versão final deve ser capaz de:

1. calcular propriedades geométricas das seções suportadas;
2. resolver vigas isostáticas cobertas pelo escopo atual;
3. gerar diagramas de cortante e momento;
4. calcular tensões normais por flexão;
5. calcular tensões de cisalhamento transversal;
6. calcular tensões em função da altura \(y\) da seção;
7. mostrar tensões máximas e tensões em ponto escolhido;
8. calcular e mostrar a linha elástica;
9. manter interface compreensível dentro do ambiente da HP Prime.

### 6.2 Escopo físico recomendado

Deve-se manter, ao menos inicialmente, a hipótese clássica de teoria de vigas:

- material homogêneo;
- comportamento linear elástico;
- pequenas deformações;
- flexão em um plano;
- seção constante ao longo do comprimento;
- módulo de elasticidade constante;
- modelo clássico de cisalhamento via \(VQ/Ib\).

## 7. Filosofia de desenvolvimento

O projeto deve seguir estas regras:

### 7.1 Preservação
Sempre preservar o que já funciona, salvo quando houver erro confirmado.

### 7.2 Correção antes de expansão
Nenhuma nova funcionalidade deve ser adicionada antes da correção do núcleo atual.

### 7.3 Clareza matemática
Toda implementação nova deve ter fórmula explícita e verificável.

### 7.4 Padronização
Toda geometria deve retornar a mesma estrutura de propriedades:
- \(A\)
- \(Y_N\)
- \(I\)
- \(c_{sup}\)
- \(c_{inf}\)
- função \(b(y)\)
- função \(Q(y)\)

### 7.5 Crescimento controlado
Novas geometrias só devem ser adicionadas depois que o motor geométrico estiver unificado.

## 8. Entendimento correto do requisito de tensões

Quando se diz “tensão e cisalhamento em qualquer ponto”, a interpretação adotada neste projeto é:

- **não** se trata de um campo bidimensional completo em toda a seção;
- trata-se de obter a distribuição **em função da altura \(y\)** da seção, para uma posição \(x\) da viga.

Isto é, o objetivo é calcular:

\[
\sigma(x,y) = -\frac{M(x)}{I}\,(y - Y_N)
\]

e

\[
\tau(x,y) = \frac{V(x)\,Q(y)}{I\,b(y)}
\]

dentro das hipóteses da teoria clássica de vigas.

## 9. Meta de engenharia do projeto

A meta do projeto é transformar o código atual em um aplicativo tecnicamente confiável para uso didático e de apoio em problemas clássicos de vigas na HP Prime, sem inflar o escopo para além do que a calculadora consegue sustentar com clareza e robustez.
