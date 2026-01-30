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

# GoF (Gang of Four)

# Problemas recorrentes em sistemas OO
