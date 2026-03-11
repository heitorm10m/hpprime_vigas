# Especificação Técnica — HP Prime VIGAS 01

## 1. Objetivo desta especificação

Definir de forma clara como o aplicativo **VIGAS 01** deve evoluir do estado atual para uma versão tecnicamente consistente, mantendo compatibilidade com a HP Prime e minimizando regressões.

Esta especificação não exige reescrita completa. Ela define:

- o que preservar;
- o que corrigir;
- o que padronizar;
- o que implementar;
- em que ordem fazer isso.

---

## 2. Hipóteses físicas e matemáticas adotadas

A continuação do projeto deve permanecer, inicialmente, no escopo clássico da teoria de vigas.

### 2.1 Hipóteses estruturais
- viga reta;
- flexão em um plano;
- pequenas deformações;
- material homogêneo;
- material linear elástico;
- seção constante ao longo do comprimento;
- módulo de elasticidade constante;
- ausência, por enquanto, de plasticidade;
- ausência, por enquanto, de torção;
- ausência, por enquanto, de flexão composta oblíqua.

### 2.2 Grandezas principais
Para uma posição \(x\) ao longo da viga:

- esforço cortante: \(V(x)\)
- momento fletor: \(M(x)\)

Para uma posição \(y\) na altura da seção:

- tensão normal por flexão:
  \[
  \sigma(x,y)=-\frac{M(x)}{I}(y-Y_N)
  \]

- tensão de cisalhamento transversal:
  \[
  \tau(x,y)=\frac{V(x)Q(y)}{Ib(y)}
  \]

---

## 3. Arquitetura lógica desejada

O programa deve passar a ser entendido como três blocos principais:

### 3.1 Bloco A — Geometria da seção
Responsável por:
- entrada da geometria;
- cálculo de \(A\), \(Y_N\), \(I\);
- disponibilização de \(b(y)\) e \(Q(y)\);
- desenho da seção.

### 3.2 Bloco B — Estática da viga
Responsável por:
- cadastro da viga;
- cadastro de apoios;
- cadastro de cargas;
- cálculo de reações;
- cálculo de \(V(x)\);
- cálculo de \(M(x)\);
- desenho e gráficos.

### 3.3 Bloco C — Pós-processamento
Responsável por:
- tensões máximas;
- tensões em função de \(y\);
- tensões em ponto escolhido;
- tensões combinadas;
- linha elástica.

---

## 4. Interface mínima que cada seção deve fornecer

Toda geometria, independentemente do tipo, deve gerar internamente uma estrutura lógica equivalente às seguintes propriedades:

- `AT` — área total;
- `YN` — coordenada da linha neutra;
- `IT` — momento de inércia em relação ao eixo de flexão;
- `y_min` — menor coordenada vertical da seção;
- `y_max` — maior coordenada vertical da seção;
- `c_sup = y_max - YN`
- `c_inf = YN - y_min`

Além disso, a seção deve disponibilizar dois mecanismos:

### 4.1 Função de largura local
\[
b(y)
\]
retorna a largura efetiva da seção na cota \(y\).

### 4.2 Função de primeiro momento de área
\[
Q(y)
\]
retorna o primeiro momento de área relevante para o cálculo do cisalhamento naquela cota.

---

## 5. Estratégia recomendada para representar geometrias

### 5.1 Estratégia preferencial
Representar cada seção como composição de primitivas simples, preferencialmente retângulos.

Cada primitiva deve ter:
- base;
- altura;
- posição do centróide;
- limites em \(y\).

### 5.2 Cálculos globais
Para uma seção composta por \(n\) componentes:

\[
A=\sum_{i=1}^{n} A_i
\]

\[
Y_N=\frac{\sum_{i=1}^{n} A_i y_i}{\sum_{i=1}^{n} A_i}
\]

\[
I=\sum_{i=1}^{n}\left(I_{c,i}+A_i d_i^2\right)
\]

com:
\[
d_i = y_i - Y_N
\]

Essa abordagem é preferível à proliferação de fórmulas isoladas difíceis de manter.

---

## 6. Definição de \(b(y)\)

A função \(b(y)\) deve retornar a largura material da seção naquela altura.

### 6.1 Exemplo para retângulo simples
Se a seção é um retângulo maciço de base \(b\) e altura \(h\), então:

\[
b(y)=b
\]

para \(y\) dentro da seção.

### 6.2 Seções compostas
Em seções compostas por retângulos, \(b(y)\) deve ser calculada somando as larguras dos componentes que interceptam a horizontal na cota \(y\).

Isso permite tratar:
- I;
- T;
- U;
- H;
- retangular vazada;
- várias outras geometrias compostas.

---

## 7. Definição de \(Q(y)\)

O primeiro momento de área deve ser calculado em relação à linha neutra.

Uma formulação prática é:

\[
Q(y)=\int_{A^\*}(\eta-Y_N)\,dA
\]

onde \(A^\*\) é a parte da seção acima da linha horizontal que passa por \(y\), ou uma convenção equivalente, desde que seja usada de forma consistente.

### 7.1 Implementação recomendada
Para seções compostas por retângulos, calcular \(Q(y)\) por soma de contribuições parciais de cada componente acima da cota de corte.

Essa abordagem é mais robusta e geral do que fórmulas específicas espalhadas.

---

## 8. Cálculo das tensões

## 8.1 Tensão normal de flexão

Para um ponto na altura \(y\), em uma seção localizada em \(x\):

\[
\sigma(x,y)=-\frac{M(x)}{IT}(y-YN)
\]

### Saídas mínimas desejadas
- \(\sigma_{sup}\)
- \(\sigma_{inf}\)
- \(\sigma(x,y)\) em ponto escolhido

---

## 8.2 Tensão de cisalhamento transversal

Para um ponto na altura \(y\):

\[
\tau(x,y)=\frac{V(x)\,Q(y)}{IT\,b(y)}
\]

### Saídas mínimas desejadas
- \(\tau_{\max}\) estimada pela própria seção
- \(\tau(x,y)\) em ponto escolhido

### Observação importante
O projeto deve deixar explícito que isso é a formulação clássica de teoria de vigas, não um campo 2D completo de elasticidade.

---

## 9. Tensões combinadas

Uma vez obtidas \(\sigma\) e \(\tau\), o programa pode calcular:

### 9.1 Tensão equivalente de von Mises
\[
\sigma_{vm}=\sqrt{\sigma^2+3\tau^2}
\]

### 9.2 Tensões principais
\[
\sigma_{1,2}=\frac{\sigma}{2}\pm\sqrt{\left(\frac{\sigma}{2}\right)^2+\tau^2}
\]

Essas saídas são suficientes para a funcionalidade “tensões combinadas”.

---

## 10. Linha elástica

O cálculo da linha elástica deve partir da equação:

\[
EI\,v''(x)=M(x)
\]

onde:
- \(E\) é o módulo de elasticidade;
- \(I\) é o momento de inércia da seção;
- \(v(x)\) é a deflexão transversal.

### 10.1 Grandezas de saída
- inclinação \(\theta(x)=v'(x)\)
- deflexão \(v(x)\)

### 10.2 Escopo inicial
Implementar primeiro para:
- viga biapoiada;
- viga com engaste;
- \(E\) constante;
- \(I\) constante.

### 10.3 Estratégia numérica/simbólica
Como o programa já trabalha com montagem por trechos, a linha elástica pode ser obtida integrando numericamente ou analiticamente os trechos de \(M(x)\), respeitando as condições de contorno.

---

## 11. Requisitos de interface com o usuário

## 11.1 Para tensões
O usuário deve conseguir informar:
- a posição \(x\) na viga;
- a posição \(y\) na seção.

O programa deve retornar:
- \(V(x)\)
- \(M(x)\)
- \(\sigma(x,y)\)
- \(\tau(x,y)\)
- opcionalmente \(\sigma_{vm}(x,y)\)

## 11.2 Para tensões máximas
O programa deve conseguir mostrar:
- maior tensão normal de tração;
- maior tensão normal de compressão;
- maior cisalhamento segundo o modelo adotado.

## 11.3 Para linha elástica
O programa deve permitir:
- calcular a flecha em um ponto;
- mostrar a flecha máxima;
- idealmente desenhar uma curva simplificada.

---

## 12. Regras de validação geométrica

Toda entrada geométrica deve ser validada antes do cálculo.

### 12.1 Regras mínimas
- dimensões > 0;
- espessuras > 0;
- larguras internas menores que larguras externas;
- alturas internas menores que alturas externas;
- componentes não podem gerar área negativa;
- geometrias vazadas não podem colapsar.

### 12.2 Em caso de erro
O programa deve:
- rejeitar o cálculo;
- mostrar mensagem clara;
- não preservar resultado antigo como se fosse novo.

---

## 13. Requisitos de manutenção

O Codex não deve:
- refazer toda a interface desnecessariamente;
- apagar lógica útil;
- “modernizar” sem necessidade;
- adicionar nova geometria sem que ela já forneça `AT`, `YN`, `IT`, `b(y)` e `Q(y)`.

Toda alteração deve indicar:
- função alterada;
- motivo;
- impacto;
- risco de regressão.

---

## 14. Critérios de aceitação

A evolução será considerada adequada se:

1. os bugs confirmados forem eliminados;
2. as seções atuais forem recalculadas corretamente;
3. o app continuar gerando reações, cortante e momento;
4. o menu de tensões passar a funcionar;
5. o menu de tensões combinadas passar a funcionar;
6. a linha elástica for implementada ao menos para os casos básicos;
7. a inclusão futura de novas geometrias ficar facilitada por uma interface comum.

---

## 15. Decisão estratégica final

A continuação correta do projeto não é “adicionar funções rapidamente”, mas construir uma base mínima unificada capaz de sustentar:

- geometrias atuais corretas;
- tensões por flexão;
- tensões de cisalhamento;
- consulta em função da altura \(y\);
- linha elástica;
- futuras geometrias sem crescimento caótico do código.
