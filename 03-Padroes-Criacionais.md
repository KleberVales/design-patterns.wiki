# Singleton

O Singleton é um padrão de projeto criacional que garante que uma classe tenha apenas uma instância em todo o sistema e fornece um ponto global de acesso a ela. É muito usado quando precisamos de um objeto único e compartilhado para coordenar ações em um sistema.

### Características principais

- **Instância única:** apenas um objeto da classe é criado.

- **Acesso global:** fornece um método estático para recuperar essa instância.

- **Controle centralizado:** útil para gerenciar recursos compartilhados.

### Exemplo prático (Java)

```java

public class Configuracao {
    private static Configuracao instancia;

    private Configuracao() {
        // construtor privado impede instâncias externas
    }

    public static Configuracao getInstancia() {
        if (instancia == null) {
            instancia = new Configuracao();
        }
        return instancia;
    }
}

```

Uso:
```java
Configuracao config = Configuracao.getInstancia();
```

### Quando usar

- Gerenciamento de configurações globais.

- Logs centralizados.

- Conexões com banco de dados (quando apenas uma é necessária).

- Gerenciamento de recursos compartilhados (ex.: cache).

### Vantagens

- Controle centralizado de recursos.

- Evita múltiplas instâncias desnecessárias.

- Facilita acesso global a uma instância única.

### Desvantagens

- Pode se tornar um anti-pattern se usado em excesso.

- Dificulta testes unitários (instância global pode gerar dependência oculta).

- Viola o princípio de responsabilidade única (SRP) se acumular muitas funções.

- Pode introduzir estado global, tornando o sistema menos previsível.


# Factory Method

O Factory Method é um padrão de projeto criacional que define uma interface para criar objetos, mas permite que subclasses decidam qual classe concreta instanciar.
Em vez de instanciar objetos diretamente com new, o Factory Method delega a responsabilidade da criação para métodos especializados, promovendo desacoplamento e flexibilidade.

### Características principais

- Criação de objetos é delegada a subclasses.

- Evita dependência direta de classes concretas.

- Facilita a extensão do sistema sem modificar código existente.

### Exemplo prático (Java)

```java

// Produto
interface Documento {
    void abrir();
}

// Implementações concretas
class PDFDocumento implements Documento {
    public void abrir() { System.out.println("Abrindo PDF..."); }
}

class WordDocumento implements Documento {
    public void abrir() { System.out.println("Abrindo Word..."); }
}

// Criador
abstract class CriadorDocumento {
    abstract Documento criarDocumento();
}

// Subclasses concretas
class CriadorPDF extends CriadorDocumento {
    Documento criarDocumento() { return new PDFDocumento(); }
}

class CriadorWord extends CriadorDocumento {
    Documento criarDocumento() { return new WordDocumento(); }
}

// Uso
public class Main {
    public static void main(String[] args) {
        CriadorDocumento criador = new CriadorPDF();
        Documento doc = criador.criarDocumento();
        doc.abrir(); // "Abrindo PDF..."
    }
}


```

Aqui, o cliente não precisa saber qual classe concreta está sendo criada, apenas usa a interface Documento.

### Quando usar

- Quando o sistema precisa ser independente das classes concretas que cria.

- Quando há necessidade de extender facilmente o sistema com novos tipos de objetos.

- Quando diferentes subclasses devem decidir qual objeto instanciar.

### Vantagens

- Promove desacoplamento entre criador e produto.

- Facilita a extensão do sistema sem alterar código existente.

- Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

- Pode aumentar a complexidade do código (mais classes e hierarquias).

- Em sistemas pequenos, pode ser exagero usar Factory Method.

- Requer maior planejamento inicial para definir interfaces e hierarquias.


# Abstract Factory

O Abstract Factory é um padrão de projeto criacional que fornece uma interface para criar famílias de objetos relacionados sem especificar suas classes concretas. Em vez de instanciar diretamente, o cliente usa uma fábrica abstrata que delega a criação para fábricas concretas, garantindo consistência entre os objetos produzidos.

### Características principais

- Cria conjuntos de objetos compatíveis (famílias).

- O cliente não precisa conhecer as classes concretas.

- Promove desacoplamento entre código cliente e implementação.

- Facilita a substituição de famílias inteiras de objetos.

### Exemplo prático (Java)

```java

// Produtos
interface Botao {
    void render();
}
interface Menu {
    void render();
}

// Implementações concretas
class BotaoWindows implements Botao {
    public void render() { System.out.println("Renderizando botão estilo Windows"); }
}
class MenuWindows implements Menu {
    public void render() { System.out.println("Renderizando menu estilo Windows"); }
}

class BotaoMac implements Botao {
    public void render() { System.out.println("Renderizando botão estilo Mac"); }
}
class MenuMac implements Menu {
    public void render() { System.out.println("Renderizando menu estilo Mac"); }
}

// Fábrica abstrata
interface GUIFactory {
    Botao criarBotao();
    Menu criarMenu();
}

// Fábricas concretas
class WindowsFactory implements GUIFactory {
    public Botao criarBotao() { return new BotaoWindows(); }
    public Menu criarMenu() { return new MenuWindows(); }
}

class MacFactory implements GUIFactory {
    public Botao criarBotao() { return new BotaoMac(); }
    public Menu criarMenu() { return new MenuMac(); }
}

// Uso
public class Main {
    public static void main(String[] args) {
        GUIFactory factory = new WindowsFactory(); // ou MacFactory
        Botao botao = factory.criarBotao();
        Menu menu = factory.criarMenu();
        botao.render();
        menu.render();
    }
}

```

Aqui, o cliente pode trocar toda a família de objetos (Windows ou Mac) sem alterar sua lógica.

### Quando usar

- Quando o sistema precisa ser independente da criação de famílias de objetos.

- Quando objetos devem ser compatíveis entre si (ex.: botões e menus de uma mesma interface gráfica).

- Quando é necessário trocar facilmente entre diferentes implementações.

### Vantagens

- Garante consistência entre objetos relacionados.

- Promove desacoplamento entre cliente e classes concretas.

- Facilita a extensão para novas famílias de produtos.

- Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

- Pode aumentar a complexidade do código (muitas interfaces e classes).

- Em sistemas pequenos, pode ser exagero usar Abstract Factory.

- Requer maior planejamento inicial para definir famílias de objetos.

# Builder

O Builder é um padrão de projeto criacional que separa a construção de um objeto complexo da sua representação final.
Ele permite criar diferentes representações de um mesmo objeto passo a passo, sem precisar de múltiplos construtores sobrecarregados ou código confuso.

### Características principais

- Foca na construção gradual de objetos.

- Separa a lógica de montagem da lógica de uso.

- Permite criar diferentes versões de um objeto usando o mesmo processo.

- Facilita a leitura e manutenção do código.

### Exemplo prático (Java)

```java
// Produto complexo
class Pizza {
    private String massa;
    private String molho;
    private String recheio;

    public void setMassa(String massa) { this.massa = massa; }
    public void setMolho(String molho) { this.molho = molho; }
    public void setRecheio(String recheio) { this.recheio = recheio; }

    public void mostrar() {
        System.out.println("Pizza com " + massa + ", " + molho + " e " + recheio);
    }
}

// Builder
class PizzaBuilder {
    private Pizza pizza = new Pizza();

    public PizzaBuilder massa(String massa) {
        pizza.setMassa(massa);
        return this;
    }

    public PizzaBuilder molho(String molho) {
        pizza.setMolho(molho);
        return this;
    }

    public PizzaBuilder recheio(String recheio) {
        pizza.setRecheio(recheio);
        return this;
    }

    public Pizza build() {
        return pizza;
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Pizza pizza = new PizzaBuilder()
                        .massa("fina")
                        .molho("tomate")
                        .recheio("queijo e presunto")
                        .build();
        pizza.mostrar();
    }
}
```

Aqui, o objeto Pizza é construído passo a passo de forma clara e flexível.

### Quando usar

- Quando o objeto tem muitos atributos opcionais.

- Quando há necessidade de criar diferentes versões de um mesmo objeto.

- Quando o processo de construção é complexo e precisa ser separado da lógica de uso.

### Vantagens

- Código mais limpo e legível.

- Evita construtores longos e confusos.

- Facilita a criação de diferentes representações de um objeto.

- Segue o princípio de responsabilidade única (SRP).

### Desvantagens

- Pode adicionar complexidade extra em objetos simples.

- Requer mais classes (produto + builder).

- Em sistemas pequenos, pode ser considerado exagero.


# Prototype

O Prototype é um padrão de projeto criacional que permite criar novos objetos a partir da clonagem de uma instância existente.
Em vez de instanciar diretamente via new, o Prototype utiliza um método de cópia (clone) para gerar objetos semelhantes, reduzindo a complexidade da criação.

### Características principais

- Criação de objetos baseada em cópia de instâncias existentes.

- Útil quando a criação direta é custosa ou complexa.

- Permite criar objetos sem depender de suas classes concretas.

- Facilita a criação de variações de objetos sem precisar de múltiplos construtores.

### Exemplo prático (Java)

```java

// Interface Prototype
interface Documento extends Cloneable {
    Documento clone();
}

// Implementação concreta
class Relatorio implements Documento {
    private String conteudo;

    public Relatorio(String conteudo) {
        this.conteudo = conteudo;
    }

    @Override
    public Documento clone() {
        return new Relatorio(this.conteudo);
    }

    public void mostrar() {
        System.out.println("Relatório: " + conteudo);
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Relatorio original = new Relatorio("Dados financeiros");
        Relatorio copia = (Relatorio) original.clone();

        original.mostrar(); // Relatório: Dados financeiros
        copia.mostrar();    // Relatório: Dados financeiros
    }
}

```

Aqui, o objeto Relatorio é duplicado sem precisar recriar manualmente todos os atributos.

### Quando usar

- Quando a criação de objetos é cara em termos de recursos (tempo, memória).

- Quando objetos possuem configurações complexas que não devem ser repetidas manualmente.

- Quando é necessário criar múltiplas cópias de objetos semelhantes.

- Quando se deseja desacoplar o código da lógica de instanciamento.

### Vantagens

- Reduz custo de criação de objetos complexos.

- Facilita a duplicação de objetos configurados.

- Promove flexibilidade ao criar novas instâncias.

- Evita dependência direta de classes concretas.

### Desvantagens

- Pode ser difícil implementar clonagem profunda (quando objetos possuem referências internas).

- Requer cuidado para não duplicar estados indesejados.

- Pode adicionar complexidade em sistemas simples.





