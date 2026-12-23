# (RASCUNHO MUITO PRELIMINAR)

# Título: Desvendando Entity Component Systems em Motores de Jogos: Uma Abordagem Prática às Mecânicas Centrais

João Henrique Schmidt de Carvalho - 119050097

Orientador: Geraldo Xexeo

Cidade: Rio de Janeiro

Universidade: Universidade Federal do Rio de Janeiro

## Resumo

Este trabalho explora a integração do padrão Entity Component System (ECS) e de _scripting_ no desenvolvimento de motores de jogos, com foco na função de na melhoria de desempenho, manutenibilidade, modularidade e complexidade de código. O ECS oferece uma abordagem orientada a dados para gerenciar entidades e comportamentos de jogos, tratando desafios relacionados à localidade de memória, ao custo do polimorfismo e ao paralelismo. O _scripting_ possibilita a interação dinâmica e estática com o motor, utilizando as linguagens Lua e C++, respectivamente, oferecendo maior acessibilidade quando o ECS é desnecessário. Este estudo analisa o impacto do ECS em funcionalidades essenciais, como renderização gráfica e simulação física. As principais contribuições incluem _benchmarks_ de desempenho, análises arquiteturais e diretrizes práticas para integrar ECS e _scripting_ a motores de jogos, com implicações que se estendem a softwares de simulação e a outras aplicações críticas em desempenho.

## Abstract

This work explores the integration of Entity Component System (ECS) and scripting into game engine development, with a focus on their roles in enhancing performance, maintainability, modularity and coding complexity. ECS provides a data-driven approach to managing game entities and behaviors, addressing challenges related to memory locality, polymorphism overhead, and parallelism. Scripting facilitates both dynamic and static interaction with the engine, through Lua and C++ respectively, allowing greater accessibility when the ECS is unnecessary. This study analyzes the impact of ECS on core functionalities like graphics rendering and physics simulation. Key contributions include performance benchmarks, architectural insights, and practical guidelines for integrating ECS and scripting into game engines, with implications extending to simulation software and other performance-critical applications.

## 1. Introdução

<!-- Apresentação do problema/Contexto -->

A criação de motores de jogos é uma tarefa complexa que envolve a integração de múltiplos sistemas, incluindo gráficos, física, tratamento de entrada, som, eventos e câmera, para citar apenas alguns. Uma das principais escolhas de projeto arquitetural da maioria dos motores de jogos modernos é a adoção do @gls:ecs, que isola cada uma dessas tarefas em "[Sistemas](#gls:system)". Eles têm acesso a todos os dados de tempo de execução do jogo.

O ECS é uma arquitetura orientada a dados, que desprioriza os métodos de objetos e, em vez disso, separa seus dados em [componentes](#gls:component) do motor sempre que possível. Junto ao ECS, o @gls:scripting desempenha um papel quando esses componentes não podem ser separados, e também possibilita a interação dinâmica com linguagens interpretadas, como Python e Lua, entre outras. Tanto o ECS quanto o _scripting_ permitem escolhas de design de jogo mais convencionais e mais de nicho, respectivamente, o que é essencial para lidar com jogos modernos.

<!-- Objetivo -->

Este Trabalho de Conclusão de Curso (TCC) foca em como esses sistemas são construídos e em sua relação com outros componentes do motor, principalmente gráficos e física. O objetivo é projetar e implementar esses sistemas dentro de um motor de jogos, fornecendo uma comparação com a @gls:oop quanto ao seu impacto na manutenibilidade e, em seguida, no desempenho. Além disso, este trabalho explorará como o ECS e o _scripting_ podem potencialmente influenciar outros sistemas centrais, demonstrando sua importância na arquitetura geral dos motores de jogos.

<!-- Justificativa -->

A relevância desta pesquisa reside na crescente necessidade de motores de jogos modulares e eficientes. O ECS tornou-se um padrão amplamente adotado na indústria devido à sua capacidade de lidar com projetos de grande escala ao desacoplar dados da lógica, separando as entidades e componentes dos sistemas <cite>\[[2]\][2]</cite><cite>\[[9]\][9]</cite>.

O _scripting_, por sua vez, permite que os desenvolvedores de jogos ainda usem POO quando necessário e que alterem rapidamente a jogabilidade sem tocar no código do motor, com a vantagem adicional, caso a linguagem de _script_ seja interpretada, de não precisar ser compilada. Por consequência, também facilita a aplicação de modificações por desenvolvedores que não fazem parte do núcleo do projeto. Entender como o _scripting_ interage com a API do ECS pode fornecer percepções valiosas para melhorar o desempenho do motor, pois os desenvolvedores podem decidir quando incluir código de _script_ no código do motor.

Ao mesmo tempo, mesmo quando não se utiliza tal arquitetura, pode ser útil saber o porquê. Por exemplo, os programadores do Godot decidiram que a manutenibilidade adicional gerava mais desvantagens do que o ganho de desempenho compensava <cite>\[[7]\][7]</cite>. Portanto, trata-se de uma decisão que deve ser tomada conhecendo-se seus custos e benefícios.

<!-- Objetivo 2 -->

Ao final deste projeto, espera-se que um sistema funcional de ECS e de _scripting_ tenha sido contribuído para a Pain-Engine, um motor de jogos desenvolvido pelo autor como passatempo, e que seja documentado como esses sistemas melhoram ou desafiam as arquiteturas existentes e o trabalho dos desenvolvedores. Este TCC servirá como um guia prático para desenvolvedores que desejam integrar ECS e _scripting_ em seus próprios projetos, oferecendo percepções sobre as escolhas de projeto, os custos e benefícios e os desafios associados a essas decisões centrais.

Primeiro, é importante abordar as referências e outras ferramentas essenciais utilizadas na construção do ECS para um motor de jogos ou para outros grandes projetos baseados em C em geral.

Em seguida, a arquitetura central do ECS será pesquisada e definida, e será identificada a forma como [entidades](#gls:entity), componentes e sistemas interagem dentro do motor. Isso inclui o projeto das estruturas de dados e do leiaute de memória.

Depois disso, duas subarquiteturas principais serão brevemente discutidas.

A seguir, será apresentada uma implementação do ECS, do [Registro](#gls:registry) e da Cena; esta última atuará como uma espécie de API para manipular estruturas de dados complexas.

Por fim, _benchmarks_ e testes de desempenho serão conduzidos para avaliar a eficiência e a escalabilidade do ECS ao lidar com cenas grandes, e serão mostrados alguns exemplos de sua interação com outros sistemas do motor.

## 2. Trabalhos Relacionados

Computer Systems: A Programmer’s Perspective, de Randal Bryant, é às vezes chamado de "O Livro da Ciência da Computação" por alguns colegas do autor. Essa referência é fundamental para compreender os aspectos de mais baixo nível, em _assembly_, da programação, que são críticos na construção de software limpo e de alto desempenho. Ela aborda tópicos como gerenciamento de memória, arquitetura de CPU, instruções, comportamentos inesperados e execução eficiente de código, todos relevantes para otimizar consultas dentro de sistemas ECS e de suas estruturas de dados <cite>\[[1]\][1]</cite>.

A exploração detalhada de como as instruções são decididas pelo compilador fundamenta decisões informadas no gerenciamento de recursos do motor, garantindo que ele permaneça eficiente e escalável. Esse livro foi especialmente útil para enfrentar desafios relacionados a problemas de segurança, pois fornece uma visão sobre quais são esses problemas.

Outro aspecto desse livro é que ele aborda alguns comportamentos pouco intuitivos e invisíveis da linguagem de programação C que podem levar a _bugs_, mesmo para programadores avançados. Com isso, ele justifica algumas das escolhas de projeto adotadas no motor de jogos desenvolvido neste trabalho.

Outra referência é o código-fonte do EnTT, de skypjack. O EnTT é uma biblioteca C++ consolidada e altamente eficiente para a implementação de um Entity Component System (ECS) do tipo [Sparse-Set](#gls:sparseset). O EnTT foi escolhido como referência porque oferece uma arquitetura de ECS já exaustivamente testada e amplamente adotada tanto no desenvolvimento de jogos amador quanto no profissional, como em Minecraft, Crimson Rush e nos SDKs do ArcGIS Runtime, entre outros <cite>\[[2]\][2]</cite>. Ele também foi escolhido por causa do excelente blog de seu autor, chamado "ECS back and forth" <cite>\[[8]\][8]</cite>, que detalha quais problemas os motores normalmente tentam resolver. Estudar o código-fonte do EnTT revelará algumas formas interessantes de criar funções para lidar com entidades e componentes.

Seu uso de técnicas modernas de C++, como a metaprogramação com _templates_, servirá como um guia valioso para implementar estratégias semelhantes no sistema de Registro deste trabalho. A biblioteca também foi feita com a intenção de ser muito simples de usar e de modificar, se necessário.

O ECST é uma biblioteca experimental de ECS multithread e em tempo de compilação. Ela foi desenvolvida como projeto de graduação em Ciência da Computação <cite>\[[14]\][14]</cite>. O ECST foi escolhido como referência por sua abordagem interessante de projetos em tempo de compilação e multithread. A biblioteca foi feita em C++14, mas, ao estudar o código-fonte do ECST, é possível adquirir conhecimento para projetar um ECS que aproveite arquiteturas modernas de C++20 <cite>\[[3]\][3]</cite>.

Por último, e talvez a mais próxima do presente trabalho, está a biblioteca de ECS Flecs, de Sander Mertens, que também é exaustivamente testada em diversos projetos como Tempest Rising, Territory Control 2 e Resistance is Brutal, entre outros <cite>\[[9]\][9]</cite>. Ela também é complementada pela excelente série de artigos "Building an ECS". Nela, o autor revela quais projetos e princípios foram escolhidos durante a criação do Flecs <cite>\[[10]\][10]</cite>, especialmente a principal arquitetura de "[Arquétipos](#gls:archetype)", que difere do Sparse-Set do EnTT.

<!-- Descrição:
Descrição do problema: Laços Centrados em Objetos
Descrição do problema: 3 problemas da flexibilidade da POO
O remédio: Aprimorando os Laços Centrados em Sistemas
Qual é a solução mais comum (feito)
Qual é o problema da solução comum (feito)
Explicando a solução ECS
O que são os Componentes, as Entidades e os Sistemas
O que é o Registro
O que são os arquétipos
Como funciona o Scripting?
-->

## 3. Descrição do problema

## 3.1 Descrição do problema: Laços Centrados em Objetos

Não há como contornar este assunto a não ser descrevendo exatamente o que está sendo construído aqui. Como qualquer trabalho, seu propósito é resolver problemas, ou ao menos resolvê-los de uma forma marginalmente melhor do que outras soluções existentes. Para ser mais preciso, há 2 problemas que um ECS pretende resolver para motores de jogos:

Quanto ao primeiro problema, suponha que um desenvolvedor esteja criando seu jogo e que ele precise atualizar milhões de objetos. Alguns deles são bastante diferentes entre si, de modo que possuem estruturas de dados diferentes.

Por exemplo, ele pode ter objetos como luzes, malhas, áudios, _sprites_, transformações etc.

<!-- NOTA: isto é pseudocódigo, "c" está aqui porque eu gosto do destaque de sintaxe-->

```pseudocode
CLASS Mesh EXTENDS Node
CLASS Light EXTENDS Node
CLASS Audio EXTENDS Node
CLASS Sprite EXTENDS Node
CLASS Transform EXTENDS Node
```

_Figura 1: Exemplos de diferentes objetos incluídos em um jogo_

O objeto pode ser uma combinação daqueles mostrados na Figura 1. A Figura 2 mostra exemplos dessas combinações.

```pseudocode
CLASS MeshWithAudio EXTENDS Node
  Mesh mesh
  Autio audio

CLASS LightWithAudio EXTENDS Node
  Light mesh
  Autio audio

CLASS LightMeshWithAudio EXTENDS Node
  Light light
  Mesh mesh
  Autio audio

CLASS CollisionWithMesh EXTENDS Node
  Collider collider
  Mesh mesh
// etc
```

_Figura 2: Exemplos de combinações de membros em um objeto_

Ou, se a linguagem suportar @gls:multinherit, o seguinte também é possível:

```pseudocode
CLASS MeshWithAudio EXTENDS Mesh, Audio
CLASS LightWithAudio EXTENDS Light, Audio
CLASS LightMeshWithAudio EXTENDS Light, Mesh, Audio
CLASS CollisionWithSprite EXTENDS Collider, Sprite
// etc...
```

_Figura 3: Combinações de membros usando herança múltipla_

De qualquer forma, a Figura 3 mostra a forma pela qual esses objetos primários podem ser disponibilizados aos desenvolvedores, para que possam ser usados em objetos reais, por exemplo:

```pseudocode
CLASS Enemy EXTENDS ColliderSpriteWithAudio
CLASS Player EXTENDS ColliderSpriteWithAudio
CLASS Firefly EXTENDS LightWithAudio
CLASS Lamp EXTENDS LightMeshAudioCollider
CLASS Wall EXTENDS CollisionWithSprite
```

_Figura 4: Objetos de jogo construídos a partir das classes combinadas_

Portanto, seria necessário definir $2^N$ classes diferentes, o que não é viável para valores maiores de $N$. Vale a pena examinar como o Godot, que é um motor exclusivamente POO, resolve esse problema em sua definição de `Node` em `scene/main/node.h` <cite>\[[11]\][11]</cite>:

<!-- 1. custo do polimorfismo, 2. localidade de memória, 3. paralelizabilidade-->

```cpp
class Node : public Object {
  struct Data {
    Node *parent = nullptr;
    Node *owner = nullptr;
    HashMap<StringName, Node *> children;
  };
  Data data;
};
```

_Figura 5: Definição simplificada da classe Node no Godot_

Agora, o problema é resolvido usando composição e árvores, sem usar herança múltipla. Da perspectiva do Godot, novos componentes podem ser colocados dentro do _hashmap_ de filhos e, desde que herdem de Node, o objeto pode ser tão complexo quanto necessário <cite>\[[7]\][7]</cite><cite>\[[11]\][11]</cite>.

```cpp
Node enemy = new Node();
enemy.data.children.insert({"Mesh", new Mesh{}}, {"Audio", new Audio});
```

_Figura 6: Compondo um objeto pela inserção de nós filhos no Godot_

Agora, se uma linguagem interpretada fosse adicionada, uma função como `insert_component` poderia ser exposta para adicionar novos componentes a objetos dentro do motor, sem necessidade de recompilar.

Com isso pronto, o desenvolvedor também precisa iterar por todos esses objetos e atualizar seus dados. Cada objeto terá ao menos algum tipo de ação no jogo, por exemplo, ser renderizado, colidir, processar eventos, mover-se, mudar de estado etc.

Essas abordagens diretas tendem a criar dois estilos de código específicos para cumprir essas tarefas: um estilo vertical, centrado em objetos (CO), que será explicado agora, e um estilo mais horizontal, que será explicado logo em seguida.

No estilo vertical, cada objeto é chamado e atualizado sequencialmente para realizar tarefas específicas:

```pseudocode
FOR EACH enemy IN Enemies
  enemy.move()
  enemy.checkCollisions()
  enemy.render()
  enemy.searchPlayer()
  // etc

FOR EACH player IN Players
  player.move()
  player.checkCollisions()
  player.render()
  // etc

FOR EACH lamp IN Lamps
  lamp.checkCollisions()
  lamp.render()
  // etc

FOR EACH firefly IN Fireflies
  firefly.move()
  firefly.render()
  // etc
```

_Figura 7: Laço centrado em objetos, em que cada objeto realiza todas as suas tarefas em sequência_

Surge um pequeno problema: neste exemplo, os inimigos executam primeiro, o que significa que podem se mover e colidir com o jogador antes que o jogador tenha se movido naquele quadro. Se o jogador fosse executado primeiro, ele poderia sair do caminho antes de ser atingido. O resultado do quadro, portanto, depende da ordem em que os laços são executados, e não das regras do jogo. Trata-se de uma condição de corrida, mesmo que o programa seja executado em uma única _thread_: não há execução concorrente, mas cada objeto lê um estado da cena que está apenas parcialmente atualizado, já que alguns objetos já se moveram no quadro atual e outros não.

Note, porém, que muitas dessas funções realizam a mesma tarefa para muitos objetos diferentes. Assim, na POO, o problema pode ser resolvido aproveitando-se de [interfaces](#gls:interface):

```pseudocode
INTERFACE i_move IMPLEMENTS move
INTERFACE i_render IMPLEMENTS render
INTERFACE i_collidable IMPLEMENTS checkCollisions

CLASS Enemy IMPLEMENTS i_move, i_collidable, i_render
CLASS Player IMPLEMENTS i_move, i_collidable, i_render
CLASS Lamp IMPLEMENTS i_collidable, i_render
CLASS Firefly IMPLEMENTS i_move, i_render

// ...mais tarde
movables.add(NEW Enemy(), NEW Player(), NEW Firefly())
renderables.add(NEW Enemy(), NEW Player(), NEW Lamp(), NEW Firefly())
collidable.add(NEW Enemy(), NEW Player(), NEW Lamp())

FOR EACH movable IN movables
  (i_move) movable.move()
FOR EACH renderable IN renderables
  (i_render) renderable.render()
FOR EACH collider IN collidable
  (i_collidable) collider.checkCollisions()
```

_Figura 8: Interfaces agrupando a mesma tarefa entre objetos diferentes_

Por que isso é necessário? Principalmente porque pode acontecer de uma operação precisar, conceitualmente, ocorrer para todos os objetos antes que outra operação comece. Agora os inimigos precisam fazer seus movimentos antes de verificar suas colisões, resolvendo aquele problema.

Este é o já mencionado estilo horizontal, chamado de laço centrado em sistemas (CS), mas isso ainda não é um ECS. Esse estilo específico, comum na POO, ainda possui 3 problemas de desempenho.

## 3.2 Descrição do problema: 3 problemas da flexibilidade da orientação a objetos

<!-- 1. custo do polimorfismo -->

O primeiro é o custo do polimorfismo. O polimorfismo dinâmico, nas implementações típicas de POO, normalmente utiliza um mecanismo de despacho indireto. Por quê? Porque sempre que um método de uma classe base é chamado ou uma interface é usada, a própria chamada envolve um passo indireto antes de se alcançar o código real, e esse redirecionamento cria o custo adicional. Seu custo geralmente depende da implementação; o C++ costuma fazer isso com o uso de vTables (@fig:vtable), que são tabelas indexadas muito simples que ligam funções virtuais a funções reais.
Mas qual é o custo? Em tempo de execução, o programa precisa verificar dentro da vTable qual é a ligação correta entre a função virtual e a função real antes de realizar a chamada. Esse passo extra é o que torna o programa mais lento <cite>\[[6]\][6]</cite>.

![Figure1](images/vtable.png){#fig:vtable}

_Figura 9: Exemplo de vTable armazenando a ligação entre duas classes derivadas_

Isso é projetado assim de propósito. Por exemplo, tanto inimigos quanto vaga-lumes implementam uma função de movimento, mas a função do vaga-lume não é necessariamente a mesma do inimigo, já que moscas costumam se mover em 3 eixos, incluindo para cima e para baixo. As interfaces, portanto, também permitem que os corpos das funções sejam modificados por classe, ao custo de um pouco de memória e de CPU.

<!-- 2. Localidade de memória -->

O segundo problema é a localidade de memória. No caso do ECS, os dados serão sempre armazenados em uma estrutura de dados à escolha do desenvolvedor, como um vetor ou um mapa. Como todos os dados podem ser armazenados em um único repositório, eles podem muito bem ser armazenados em uma seção contígua de memória.

No entanto, ao iterar na POO, o laço percorre primeiro os dados do objeto inteiro antes de ir para o próximo objeto. Se tal objeto tiver membros diferentes que não estão sendo usados na função, as instruções terão de pulá-los.

É possível ver claramente o custo com um teste simples. Por exemplo, pode-se escrever um pequeno laço para somar todos os elementos de uma matriz _A_ <cite>\[[15]\][15]</cite>:

```pseudocode
result = 0
A = Matrix(20000,20000)

FOR EACH i from 0 to A.rows - 1:
  FOR EACH j FROM 0 TO A.cols - 1:
    ADD A[i][j] TO result
```

_Figura 10: Soma, linha a linha, de todos os elementos da matriz A_

O teste foi implementado em C e executado em um Intel i5-1135G7, com $A$ sendo uma matriz quadrada de tamanho $20000$. Seus eventos de _cache_ foram coletados com `perf stat`, como a média de 5 execuções. Como o `perf stat` mede o programa inteiro, essas contagens também incluem o laço sequencial que preenche a matriz antes da soma.

Quando implementado em C, esse código é executado em 1,78 segundo para uma matriz quadrada A de tamanho $20000$.

```pseudocode
result = 0
A = Matrix(20000,20000)

FOR EACH j FROM 0 TO A.cols - 1:
  FOR EACH i from 0 to A.rows - 1:
    ADD A[i][j] TO result
```

_Figura 11: Soma, coluna a coluna, de todos os elementos da matriz A_

Quando implementado em C, esse código é executado em 2,23 segundos para uma matriz quadrada A de tamanho $20000$, um aumento de 25%.

| Evento                  | Por linha   | Por coluna    |
| ----------------------- | ----------- | ------------- |
| `cache-references`      | 30.372.176  | 1.112.805.176 |
| `cache-misses`          | 8.309.155   | 145.684.680   |
| `L1-dcache-loads`       | 400.318.697 | 400.318.545   |
| `L1-dcache-load-misses` | 31.877.377  | 693.496.164   |
| `LLC-loads`             | 17.335      | 556.326.496   |
| `LLC-load-misses`       | 6.775       | 33.935.569    |

: Contadores do `perf stat` para os dois percursos da matriz $20000 \times 20000$

O que está acontecendo aqui? Na memória, os dados da matriz A são armazenados no seguinte leiaute:

```pseudocode
A[0][0], A[0][1], A[0][2], ..., A[0][N], A[1][0], ..., A[1][N], ..., A[N][N]
```

_Figura 12: Leiaute de memória da matriz A_

Quando a CPU lê a memória, ela geralmente não busca apenas o _float_ de 4 bytes que foi solicitado. Ela busca uma linha de _cache_, tipicamente algo em torno de 64 bytes nas CPUs modernas <cite>\[[15]\][15]</cite>. Assim, ao solicitar:

```pseudocode
A[0][0], A[0][1], A[0][2], A[0][3], A[0][4], A[0][5], A[0][6], A[0][7], A[0][8], ...
```

_Figura 13: Elementos consecutivos da matriz A lidos da mesma linha de cache_

A CPU pode obter o próximo número de sua própria _cache_ em vez de buscá-lo novamente.

Se isso não for feito, o laço essencialmente salta $20000$ inteiros a cada iteração, e isso aumenta as [falhas de cache](#gls:cachemiss) vistas com o comando perf. No fim, isso apenas mostra o que já se sabe: é melhor para a CPU que os laços operem sobre vetores contíguos na memória <cite>\[[15]\][15]</cite>.

Isso conclui as duas desvantagens de não usar um estilo ECS para lidar com objetos em uma simulação.

No entanto, há um terceiro problema, bastante indireto: a dificuldade de implementar paralelismo quando comparado ao ECS. Para ser mais preciso, o trabalho necessário para paralelizar sistemas ECS é menor do que nos casos de POO por causa das restrições que ele impõe.

Isso é discutido mais adiante na seção sobre sistemas, mas, como breve introdução: o principal problema da paralelização é encontrar unidades de processamento que não compartilhem dados, mas, como os dados em ECSs costumam ser iterados majoritariamente com o mesmo conjunto de componentes, há a garantia de que os dados dentro de um único sistema não têm relação entre si, o que permite concorrência com facilidade <cite>\[[8]\][8]</cite>.

<!-- possíveis comparações com cuda :
Programação de GPU vs ECS
Kernel vs	Sistema
Thread vs	Entidade / iteração da consulta
Memória global vs Armazenamento de componentes
Bloco de threads vs	Chunk / arquétipo
Grid vs	Consulta inteira
Despacho do kernel vs Execução do sistema
Argumentos do kernel vs	Consulta/recursos
Sincronização vs Ordenação/dependências dos sistemas
-->

## 4. ECS como solução

## 4.1 ECS como solução: Sistema

O laço CS em POO anterior também permite maior flexibilidade na realização das tarefas do motor. Por exemplo:

```pseudocode
CLASS Firefly IMPLEMENTS i_move, i_render
  FUNCTION move OVERRIDE
    // move o vaga-lume ...
  // ... resto da classe

CLASS Enemy IMPLEMENTS i_move, i_collidable, i_render
  FUNCTION move OVERRIDE
    // move o inimigo ...
  // ... resto da classe
```

_Figura 14: Implementações diferentes de movimento para cada objeto_

Essa é uma flexibilidade útil de se ter, mas também é provável que o desenvolvedor implemente alguns cálculos repetidos. Por exemplo, um vaga-lume muito simples poderia usar 5 membros:

```pseudocode
CLASS Firefly IMPLEMENTS i_move, i_render
  position = (0,0)
  velocity = (0,0)
  intensity = 1
  timer = 0.0

  FUNCTION move(dt) OVERRIDE
    timer -= dt

    // Escolhe direção aleatória
    IF directionTimer <= 0.0f THEN
      velocity.x = getRandomNum()
      velocity.y = getRandomNum()
      timer = getRandomNum()

    // Aplica a velocidade!
    position += velocity * dt

  FUNCTION render OVERRIDE
    // desenha a luz
  // ... resto da classe
```

_Figura 15: Vaga-lume simples com sua própria posição e velocidade_

Da mesma forma, um inimigo muito simples que apenas segue o jogador também precisaria aplicar posição e velocidade, junto com outros membros:

```pseudocode
CLASS Enemy IMPLEMENTS i_move, i_collidable, i_render
  position = (0,0)
  velocity = (0,0)
  collider = (1,1)
  speed = 1
  sprite = { TYPE::SQUARE, (1,1) }
  material = { "Texture.glsl", 0xFFFFFF }

  FUNCTION move(float dt) OVERRIDE
    direction = (0,0)

    // direção do jogador
    direction = pathToPlayer()
    velocity = direction * speed;

    // Aplica a velocidade!
    position += velocity * dt;

  FUNCTION checkCollisions OVERRIDE
    // colide com outros colisores
  FUNCTION render OVERRIDE
    // desenha o sprite e o material
  // ... resto da classe
```

_Figura 16: Inimigo simples que segue o jogador_

A existência de um laço CS já é conhecida. Como ambos usam a mesma fórmula de Euler, a própria fórmula pode ser movida para o laço CS:

```pseudocode
FUNCTION applyVelocity(positions, velocities, dt)
  FOR EACH (position, velocity) IN ZIP(positions, velocities)
    position += velocity * dt
```

_Figura 17: Sistema de movimento aplicando a fórmula de Euler a todas as posições_

Fazer isso significa que o motor está executando o comportamento separadamente dos dados, e isso está correto. Sistemas são apenas blocos de código que transformam dados; cada um deles é uma função que representa uma lógica específica, como aplicar velocidade.

No entanto, surge um novo problema: quando um sistema como `applyVelocity` é criado, os dados subjacentes ainda não estão organizados em variáveis convenientes como `positions` e `velocities`. Eles são, em vez disso, de posse de cada objeto como variáveis membro.

A solução é simplesmente separá-los, removendo a posse de seus respectivos objetos e, em vez disso, colocando-os em um bloco contíguo de memória. Por exemplo, com um vaga-lume e um inimigo:

```pseudocode
velocities = [(0,0), (0,0)]
positions = [(0,0), (0,0)]
```

_Figura 18: Velocidades e posições armazenadas fora de seus objetos_

O sistema agora tem tudo para funcionar, o que significa que pode ser chamado e, portanto, realizar suas tarefas. No entanto, a remoção da posse de ambos os objetos precisa ser rapidamente compensada:

```pseudocode
CLASS Firefly IMPLEMENTS i_move
  row = 0
  intensity = 1
  timer = 0.0

  PUBLIC FUNCTION move(dt) OVERRIDE
    velocity = velocities[row] // agora obtida de fora do objeto
    timer -= dt

    // Escolhe direção aleatória
    IF directionTimer <= 0.0f THEN
      velocity.x = getRandomNum()
      velocity.y = getRandomNum()
      timer = getRandomNum()
    // Não é preciso aplicar a velocidade à posição

  // ... resto da classe
CLASS Enemy IMPLEMENTS i_move, i_collidable, i_render
  row = 1
  collider = (1,1)
  speed = 1
  sprite = { TYPE::SQUARE, (1,1) }
  material = { "Texture.glsl", 0xFFFFFF }

  PUBLIC FUNCTION move(float dt) OVERRIDE
    velocity = velocities[row] // agora obtida de fora do objeto
    direction = (0,0)

    // direção do jogador
    direction = pathToPlayer()
    velocity = direction * speed;

    // Não é preciso aplicar a velocidade à posição

  // ... resto da classe
```

_Figura 19: Vaga-lume e inimigo lendo velocidades armazenadas fora de seus objetos_

Para simulações de pequena escala, em que o número de objetos é pequeno, essa configuração pode ser mais lenta, já que uma terceira função extra também é chamada apenas para executar dois cálculos que seriam feitos de qualquer forma. Contudo, simulações pequenas não são de interesse, pois elas já tendem a ter bom desempenho.

Fazendo apenas essa mudança, já se obtém um ECS bastante rudimentar. Componentes específicos desses objetos (posição, velocidade) são separados, mas também ficam contíguos na memória. Isso significa que fazem melhor uso da _cache_ da CPU. À medida que o número de objetos aumenta, as vantagens de desempenho certamente acompanham.

A desvantagem é que uma função de sistema não pode ser sobrescrita, já que é apenas uma função estática. Assim, se uma tarefa for complicada demais, inevitavelmente mais ramificações `if` serão adicionadas a ela. Um exemplo disso pode ser visto no sistema de renderização que será mostrado mais adiante.

Note, porém, que ainda há elementos de POO nele, que são o polimorfismo em métodos como `move`, `render`, `checkCollision` etc. Isso é perfeitamente aceitável, já que o ECS também permite esses elementos ao incluir um sistema de _scripting_.

Com tudo isso, o projeto ECS para as tarefas do motor é construído criando-se diferentes Sistemas:

```pseudocode
// funções de interface
FOR EACH movable IN movables
  (i_move) movable.move()
FOR EACH renderable IN renderables
  (i_render) renderable.render()
FOR EACH collider IN collidable
  (i_collidable) collider.checkCollisions()

// sistema de movimento (já visto)
FOR EACH movementComponent, transformComponent IN movements, transforms
  // move

// sistema de colisões
FOR EACH collisionComponent, movementComponent, transformComponent IN colliders, movements, transforms
  // verifica colisões

// sistema de renderização
FOR EACH materialComponent, spriteComponent IN materials, sprites
  // renderiza

// etc...
```

_Figura 20: Sistemas no laço do motor, ao lado das funções de interface restantes_

![figure2](images/Movement_System.png)

_Figura 21: O Sistema de Movimento realiza uma multiplicação por escalar e uma soma em dois vetores_

Com isso, a localidade de memória é resolvida, já que os componentes agora estão próximos na memória, mas o custo do polimorfismo permanece, porque cada função de sistema ainda antecede uma função de interface. Uma forma de resolver isso é criar cada vez mais funções CS, até que toda a atualização do objeto seja realizada por sistemas.

Mesmo que isso não seja possível, como todos usarão memória contígua, eles ainda serão, no mínimo, mais rápidos, mesmo com interfaces incluídas.

Mas como mais sistemas são criados? Como regra geral, o código dentro de cada laço costuma ser muito específico, porque seu propósito é atualizar uma gama muito ampla de objetos com uma tarefa bem definida. Por exemplo:

- Um Sistema de Movimento/Cinemática atualiza posições com base em velocidades
- Um Sistema de Colisão calcula a interseção entre caixas de colisão
- Um Sistema de Renderização cuida de preencher o _buffer_ de renderização em lote
- Um Sistema de Tempo de Vida decrementa temporizadores e remove entidades quando seu tempo de vida expira
- Um Sistema de Partículas atualiza posições, velocidades, cores e tempos de vida de enxames de partículas
- Um Sistema de Interface atualiza elementos de interface com base no estado da aplicação ou do jogo
- Um Sistema de Eventos despacha e processa funções de jogabilidade entre objetos
- Um Sistema de IA atualiza a tomada de decisão, árvores de comportamento, caminhos ou máquinas de estado
- Um Sistema de _Scripting_ executa _scripts_ anexados a objetos para todo o resto
- _etc._

O processo de criá-los segue o mesmo princípio de um fluxograma de otimização: se alguma função se mostrar uma fonte constante de gargalos, então mover o laço de CO para CS torna-se mais atraente.

<!-- considerar falar sobre paralelismo aqui -->

### 4.2 ECS como solução: Componentes

Quando um objeto é estendido, seus métodos podem ser estendidos por meio de polimorfismo. Porém, o mesmo não vale para sua definição de dados, que é sempre copiada integralmente para a classe derivada. Isso significa que as mudanças feitas nos exemplos do vaga-lume e do inimigo são apenas modelos diferentes de posse básica: o modelo proposto move integralmente os membros para estruturas de dados dedicadas, e essa decisão é completamente ortogonal à POO.

Anteriormente, havia apenas 2 objetos, ambos com 1 conjunto de componentes:

```pseudocode
velocities = [(0,0), (0,0)]
positions = [(0,0), (0,0)]
```

_Figura 22: Velocidades e posições dos dois objetos iniciais_

No entanto, o exemplo anterior era superficial demais; ele não mostrava o que fazer quando entram em jogo classes com componentes diferentes.

Para tornar isso concreto, as classes modificadas que restaram da hierarquia POO são revisitadas: `Enemy` e `Firefly`. Por capricho, o desenvolvedor também incluiu um `Wall`, o terceiro objeto.

Os outros membros não foram tocados até agora, e o objetivo é mover a maior quantidade possível de membros para memória contígua, bem como remover funções que já estão no sistema. Isso é feito a seguir.

```pseudocode
CLASS Enemy IMPLEMENTS i_move
  row = 1
  speed = 1
  sprite = {}

  PUBLIC FUNCTION move OVERRIDE
    // ainda precisa de speed para o módulo da velocidade

  // ... resto da classe

CLASS Firefly IMPLEMENTS i_move
  row = 0
  timer = 0.0

  PUBLIC FUNCTION move(dt) OVERRIDE
    // ainda precisa de timer

  // ... resto da classe

CLASS Wall
  row = 2


velocities = [(0,0), (0,0), NULL]
positions = [(0,0), (0,0), (0,0)]
collider = [NULL, (1,1), (1,1)]
material = [NULL, {"Texture.glsl", 0xFFFFFF }, {"Texture.glsl", 0xAA11FF}]
sprite = [NULL, {TYPE::SQUARE, (1,1)}, {TYPE::RECT, (1,1)}]
light = [{intensity = 1}, NULL, NULL] // o componente de luz do vaga-lume foi transportado
```

_Figura 23: Membros restantes de cada classe e os vetores de componentes resultantes_

Uma matriz de componentes começa a tomar forma. Se 100 de cada fossem inicializados, eles gerariam a seguinte matriz:

![figure3](images/matrix0.png)

_Figura 24: Matriz de objetos e seus componentes, preenchida com dados arbitrários_

Há dois problemas principais. O primeiro é que representar componentes como uma matriz indexada por entidade obriga cada vetor de componentes a reservar espaço para todas as entidades, mesmo quando a maioria delas não possui aquele componente. Isso cria estruturas de dados esparsas: iterar sobre um componente exige verificar componentes ausentes ou percorrer entradas não utilizadas, enquanto a memória também é consumida por posições que não contêm componente algum <cite>\[[8]\][8]</cite><cite>\[[10]\][10]</cite>.

"Como resolver" esse problema é a questão dos próximos 3 capítulos e o cerne do desenvolvimento e das discussões sobre ECS. Mas, antes, o primeiro passo natural é permitir que os sistemas selecionem conjuntos de componentes.

Por quê? Porque os Sistemas interagem com o motor solicitando consultas específicas. Cada um deve perguntar à biblioteca de ECS com quais componentes deseja iterar. Deduzindo essa lógica, espera-se que cada sistema tenha uma decisão sim/não para cada componente, o que significa que é possível usar lógica de máscara de bits, algo que as CPUs tratam muito bem <cite>\[[8]\][8]</cite>.

Para isso, cada componente pode ser associado a um ID em base 2:

```pseudocode
CLASS TransformComponent   // { (0,0), 0.0, (1,1) } posição, rotação, escala
  STATIC id = 1
CLASS VelocityComponent   // { (0,0) } velocidade linear
  STATIC id = 2
CLASS SpriteComponent     // { (0,1), (32,32) } retângulo da textura, tamanho
  STATIC id = 4
CLASS MeshComponent       // { "cube", "brick" } identificador da malha, material
  STATIC id = 8
CLASS LightComponent      // { (1,0.9,0.7), 1.0, true } cor, intensidade, ativada
  STATIC id = 16
CLASS ColliderComponent   // { (16,16), false } meias-extensões, isTrigger
  STATIC id = 32
CLASS AudioComponent      // { "step.wav", 1.0 } identificador do clipe, volume
  STATIC id = 64
CLASS MaterialComponent     // { "Texture.glsl", 0xFFFFFF }, shader, cor
  STATIC id = 128
// etc...
```

_Figura 25: Componentes identificados por IDs em base 2_

Portanto, consultar o componente correto agora é simplesmente uma questão de usar o operador de máscara de bits `OR`, o que permite que os vetores `movements`, `transforms`, `sprites` etc. sejam devidamente definidos. A partir do último exemplo:

```pseudocode
FUNCTION query(Components...)
  bitMask = 0
  FOR EACH Component IN Components
    bitMask = bitmask | Component.id

  selectedVectors = {}
  FOR EACH vector IN componentVectors
    IF vector.mask & bitMask == bitMask THEN
       selectedVectors = selectedVectors + [vector]
  RETURN selectedVectors


// ... mais tarde, na seção de sistemas:
movements, positions = query(TransformComponent.id, VelocityComponent.id)
FOR EACH movementComponent, transformComponent IN movements, positions
    // move
```

_Figura 26: Função de consulta filtrando vetores de componentes por máscara de bits_

A função de consulta agora permite filtrar componentes específicos. `componentVectors` ainda não está definido, mas isso é proposital. Mais adiante, também será necessário tratar o acesso a membros específicos sem usar `query`.

> imagem aqui

<!-- talvez uma imagem aqui? -->

### 4.3 ECS como solução: Entidade

Por quê? Porque nem tudo pode ser acessado e processado usando sistemas e consultas: funções altamente específicas, como o movimento aleatório do vaga-lume e a perseguição do jogador pelo inimigo, ainda precisam ser processadas em um laço CO. Ou, ao menos, não se sabe se elas se tornarão sistemas próprios, o que significa que uma boa arquitetura permitirá ambas as opções ao desenvolvedor.

Anteriormente, o componente era acessado de forma CO usando `velocity = velocities[row]`; no entanto, não há garantia de que `row` será sempre o endereço de memória correto, especificamente porque a ordem pode precisar mudar, e a memória pode precisar ser removida ou dividida em diferentes blocos ao implementar um ECS.

Uma solução é simplesmente criar uma segunda tabela de referência que mapeie todos os objetos reais para suas respectivas linhas. O registro subjacente do ECS então se encarregará de garantir um mapeamento correto. Cada objeto terá sua própria identificação, que é chamada de "entidade".

"Entidade" tem uma definição realmente simples: é um número inteiro <cite>\[[8]\][8]</cite><cite>\[[10]\][10]</cite>.

| Entidade | 0   | 1   | 2   | 3   | $\cdots$ |
| -------- | --- | --- | --- | --- | -------- |
| Linha    | 12  | 3   | 8   | 15  | $\cdots$ |

Se isso for implementado como um mapa, apenas dois redirecionamentos são necessários para acessar os dados subjacentes:

```
// NOTA: não é a função final
FUNCTION get(component, entity)
  CONST row = map[entity] // primeiro redirecionamento
  RETURN component[row] // segundo redirecionamento
```

_Figura 27: Acessando um componente por meio do mapa entidade-linha_

Como benefício, há também uma identificação imutável e reservada que pode ser usada em qualquer objeto, o que facilita a depuração. Enquanto isso, o ECS pode manipular qualquer linha que quiser nos bastidores, mantendo as entidades intactas.

Há visões diferentes sobre o que constitui uma entidade ou o que ela deveria representar. Por exemplo, na Wikipédia, "Entidade" é definida como um objeto de propósito geral, isto é, um objeto de jogo <cite>\[[13]\][13]</cite>. Em contraste, a Entity Systems Wiki a define como um contêiner ao qual componentes podem ser adicionados <cite>\[[12]\][12]</cite>.
Este trabalho, no entanto, adota a definição usada pela Unity Engine, que afirma que entidades são apenas índices que representam IDs de objetos <cite>\[[5]\][5]</cite>.

O motivo para preferir essa definição é que ela é mais próxima das implementações usuais, que a utilizam como um ID.

Como se pode inferir das definições de componentes, entidades e linhas, o interior dos ECSs costuma ser armazenado em estruturas de dados flexíveis, como vetores, mapas, mapas não ordenados etc. O motor precisa dessa flexibilidade para maximizar a memória contígua e, ao mesmo tempo, evitar a criação de memória não utilizada.

Para isso, é possível criar uma camada separada, geralmente chamada de _registro_, que será dona de todos os dados de tempo de execução do motor. Como estratégia didática, ela pode ser comparada a interfaces de programação de aplicações (APIs).

### 4.4 ECS como solução: Registro

Uma API é um conjunto de regras e protocolos que permite que diferentes softwares comuniquem dados entre si automaticamente, geralmente com um banco de dados comum, mas também amplamente usada em configurações com múltiplos serviços. Da mesma forma, o registro do ECS é uma _API_ que permite ao motor se comunicar com o ECS, exceto que quase sempre é construído uma única vez em uma biblioteca estática, por razões de desempenho.

Duas rotas importantes já foram mostradas. A primeira é a função `query`, que permite ao motor acessar memória contígua. A segunda é a função `get(component,entity)`, que permite que funções no estilo de _script_ acessem ocasionalmente dados específicos de uma entidade específica. Ambas podem ser usadas somente para leitura ou permitir modificações; por exemplo, C++ e Rust permitem as lógicas const e mut, respectivamente.

Como dito anteriormente, o registro pode ser responsável por:

- Obter o iterador, que permite consultar componentes em memória contígua
- Obter um componente específico para um dado ID, o que permite o funcionamento dos _scripts_ CO

Aprofundando um pouco mais no código, ele também pode fazer o seguinte:

- Criar novos IDs de entidade e reciclar IDs destruídos.
- Inserir em lote novos componentes para novos IDs
- Remover IDs e seus componentes indexados
- Verificar se um componente existe para um dado ID
- Raramente, adicionar novos componentes a IDs existentes
- Muito raramente, remover componentes de IDs existentes

Registros são difíceis de programar porque são acessados quase o tempo todo, o que os torna muito críticos em desempenho. Eles geralmente exigem código específico com _templates_ para poderem ser executados da forma mais limpa possível, fazendo com que a interação do desenvolvedor com o registro pareça que ele nem sequer está ali.

### 4.5 ECS como solução: Registros de Arquétipos

Com o registro construído, os Arquétipos podem agora ser discutidos.

O problema é que são necessárias alternativas a uma única matriz; notadamente, quando existiam apenas `position` e `velocity`, a matriz era perfeitamente aproveitada. Por quê? Porque ambos os componentes eram os únicos existentes e ambas as classes, Firefly e Enemy, usavam apenas esses componentes. No entanto, assim que mais componentes foram adicionados ao motor, isso deixou de ser o caso.

A resposta parece simples, então: para entidades que usam os mesmos componentes, podem ser criadas matrizes dedicadas e menores, que não possuem memória não utilizada. Se houver $N$ classes no jogo, e cada classe puder usar um conjunto diferente de componentes, há no máximo $N$ matrizes.

Jogos, porém, têm uma demanda extensa por classes diferentes, o que significa que, em algum momento, algumas delas inevitavelmente usarão o mesmo conjunto de componentes, o que, por sua vez, fará com que o registro use menos de $N$ matrizes.

Por exemplo, considere um ambiente com rochas, paredes, árvores e postes de energia. Eles podem compor esse cenário com componentes comuns como transformação, material, colisão e malhas. E o desenvolvedor pode não precisar criar funções diferentes para lidar com cada um.

![Figure3](images/matrix1.png)
_Matriz 1: paredes, árvores e postes de energia com valores arbitrários_

Agora, se um objeto mais complexo for adicionado, como um carro em movimento que precisa de um componente de movimento:

![Figure4](images/matrix2.png)
_Matriz 2: carros com valores arbitrários_

E é isso: objetos com os mesmos componentes fazem parte do mesmo arquétipo. Se rochas em movimento forem adicionadas, elas estarão no mesmo arquétipo que os carros.

Essas matrizes menores e 100% preenchidas são chamadas de _arquétipos_ <cite>\[[9]\][9]</cite><cite>\[[10]\][10]</cite>. Elas permitem que objetos com o mesmo conjunto de componentes fiquem na mesma matriz:

```
CLASS Archetype
    componentMap : MAP<ComponentType, Array>  // um vetor SoA por tipo de componente, equivalente a uma matriz
    entities     : ARRAY<Entity>              // ids das linhas, mantidos em sincronia com os vetores acima
    removers     : ARRAY<Function(Row)>    // rotina de troca-e-remoção para cada tipo de componente
```

_Figura 30: Estrutura de um arquétipo_

Por que `removers`? ECSs são ferramentas de desempenho, então muito provavelmente serão implementados em uma linguagem fortemente tipada. O problema é que criar um vetor dentro de componentMap resultará em apagamento de tipo, o que significa que o programa perderá o contexto original usado para construí-lo. Em C++, isso acontece quando se usa `(void *)`.

Isso não é problema para leitura e modificação, já que as funções para isso sempre especificarão qual componente desejam. Mas o mesmo não vale para as funções de remoção, já que elas removerão uma entidade específica ou o arquétipo inteiro, sem mencionar o contexto, por exemplo:

```
registry.createComponent(componentType)
registry.getComponent(ComponentType, entity)
registry.query(ComponentType1, ComponentType2, ..., ComponentTypeN)
registry.remove(entity) // o desenvolvedor não especifica o componente
```

_Figura 31: Funções do registro disponíveis ao desenvolvedor_

A solução mais direta é armazenar o tipo, e portanto o tamanho em memória, do componente a ser apagado em uma função que fará exatamente isso.

Agora é apenas uma questão de completar as outras responsabilidades com funções específicas:

```
// Encontra o vetor de um tipo de componente, criando-o (e seu remover) no primeiro uso
FUNCTION Archetype.createComponent(componentType)
    IF componentMap CONTAINS componentType THEN
        RETURN componentMap[componentType]

    array = NEW Array()
    componentMap[componentType] = array
    removers.APPEND(FUNCTION(row) = removeFromComponent(componentType, row))
    RETURN array
```

_Figura 32: Obtendo ou criando o vetor de um tipo de componente_

A inserção geralmente ocorre da mesma forma que em qualquer vetor: após obter o vetor correto, os componentes necessários são acrescentados.

```
FUNCTION Archetype.push(componentType, componentValue)
    array = createComponent(componentType)
    row = array.size // a linha é o tamanho atual, obtido antes do acréscimo
    array.append(componentValue)
    RETURN row

// NOTA: esta função pode ser pública, mantendo os push individuais privados
FUNCTION Archetype.push(entity, components)
    FOR EACH (componentType, componentValue) IN components DO
        row = pushComponent(componentType, componentValue)
    entities.append(entity)
    RETURN row
```

_Figura 33: Inserindo componentes em um arquétipo_

De forma semelhante, qualquer componente individual dentro do arquétipo pode ser obtido recuperando-se primeiro seu vetor:

```
FUNCTION Archetype.getComponent(componentType)
    ASSERT(componentMap CONTAINS componentType, "Missing component type: " + componentType)
    RETURN componentMap[componentType]

```

_Figura 34: Obtendo o vetor de um tipo de componente_

E, depois, usá-lo para obter a linha:

```
// Acesso direto a um componente de uma linha, com a verificação de limites de que o motor precisa
FUNCTION Archetype.fetchComponent(componentType, row)
    array = getComponent(componentType)
    ASSERT row < array.size
    RETURN array[row]
```

_Figura 35: Acessando um componente de uma linha_

Há muitas formas de remover um componente específico; aqui está a estratégia de trocá-lo com o último elemento e, em seguida, diminuir o tamanho do vetor <cite>\[[10]\][10]</cite>.

```
FUNCTION Archetype.removeFromComponent(componentType, row)
    array = componentMap[componentType]
    SWAP array[row], array[array.size - 1]
    array.pop()
```

_Figura 36: Removendo um componente ao trocá-lo com o último elemento_

Essa função é usada aqui para apagar uma entidade inteira, junto com todos os seus componentes.
Como a linha mudou, o mapa entidade-linha da seção 4.3 precisa ser atualizado, daí o retorno:

```
FUNCTION Archetype.remove(row)
    swappedEntity = entities[entities.size - 1]

    FOR EACH remover IN removers DO
        removeFromComponent(row)

    SWAP entities[row], entities[entities.size - 1]
    entities.pop()
    RETURN swappedEntity
```

_Figura 37: Removendo uma entidade inteira de um arquétipo_

### 4.7 Explicando o método ECS: Scripting

Depois de revisar o ECS, pode-se perguntar quão difícil seria substituir inteiramente a abordagem tradicional orientada a objetos pela abordagem ECS. Afinal, para implementar tudo usando sistemas, os desenvolvedores precisam abstrair comportamentos entre diferentes entidades, em vez de defini-los individualmente para cada objeto.

É aqui que o _scripting_ entra para ajudar. Para partes do código que não são críticas, estilos centrados em objetos também podem ser usados com mais segurança.

Trata-se de uma abordagem mais lenta, porém mais fácil e flexível, que abstrai muitas especificidades do motor. Dessa forma, desenvolvedores de jogos e de _mods_ podem rapidamente programar em _script_ o que desejam, sem mergulhar no código do motor e sem compilar! Compilar ainda é possível, se desejado.

Considere, por exemplo, um NPC que segue o jogador. Seu movimento poderia ser implementado como um sistema dedicado, mas seu processo de tomada de decisão pode envolver diversas condições, temporizadores, escolhas aleatórias, diálogos e outras regras específicas. Implementar todos esses comportamentos por meio de sistemas genéricos por causa de uma única entidade diferente poderia introduzir complexidade desnecessária.

Em vez disso, um _script_ pode ser anexado a uma entidade e autorizado a interagir com o ECS por meio da API do Registro. Isso oferece um meio-termo entre as duas abordagens: o motor mantém as vantagens de desempenho do ECS para operações comuns, enquanto os desenvolvedores preservam a flexibilidade da programação orientada a objetos quando necessário.

Como? Cria-se um componente especial que guarda um único ponteiro, e os _scripts_ específicos do objeto são colocados ali. Esse ponteiro aponta para um ID de Entidade, que pode ser usado para acessar os componentes posteriormente, usando a função fetchComponent.

Continuando com o exemplo do carro de antes, suponha um exemplo arbitrário declarado sem um ECS:

![Figure5](images/archetype-car.png)
_Figura 38: Estrutura do carro e um arquétipo equivalente_

Para fazer a transição para o ECS, o desenvolvedor precisa planejar a substituição de seus membros por componentes:

![Figure6](images/archetype-car2.png)
_Figura 39: Movendo os membros para um arquétipo_

O que resta são os membros específicos `break` e `transmission`. Supondo que haja apenas pouquíssimos carros em movimento no jogo, o desenvolvedor pode não querer criar um componente apenas para ser usado em um único caso. Para isso, o motor pode usar um `Script Component` especial com uma classe base simples:

```
CLASS Scriptable
  entity = -1

CLASS ScriptComponent
  scriptable : Scriptable *
```

_Figura 40: Classes base para o componente de script_

Os membros específicos podem então ser herdados:

```
CLASS Car EXTENDS Scriptable
  break = NULL
  transmission = NULL
```

_Figura 41: Membros específicos do carro herdados de Scriptable_

Eles podem então ser acessados por uma simples conversão de tipo.

![Figure7](images/archetype-car3.png)
_Figura 42: Movendo os membros para um arquétipo_

Não é incomum que motores de jogos usem funções de tempo de execução como as descritas no 8º capítulo de `Game Engine Architecture` <cite>\[[4]\][4]</cite>: o laço raiz do jogo itera as funções `updateSceneElements` e `renderScene`. Elas podem ser executadas em frequências diferentes, especialmente se o FPS estiver limitado ou se os elementos precisarem de mais tempo para processar. No entanto, não há regra que proíba os componentes de referenciar funções equivalentes:

```
CLASS ScriptComponent
  scriptable : Scriptable *
  updateSceneElements : FUNCTION*
  renderScene : FUNCTION*

// mais tarde, no laço do jogo
FUNCTION updateSceneElements()
  FOR EACH script IN registry.query(ScriptComponent.id)
    script.updateSceneElements()

// mais tarde, no laço de renderização
FUNCTION renderScene()
  FOR EACH script IN registry.query(ScriptComponent.id)
    script.renderScene()
```

_Figura 43: Componente de script referenciando funções de atualização e de renderização_

Como o Scriptable guarda o ID da entidade, ele pode acessar todos os seus membros originais, mas como componentes.

Voltando ao registro, é possível definir uma nova função responsável por obter qualquer conjunto de componentes da entidade:

```
FUNCTION Archetype.extractRow(componentTypes, row)
    row = NEW Tuple()
    FOR EACH componentType IN componentTypes DO
        row.append(fetchComponent(componentType, row))
    RETURN row
```

_Figura 44: Obtendo um conjunto de componentes de uma linha_

Como ela será usada em casos muito pequenos, pode até ser mais rápida do que usar o sistema ECS, pois não precisa preparar a consulta de antemão.

Essa solução é frequentemente usada junto com uma linguagem de _script_, que também abstrai o C++ em uma linguagem mais simples e amigável, como Python, Lua, C#, JavaScript, entre outras <cite>\[[4]\][4]</cite>.

## 5 Resultados:

<!--
Vou criar algumas simulações/jogos para explorar plenamente as cenas de resultado esperadas.
Para que as considerações de desempenho tenham impacto, elas precisam de casos com que trabalhar.
Só depois disso posso começar a otimizar plenamente todas as seções do problema.

Os resultados esperados serão um aumento visível de desempenho, sistemas bem definidos e separados, scripting com bom desempenho em comparação a linguagens totalmente compiladas como c# e c++ e um registro com desempenho equivalente ou superior ao do Entt ou de projetos semelhantes.
-->

Para explorar e validar plenamente os resultados esperados, foram projetadas simulações para testar o motor de jogos sob estresse. Esses testes servem tanto para evidenciar suas capacidades quanto para identificar áreas de otimização. As considerações de desempenho serão enfatizadas, exigindo cenários em que a eficiência computacional tenha impacto significativo.

Os resultados esperados incluem:

- Um aumento mensurável de desempenho em comparação às implementações de referência.
- Sistemas claramente definidos e modulares que se beneficiam do ECS, com níveis crescentes de leiaute de memória
- Um sistema de _scripting_ com bom desempenho quando comparado aos estilos tradicionais de POO
- Um sistema de registro robusto que não fica mais lento nas chamadas de consulta

### 5.1 Testes:

Para alcançar esses resultados, o motor foi implementado e testado usando os seguintes cenários:
<!-- - **Simulação de Batalha de IA:** Criar um clone da [simulação de batalha de IA](https://www.youtube.com/watch?v=f_HwyDfvCZQ) do Pezza, em que múltiplos agentes de IA interagem em tempo real. Isso testará sob estresse o ECS, o scripting e os sistemas de tomada de decisão em tempo real.  -->

- **Cena com Grandes Entidades:** Projetar uma pequena cena com um número crescente de partículas e objetos, para levar o sistema intencionalmente aos seus limites.
- **Teste de Tamanho de Memória:** Projetar uma pequena cena com um número fixo de partículas e objetos e, então, aumentar intencionalmente o tamanho em memória de cada estrutura.
- **Simulações de Partículas:** Implementar simulações envolvendo água ou numerosas partículas em colisão, cenários comumente encontrados em jogos com física intensa. Isso validará o sistema de física do motor e sua capacidade de lidar com numerosos cálculos de forma eficiente.

Todos os testes foram construídos com versões de objetos e de arquétipos, compilados com -O2 e executados por 300 quadros. Em seguida, foi obtido o tempo de relógio de cada escopo correspondente.

São relatados a mediana e os quartis por quadro, além da razão Objeto / Arquétipo em uma tabela, de modo que um valor acima de 1 significa que a versão com Arquétipos é mais rápida. Os testes foram executados em um Intel i5-1135G7 de 11ª geração, com 24 GiB de RAM, kernel 7.2.11-arch1-1 e Clang 23.1.3. Os scripts dos gráficos e as tabelas brutas estão em `tcc/tests/`.

### 5.2 Cena com Grandes Entidades

Este é um teste sintético em que nada se move nem é renderizado. Cada entidade guarda 1 KiB em quatro componentes de 256 bytes, e a quantidade dobra de 1024 a 131072. Duas passagens somente de leitura são executadas a cada quadro: `readHot` soma um componente, e `readAll` soma todos os quatro. Ambas as versões executam o mesmo laço de soma, e as somas devem coincidir.

`readHot` foi de 2,08 a 2,80 vezes mais lento na versão com Objetos em todas as quantidades de entidades. `readAll` foi de 1,09 a 1,19 vezes mais lento, exceto por um valor discrepante em 65536 entidades (0,79). O custo do leiaute, portanto, depende de quanto da entidade uma passagem lê.

![Figure8](tests/plots/bigentity_readhot.png)

_Figura 45: Grandes Entidades, tempo por quadro lendo um componente de cada entidade_

![Figure9](tests/plots/bigentity_readall.png)

_Figura 46: Grandes Entidades, tempo por quadro lendo todos os componentes de cada entidade_

### 5.3 Teste de Tamanho de Memória

A quantidade de entidades é fixada em 100000, e cada rodada adiciona uma estrutura de 256 bytes, de 1 a 12 (de 256 B a 3072 B por entidade). `readHot` sempre lê uma estrutura, de modo que os bytes lidos permanecem constantes enquanto os bytes armazenados crescem. `readAll` lê todas as estruturas.

Com uma estrutura, ambos os leiautes são equivalentes, e `readHot` mediu 2699 us em ambos, uma verificação de sanidade útil. Com 12 estruturas, a versão com Objetos levou 5155 us contra 1652 us da versão com Arquétipos (3,12x). `readAll` não mostra vantagem clara até 4 estruturas (0,84 – 1,02) e de 1,13 a 1,51x a partir de 5 estruturas.

![Figure10](tests/plots/memsize_readhot.png)

_Figura 47: Tamanho de Memória, tempo por quadro lendo uma estrutura de cada entidade_

![Figure11](tests/plots/memsize_readall.png)

_Figura 48: Tamanho de Memória, tempo por quadro lendo todas as estruturas de cada entidade_

### 5.4 Simulação de Partículas

Uma cena realista: entre 100 e 2000 asteroides se movem, colidem entre si e com quatro paredes e são renderizados. As posições e velocidades iniciais vêm da mesma semente em ambas as versões. A detecção de colisão é ingênua e O(n²).

O leiaute não fez diferença significativa nesta cena, e a cinemática da versão com Objetos foi ligeiramente mais rápida em quantidades baixas. Cada entidade é pequena e os sistemas leem a maior parte dela, de modo que a versão com Objetos desperdiça pouca _cache_.

A colisão também domina o quadro, independentemente do leiaute. Com 2000 asteroides, a colisão sozinha leva cerca de 22 ms, bem acima do orçamento de 16,67 ms de um quadro a 60 Hz, de modo que a simulação deixa de se manter em tempo real.
Como dito antes, `updateSceneElements` e `renderScene` são executadas em frequências diferentes, então, a 22 ms, a renderização quase nunca é chamada.

![Figure12](tests/plots/scene_updatesystems_collision_detection.png)

_Figura 49: Simulação de Partículas, tempo de detecção de colisão por quadro_

![Figure13](tests/plots/scene_udpatesystems_kinematics.png)

_Figura 50: Simulação de Partículas, tempo de cinemática por quadro_

![Figure14](tests/plots/scene_rendersystems_render2d.png)

_Figura 51: Simulação de Partículas, tempo do Render2d por quadro_

### 5.5 Ameaças à validade

- Os resultados vêm de uma única máquina e de 300 quadros por configuração.
- O limite de quadros permite que a CPU fique ociosa entre quadros, de modo que mudanças de frequência do processador podem afetar os tempos absolutos. <!--Remover ou atualizar após executar novamente.-->
- `readHot` sempre é executado antes de `readAll`, então a segunda passagem pode se beneficiar do estado da _cache_ deixado pela primeira.
- Apenas Objeto e Arquétipo foram comparados. Sparse-set <cite>\[[2]\][2]</cite><cite>\[[8]\][8]</cite> e outros motores ficam como trabalho futuro.

### 5.6 Conclusão

Este trabalho comparou um leiaute orientado a objetos com um registro ECS de arquétipos, ambos implementados no mesmo motor e medidos com os mesmos sistemas. O principal resultado é que a vantagem do leiaute de arquétipos cresce com a parcela de cada entidade que um sistema não lê:

- Na Cena com Grandes Entidades, ler um componente (`readHot`) foi de 2,08 a 2,80 vezes mais rápido com arquétipos em todas as quantidades de entidades, enquanto ler todos os quatro componentes (`readAll`) foi apenas de 1,09 a 1,19 vezes mais rápido, exceto por um valor discrepante.
- No Teste de Tamanho de Memória, ambos os leiautes levaram o mesmo tempo com uma estrutura por entidade (2699 us). Com 12 estruturas, a versão com Arquétipos foi 3,12 vezes mais rápida em `readHot` (1652 us contra 5155 us), já que os bytes lidos permaneceram constantes enquanto a versão com Objetos precisava pular cada vez mais dados não utilizados. `readAll` só favoreceu os arquétipos a partir de 5 estruturas (de 1,13 a 1,51 vezes mais rápido).
- Na Simulação de Partículas, uma cena realista com entidades pequenas cujos sistemas leem a maior parte de seus dados, o leiaute não fez diferença significativa. A detecção de colisão ingênua O(n²) dominou o quadro, ultrapassando o orçamento de 16,67 ms de um quadro a 60 Hz com 2000 asteroides.

Em outras palavras, o ECS não é um ganho de desempenho gratuito. Ele compensa quando as entidades são grandes e os sistemas acessam apenas parte delas, o que tende a acontecer à medida que um jogo adiciona mais componentes a seus objetos. Quando o gargalo é um algoritmo, como a colisão aqui, o leiaute de memória compensa pouco.

#### Trabalho futuro: Registro Sparse-Set

O próximo passo natural é implementar um registro [Sparse-Set](#gls:sparseset), o projeto usado pelo EnTT <cite>\[[2]\][2]</cite><cite>\[[8]\][8]</cite>, e adicioná-lo como uma terceira versão aos mesmos testes. Em vez de agrupar as entidades pelo seu conjunto exato de componentes, um _sparse set_ mantém um vetor densamente compactado por tipo de componente, além de um vetor esparso que mapeia cada ID de entidade para sua posição no vetor denso.

Seu compromisso é o oposto do compromisso dos arquétipos. Adicionar ou remover um componente de uma entidade existente afeta apenas o conjunto daquele componente, enquanto um registro de arquétipos precisa mover a entidade, com todos os seus componentes, para outro arquétipo. Isso significa que inserções, remoções e atualizações de componentes específicos devem ser mais rápidas. Por outro lado, uma consulta sobre vários componentes precisa iterar sobre um conjunto e usar o índice para obter os outros componentes, o que significa um passo extra para verificar e recuperar o valor do componente antes de usá-lo.

Executar ambos os registros nos testes de Grandes Entidades, Tamanho de Memória e Simulação de Partículas, além de um novo teste que adiciona e remove componentes a cada quadro, mostraria quais cargas de trabalho favorecem cada projeto.

#### Trabalho futuro: Sistemas Paralelos

Todo sistema deste trabalho é executado como um laço em uma única _thread_: uma consulta retorna os vetores de componentes de cada arquétipo correspondente, e uma única _thread_ itera sobre todos eles em sequência. No entanto, o registro de arquétipos já divide os dados em blocos independentes. Cada arquétipo é uma matriz separada, e seus vetores podem ainda ser divididos em _chunks_ de tamanho fixo de entidades.

Como um sistema aplica a mesma função a todas as entidades, e as entidades de um _chunk_ não compartilham dados com as entidades de outro, cada _chunk_ poderia ser entregue a uma _thread_ separada, em vez de todos serem empilhados no mesmo laço `for`. Por exemplo, `applyVelocity` sobre 100000 entidades poderia ser dividido em _chunks_ de alguns milhares de entidades, distribuídos entre os núcleos da CPU e sincronizados apenas uma vez, ao final do sistema. Essa é a restrição descrita na seção do problema: o ECS garante que os dados dentro de um único sistema não têm relação entre si, o que permite concorrência com facilidade <cite>\[[8]\][8]</cite>. O ECST já explora essa ideia em uma biblioteca em tempo de compilação <cite>\[[14]\][14]</cite>.

Um sistema como a detecção de colisão lê os componentes de duas entidades, possivelmente de outros _chunks_, então ele precisa ler de um estado que nenhuma outra _thread_ esteja modificando, por exemplo escrevendo os resultados em um _buffer_ separado que é aplicado após o fim do sistema, ou criando uma função de consulta personalizada que retorne combinações sem repetição.

## Referências

[1] R. E. Bryant and D. R. O’Hallaron, Computer systems: a programmer’s perspective, 2. ed. Boston, Mass.: Prentice Hall, 2011.

[2] M. Caini, skypjack/entt. (Oct. 23, 2024). C++. Accessed: Oct. 23, 2024. [Online]. Available: https://github.com/skypjack/entt

[3] V. Romeo, vittorioromeo/ecst. (Oct. 23, 2024). C++. Accessed: Oct. 23, 2024. [Online]. Available: https://github.com/vittorioromeo/ecst

[4] J. Gregory, Game Engine Architecture, 3rd ed. Boca Raton, FL: CRC Press, 2018.

[5] Unity Technologies, "Entity concepts," Unity Entities package manual. Accessed: Nov. 7, 2026. [Online]. Available: https://docs.unity3d.com/Packages/com.unity.entities@1.0/manual/concepts-entities.html

[6] K. Driesen and U. Hölzle, “The direct cost of virtual function calls in C++,” SIGPLAN Not., vol. 31, no. 10, pp. 306–323, Oct. 1996, doi: 10.1145/236338.236369.

[7] J. Linietsky, “Why isn’t Godot an ECS-based game engine?,” Godot Engine, Feb. 26, 2021. [Online]. Available: https://godotengine.org/article/why-isnt-godot-ecs-based-game-engine/

[8] M. Caini, “ECS back and forth: Part 1 – Introduction,” skypjack on software, Feb. 14, 2019. [Online]. Available: https://skypjack.github.io/2019-02-14-ecs-baf-part-1/

[9] S. Mertens, Flecs: A Fast Entity Component System (ECS) for C & C++. GitHub. [Online]. Available: https://github.com/sandermertens/flecs

[10] S. Mertens, “Building an ECS #1: Where are my Entities and Components,” Medium, Aug. 6, 2022. [Online]. Available: https://ajmmertens.medium.com/building-an-ecs-1-where-are-my-entities-and-components-63d07c7da742

[11] Godot Engine Contributors, “Node class definition (node.h),” Godot Engine, GitHub. [Online]. Available: https://github.com/godotengine/godot/blob/master/scene/main/node.h

[12] Entity Systems Wiki. Accessed: Nov. 7, 2026. [Online]. Available: http://entity-systems.wikidot.com/

[13] Wikipedia contributors, "Entity component system," Wikipedia. Accessed: Nov. 7, 2026. [Online]. Available: https://en.wikipedia.org/wiki/Entity_component_system

[14] V. Romeo, "Analysis of entity encoding techniques, design and implementation of a multithreaded compile-time Entity-Component-System C++14 library," Bachelor's thesis, Università degli Studi di Messina, Messina, 2016.

[15] R. E. Bryant and D. R. O’Hallaron, “The memory hierarchy,” in Computer systems: a programmer’s perspective, 2. ed. Boston, Mass.: Prentice Hall, 2011, ch. 6.

## Glossário

[arquétipo]{#gls:archetype}
: Um grupo de entidades que possuem exatamente o mesmo conjunto de componentes. Cada arquétipo armazena seus componentes em sua própria matriz, de modo que nenhuma memória fica sem uso.

[falha de cache]{#gls:cachemiss}
: Um acesso a dados que não estão na _cache_ da CPU, o que obriga a CPU a buscá-los em um nível mais lento da hierarquia de memória.

[componente]{#gls:component}
: Um bloco simples de dados que descreve um aspecto de uma entidade, como sua posição ou velocidade, sem comportamento próprio.

[entidade]{#gls:entity}
: Um índice que identifica um objeto no ECS. Ele não guarda dados por si só e é usado para encontrar os componentes que pertencem àquele objeto.

[Entity Component System (ECS)]{#gls:ecs}
: Uma arquitetura orientada a dados que divide os objetos do jogo em entidades, componentes e sistemas, mantendo os dados separados do comportamento que os processa.

[interface]{#gls:interface}
: Um conjunto de funções que uma classe se compromete a implementar, permitindo que objetos de classes diferentes sejam tratados por meio das mesmas chamadas.

[herança múltipla]{#gls:multinherit}
: A capacidade de uma classe de herdar membros de mais de uma classe base.

[programação orientada a objetos (POO)]{#gls:oop}
: Um paradigma de programação que organiza o código em objetos, que agrupam dados junto com os métodos que operam sobre eles.

[registro]{#gls:registry}
: A camada que é dona de todos os dados de tempo de execução do ECS e fornece as funções para criar, acessar, consultar e remover entidades e seus componentes.

[_scripting_]{#gls:scripting}
: Escrever comportamento fora do núcleo do motor, frequentemente em uma linguagem interpretada como Lua, para que a jogabilidade possa mudar sem modificar ou recompilar o motor.

[sparse set]{#gls:sparseset}
: Uma estrutura de dados que mapeia IDs de entidades para posições em um vetor densamente compactado, oferecendo buscas em tempo constante e mantendo os dados contíguos.

[sistema]{#gls:system}
: Uma função que aplica uma tarefa, como movimento ou renderização, a todas as entidades que possuem os componentes exigidos pela tarefa.
