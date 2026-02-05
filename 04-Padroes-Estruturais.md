# Adapter

O Adapter é um padrão de projeto estrutural que permite que interfaces incompatíveis trabalhem juntas. Ele atua como um “tradutor” entre duas classes ou sistemas, convertendo a interface de um objeto para outra esperada pelo cliente, sem alterar o código original.

### Características principais

- Faz a ponte entre interfaces diferentes.

- Permite reuso de código existente sem modificações.

- Promove desacoplamento entre cliente e implementação.

- É muito usado para integração de sistemas legados.

### Exemplo prático (Java)

```java
// Interface esperada pelo cliente
interface Player {
    void play(String filename);
}

// Classe existente (incompatível)
class MP3Player {
    public void playMP3(String filename) {
        System.out.println("Reproduzindo MP3: " + filename);
    }
}

// Adapter
class MP3Adapter implements Player {
    private MP3Player mp3Player;

    public MP3Adapter(MP3Player mp3Player) {
        this.mp3Player = mp3Player;
    }

    @Override
    public void play(String filename) {
        mp3Player.playMP3(filename); // traduz a chamada
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Player player = new MP3Adapter(new MP3Player());
        player.play("musica.mp3");
    }
}
```

Aqui, o cliente usa a interface Player, mas o Adapter traduz para o método playMP3 da classe existente.

### Quando usar

- Quando você precisa integrar sistemas legados com novos sistemas.

- Quando classes têm interfaces diferentes, mas precisam trabalhar juntas.

- Quando deseja reaproveitar código existente sem modificá-lo.

### Vantagens

- Permite integração de sistemas incompatíveis.

- Facilita reuso de código legado.

- Promove baixo acoplamento.

- Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

- Pode adicionar complexidade extra.

- Se usado em excesso, pode gerar muitos adaptadores e dificultar manutenção.

- Pode mascarar problemas de design, em vez de resolvê-los.

---

# Bridge

---

# Composite

O Composite é um padrão de projeto estrutural que permite tratar objetos individuais e composições de objetos de forma uniforme. Ele organiza objetos em uma estrutura hierárquica em árvore, onde tanto elementos simples quanto compostos podem ser manipulados da mesma maneira.

### Características principais

Estrutura em árvore (componentes e subcomponentes).

Permite que clientes tratem objetos simples e compostos de forma igual.

Facilita a recursividade em operações sobre coleções de objetos.

Promove transparência: o cliente não precisa saber se está lidando com um objeto simples ou composto.

### Exemplo prático (Java)
```java
// Componente base
interface Arquivo {
    void mostrar();
}

// Folha
class ArquivoTexto implements Arquivo {
    private String nome;
    public ArquivoTexto(String nome) { this.nome = nome; }
    public void mostrar() { System.out.println("Arquivo de texto: " + nome); }
}

// Composto
class Pasta implements Arquivo {
    private String nome;
    private List<Arquivo> arquivos = new ArrayList<>();

    public Pasta(String nome) { this.nome = nome; }

    public void adicionar(Arquivo arquivo) { arquivos.add(arquivo); }

    public void mostrar() {
        System.out.println("Pasta: " + nome);
        for (Arquivo arquivo : arquivos) {
            arquivo.mostrar();
        }
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        ArquivoTexto doc1 = new ArquivoTexto("relatorio.txt");
        ArquivoTexto doc2 = new ArquivoTexto("dados.csv");

        Pasta pasta = new Pasta("Documentos");
        pasta.adicionar(doc1);
        pasta.adicionar(doc2);

        pasta.mostrar();
    }
}
```

Aqui, tanto ArquivoTexto (folha) quanto Pasta (composto) implementam a mesma interface Arquivo, permitindo tratamento uniforme.

### Quando usar

Quando objetos precisam ser organizados em estruturas hierárquicas.

Quando clientes devem manipular objetos simples e compostos da mesma forma.

Em sistemas que lidam com coleções recursivas (menus, arquivos, gráficos).

### Vantagens

Simplifica o código cliente (não precisa diferenciar entre simples e composto).

Facilita a implementação de estruturas recursivas.

Promove flexibilidade e extensibilidade.

Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

Pode tornar o sistema mais complexo se usado em cenários simples.

Dificulta impor restrições específicas (ex.: impedir certos tipos de objetos em compostos).

Pode gerar estruturas grandes e difíceis de depurar.

---

---

# Decorator

O Decorator é um padrão de projeto estrutural que permite adicionar responsabilidades ou funcionalidades a objetos dinamicamente, sem alterar sua classe original. Ele envolve “embrulhar” um objeto dentro de outro que adiciona novos comportamentos, mantendo a mesma interface.

### Características principais

- Adiciona funcionalidades em tempo de execução.

- Evita criar subclasses para cada variação de comportamento.

- Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

- Permite compor múltiplos decoradores em cadeia.

### Exemplo prático (Java)

```java
// Componente base
interface Notificador {
    void enviar(String mensagem);
}

// Implementação concreta
class NotificadorEmail implements Notificador {
    public void enviar(String mensagem) {
        System.out.println("Enviando email: " + mensagem);
    }
}

// Decorador abstrato
abstract class NotificadorDecorator implements Notificador {
    protected Notificador wrappee;

    public NotificadorDecorator(Notificador wrappee) {
        this.wrappee = wrappee;
    }

    public void enviar(String mensagem) {
        wrappee.enviar(mensagem);
    }
}

// Decoradores concretos
class NotificadorSMS extends NotificadorDecorator {
    public NotificadorSMS(Notificador wrappee) { super(wrappee); }

    public void enviar(String mensagem) {
        super.enviar(mensagem);
        System.out.println("Enviando SMS: " + mensagem);
    }
}

class NotificadorSlack extends NotificadorDecorator {
    public NotificadorSlack(Notificador wrappee) { super(wrappee); }

    public void enviar(String mensagem) {
        super.enviar(mensagem);
        System.out.println("Enviando mensagem no Slack: " + mensagem);
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Notificador notificador = new NotificadorSlack(
                                    new NotificadorSMS(
                                        new NotificadorEmail()));
        notificador.enviar("Relatório disponível!");
    }
}
```

Aqui, o objeto NotificadorEmail é decorado com SMS e Slack, adicionando funcionalidades sem alterar sua classe original.

### Quando usar

- Quando você precisa adicionar funcionalidades extras sem modificar a classe original.

- Quando deseja combinar diferentes comportamentos de forma flexível.

- Quando quer evitar explosão de subclasses para cada variação de comportamento.

### Vantagens

- Extensão dinâmica de funcionalidades.

- Promove baixo acoplamento e alta flexibilidade.

- Evita duplicação de código em subclasses.

- Permite composição de múltiplos decoradores.

### Desvantagens

- Pode gerar muitas classes extras.

- Cadeias de decoradores podem ser difíceis de depurar.

- Exige disciplina para manter o código legível.

---

# Facade

O Facade é um padrão de projeto estrutural que fornece uma interface simplificada e unificada para um conjunto de classes ou subsistemas complexos. Em vez de o cliente interagir diretamente com múltiplas classes e métodos, ele acessa tudo por meio de uma fachada que centraliza e organiza as chamadas.


### Características principais

- Cria uma camada de abstração sobre sistemas complexos.

- Simplifica o uso de bibliotecas ou subsistemas.

- Reduz o acoplamento entre cliente e componentes internos.

- Não impede o acesso direto às classes internas, apenas oferece uma alternativa mais simples.

### Exemplo prático (Java)
```java
// Subsistema complexo
class SistemaPagamento {
    void processarPagamento() { System.out.println("Processando pagamento..."); }
}

class SistemaEstoque {
    void atualizarEstoque() { System.out.println("Atualizando estoque..."); }
}

class SistemaEntrega {
    void agendarEntrega() { System.out.println("Agendando entrega..."); }
}

// Facade
class LojaFacade {
    private SistemaPagamento pagamento = new SistemaPagamento();
    private SistemaEstoque estoque = new SistemaEstoque();
    private SistemaEntrega entrega = new SistemaEntrega();

    public void comprarProduto() {
        pagamento.processarPagamento();
        estoque.atualizarEstoque();
        entrega.agendarEntrega();
        System.out.println("Compra realizada com sucesso!");
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        LojaFacade loja = new LojaFacade();
        loja.comprarProduto();
    }
}
```
Aqui, o cliente interage apenas com LojaFacade, sem precisar conhecer os detalhes dos sistemas internos.

### Quando usar

Quando o sistema possui muitos subsistemas complexos.

Quando você deseja fornecer uma API simplificada para o cliente.

Quando quer reduzir o acoplamento entre cliente e classes internas.

Em integrações com bibliotecas externas que possuem muitas classes e métodos.

### Vantagens

Simplifica o uso de sistemas complexos.

Reduz dependências diretas entre cliente e subsistemas.

Promove organização e clareza no código.

Facilita manutenção e evolução do sistema.

### Desvantagens

Pode esconder funcionalidades importantes se a fachada for muito restritiva.

Adiciona uma camada extra que pode ser desnecessária em sistemas pequenos.

Se mal projetado, pode virar um ponto único de falha.

---

# Flyweight

---


# Composite

O Composite é um padrão de projeto estrutural que permite tratar objetos individuais e composições de objetos de forma uniforme. Ele organiza objetos em uma estrutura hierárquica em árvore, onde tanto elementos simples quanto compostos podem ser manipulados da mesma maneira.

### Características principais

Estrutura em árvore (componentes e subcomponentes).

Permite que clientes tratem objetos simples e compostos de forma igual.

Facilita a recursividade em operações sobre coleções de objetos.

Promove transparência: o cliente não precisa saber se está lidando com um objeto simples ou composto.

### Exemplo prático (Java)
```java
// Componente base
interface Arquivo {
    void mostrar();
}

// Folha
class ArquivoTexto implements Arquivo {
    private String nome;
    public ArquivoTexto(String nome) { this.nome = nome; }
    public void mostrar() { System.out.println("Arquivo de texto: " + nome); }
}

// Composto
class Pasta implements Arquivo {
    private String nome;
    private List<Arquivo> arquivos = new ArrayList<>();

    public Pasta(String nome) { this.nome = nome; }

    public void adicionar(Arquivo arquivo) { arquivos.add(arquivo); }

    public void mostrar() {
        System.out.println("Pasta: " + nome);
        for (Arquivo arquivo : arquivos) {
            arquivo.mostrar();
        }
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        ArquivoTexto doc1 = new ArquivoTexto("relatorio.txt");
        ArquivoTexto doc2 = new ArquivoTexto("dados.csv");

        Pasta pasta = new Pasta("Documentos");
        pasta.adicionar(doc1);
        pasta.adicionar(doc2);

        pasta.mostrar();
    }
}
```

Aqui, tanto ArquivoTexto (folha) quanto Pasta (composto) implementam a mesma interface Arquivo, permitindo tratamento uniforme.

### Quando usar

Quando objetos precisam ser organizados em estruturas hierárquicas.

Quando clientes devem manipular objetos simples e compostos da mesma forma.

Em sistemas que lidam com coleções recursivas (menus, arquivos, gráficos).

### Vantagens

Simplifica o código cliente (não precisa diferenciar entre simples e composto).

Facilita a implementação de estruturas recursivas.

Promove flexibilidade e extensibilidade.

Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

Pode tornar o sistema mais complexo se usado em cenários simples.

Dificulta impor restrições específicas (ex.: impedir certos tipos de objetos em compostos).

Pode gerar estruturas grandes e difíceis de depurar.

---

# Proxy




