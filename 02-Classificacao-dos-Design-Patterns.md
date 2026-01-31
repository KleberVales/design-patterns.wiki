# Padrões Criacionais

Os Padrões Criacionais tratam da forma como objetos são criados em um sistema.
Eles oferecem soluções flexíveis e reutilizáveis para instanciar classes, evitando dependência direta de new e permitindo maior controle sobre o processo de criação.

### Por que usar

- **Desacoplamento:** separa a lógica de criação da lógica de uso.

- **Flexibilidade:** facilita trocar ou estender a forma como objetos são criados.

- **Reuso:** evita duplicação de código de inicialização.

- **Controle:** permite aplicar regras específicas na criação de instâncias.

### Principais padrões criacionais

Padrão | Objetivo | Exemplo de uso
-- | -- | --
Singleton | Garante que exista apenas uma instância de uma classe e fornece um ponto global de acesso. | Gerenciador de configuração, conexão com banco de dados.
Factory Method | Define uma interface para criar objetos, mas deixa subclasses decidirem qual classe instanciar. | Criar diferentes tipos de documentos (PDF, Word).
Abstract Factory | Cria famílias de objetos relacionados sem especificar suas classes concretas. | Interface gráfica multiplataforma (Windows, Mac, Linux).
Builder | Separa a construção de um objeto complexo da sua representação final. | Montagem de objetos como relatórios ou carros.
Prototype | Cria novos objetos copiando uma instância existente (clone). | Clonar configurações ou modelos pré-definidos.

### Exemplos práticos

- **Singleton:** um sistema de logging que precisa de apenas uma instância para registrar eventos.

- **Builder:** criação de um objeto Pizza com diferentes combinações de ingredientes sem precisar de múltiplos construtores.

- **Abstract Factory:** criar botões e menus diferentes dependendo do sistema operacional, mas mantendo a mesma interface.

### Vantagens

- Reduz acoplamento entre classes.

- Facilita manutenção e evolução do sistema.

- Permite maior controle sobre o ciclo de vida dos objetos.

### Desvantagens

- Pode adicionar complexidade desnecessária em sistemas simples.

- Exige maior planejamento inicial.

- Alguns padrões (como Singleton) podem ser mal utilizados e virar anti-patterns.

# Padrões Estruturais

Os Padrões Estruturais lidam com a composição de classes e objetos para formar estruturas maiores e mais flexíveis. Eles ajudam a organizar como diferentes partes do sistema se conectam, garantindo que o código seja modular, reutilizável e fácil de manter.

### Por que usar

- **Simplificação:** tornam sistemas complexos mais compreensíveis.

- **Reuso:** permitem reaproveitar componentes em diferentes contextos.

- **Flexibilidade:** facilitam a substituição ou extensão de funcionalidades sem alterar o núcleo do sistema.

- **Desacoplamento:** reduzem dependências diretas entre classes.

### Principais padrões estruturais

Padrão | Objetivo | Exemplo de uso
-- | -- | --
Adapter | Converte a interface de uma classe em outra esperada pelo cliente. | Adaptar uma API antiga para funcionar com um sistema novo.
Bridge | Separa abstração da implementação, permitindo que evoluam independentemente. | Diferentes formas de renderizar gráficos (2D, 3D).
Composite | Organiza objetos em estruturas de árvore para representar hierarquias. | Estrutura de menus ou arquivos em um sistema.
Decorator | Adiciona responsabilidades a objetos dinamicamente, sem alterar sua classe. | Adicionar funcionalidades extras a um componente de UI.
Facade | Fornece uma interface simplificada para um subsistema complexo. | Criar uma API única para acessar várias bibliotecas.
Flyweight | Compartilha objetos comuns para economizar memória. | Representar caracteres em um editor de texto.
Proxy | Controla o acesso a um objeto, podendo adicionar lógica extra. | Cache de dados ou controle de acesso remoto.

### Vantagens

- Estruturas mais modulares e reutilizáveis.

- Facilita a integração entre sistemas diferentes.

- Reduz complexidade ao oferecer interfaces mais simples.

- Promove baixo acoplamento e maior flexibilidade.

### Desvantagens

- Pode adicionar camadas extras de abstração.

- Em projetos pequenos, pode ser complexidade desnecessária.

- Exige planejamento inicial para aplicar corretamente.

### Exemplos práticos

- **Adapter:** transformar dados de um serviço externo para o formato usado internamente.

- **Facade:** oferecer uma única classe para interagir com um sistema de pagamento complexo.

- **Decorator:** adicionar criptografia a um fluxo de dados sem modificar a classe original.

- **Composite:** representar a estrutura de diretórios e arquivos em um sistema operacional.

# Padrões Comportamentais

Os Padrões Comportamentais focam na interação e comunicação entre objetos.
Eles definem como responsabilidades são distribuídas e como os objetos colaboram para realizar tarefas, garantindo que o sistema seja flexível, desacoplado e fácil de evoluir.

### Por que usar

- **Organização da lógica de negócios:** distribuem responsabilidades de forma clara.

- **Desacoplamento:** reduzem dependências diretas entre classes.

- **Flexibilidade:** permitem alterar o comportamento do sistema sem modificar sua estrutura.

- **Reuso:** facilitam reaproveitar algoritmos e fluxos de comunicação.

### Principais padrões comportamentais

Padrão | Objetivo | Exemplo de uso
-- | -- | --
Observer | Permite que objetos sejam notificados automaticamente quando outro muda de estado. | Sistema de eventos, notificações em tempo real.
Strategy | Define uma família de algoritmos e permite alternar entre eles dinamicamente. | Diferentes formas de calcular frete ou aplicar descontos.
Command | Encapsula uma solicitação como objeto, permitindo desfazer/refazer operações. | Editor de texto com funcionalidade de undo/redo.
State | Permite que um objeto altere seu comportamento quando seu estado interno muda. | Máquina de vendas que muda de comportamento conforme o estoque.
Mediator | Centraliza a comunicação entre objetos, evitando dependências diretas. | Sistema de chat onde o servidor gerencia mensagens entre usuários.
Iterator | Fornece uma maneira de acessar elementos de uma coleção sem expor sua estrutura interna. | Percorrer listas, árvores ou coleções complexas.
Template Method | Define o esqueleto de um algoritmo, permitindo que subclasses personalizem etapas específicas. | Processamento de relatórios com etapas fixas e variáveis.
Chain of Responsibility | Permite que múltiplos objetos processem uma solicitação em cadeia até que um a trate. | Sistema de validação de requisições ou filtros em pipelines.
Visitor | Permite adicionar operações a objetos sem modificar suas classes. | Ferramentas de análise de código ou compiladores.
Interpreter | Define gramática e interpreta expressões específicas. | Avaliação de expressões matemáticas ou linguagens de domínio específico.
Memento | Captura e restaura o estado interno de um objeto sem violar encapsulamento. | Salvamento de progresso em jogos ou versões de documentos.

### Vantagens

- Promovem baixo acoplamento entre objetos.

- Facilitam extensão e manutenção do sistema.

- Permitem reuso de lógica em diferentes contextos.

- Tornam o sistema mais flexível e adaptável.

### Desvantagens

- Podem adicionar complexidade extra em sistemas simples.

- Exigem planejamento inicial para aplicar corretamente.

- Alguns padrões (como Observer) podem gerar muitos objetos e notificações, dificultando o controle.

### Exemplos práticos

- **Observer:** notificações push em aplicativos de mensagens.

- **Strategy:** escolher entre diferentes algoritmos de ordenação dependendo do tamanho da lista.

- **Command:** implementar botões de undo e redo em editores gráficos.

- **State:** controlar o comportamento de um semáforo (verde, amarelo, vermelho).

# GoF (Gang of Four)

O termo GoF (Gang of Four) refere-se aos quatro autores do livro clássico Design Patterns: Elements of Reusable Object-Oriented Software publicado em 1994.

Os autores são:

- Erich Gamma

- Richard Helm

- Ralph Johnson

- John Vlissides

Esse livro é considerado um marco na engenharia de software, pois consolidou e popularizou o uso dos 23 padrões de projeto que até hoje servem como referência para desenvolvedores.

### Contribuições principais

- **Catalogação de padrões:** reuniu soluções recorrentes em programação orientada a objetos.

- **Classificação em três grupos:**

    - **Criacionais** → tratam da criação de objetos.

    - **Estruturais** → tratam da composição de classes e objetos.

    - **Comportamentais** → tratam da interação e comunicação entre objetos.

- **Linguagem comum:** estabeleceu termos universais para que desenvolvedores pudessem se comunicar de forma clara.

- **Influência duradoura:** inspirou frameworks, bibliotecas e boas práticas que ainda são aplicadas em sistemas modernos.

### Importância histórica

- Antes do GoF, muitos padrões eram usados de forma isolada e sem nomenclatura padronizada.

- O livro trouxe formalização e documentação, permitindo que equipes compartilhassem conhecimento de forma estruturada.

- Tornou-se referência em cursos de ciência da computação e em práticas de desenvolvimento profissional.

### Críticas e limitações

- Alguns padrões podem ser considerados complexos demais para problemas simples.

- O uso indiscriminado pode levar ao overengineering.

- O livro é focado em linguagens orientadas a objetos clássicas (como C++ e Smalltalk), o que pode limitar a aplicabilidade direta em paradigmas modernos (funcional, reativo, etc.).

# Problemas recorrentes em sistemas OO

Em sistemas Orientados a Objetos (OO), alguns problemas aparecem de forma recorrente devido à forma como classes, objetos e suas interações são estruturados. Esses desafios motivaram a criação dos Design Patterns, que oferecem soluções padronizadas para lidar com tais situações.

### Principais problemas recorrentes

- Criação de objetos complexos

   - Dificuldade em instanciar objetos com muitas dependências ou configurações.

   - Exemplo: construir um objeto Carro que precisa de motor, rodas, transmissão, etc.

- Excesso de herança

   - Hierarquias profundas e rígidas que dificultam manutenção e evolução.

   - Exemplo: classes que herdam múltiplos comportamentos desnecessários.

- Acoplamento forte entre classes

   - Alterar uma classe exige mudanças em várias outras.

   - Exemplo: um sistema de relatórios que depende diretamente de uma implementação específica de exportação.

- Comunicação complexa entre objetos

   - Objetos precisam interagir, mas sem criar dependências diretas.

   - Exemplo: múltiplos módulos que precisam ser notificados quando o estado de outro muda.

- Reuso limitado de código

   - Funcionalidades duplicadas em diferentes partes do sistema.

   - Exemplo: lógica de validação repetida em várias classes.

- Dificuldade em manter flexibilidade

   - Sistemas que não conseguem se adaptar a novos requisitos sem grandes refatorações.

   - Exemplo: adicionar um novo tipo de pagamento em um e-commerce exige alterar várias classes.

- Gerenciamento de estados e comportamentos

   - Objetos que mudam de comportamento dependendo de seu estado interno.

   - Exemplo: uma máquina de vendas que precisa reagir de forma diferente quando está cheia ou vazia.

### Como os Design Patterns ajudam

- **Criacionais** → resolvem problemas de instanciação (ex.: Builder, Factory).

- **Estruturais** → resolvem problemas de composição e organização (ex.: Adapter, Composite).

- **Comportamentais** → resolvem problemas de interação e responsabilidade (ex.: Observer, Strategy).

