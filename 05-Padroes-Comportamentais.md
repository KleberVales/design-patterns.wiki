# Strategy

O Strategy é um padrão de projeto comportamental que define uma família de algoritmos e permite que eles sejam intercambiáveis dinamicamente. Em vez de implementar diretamente um algoritmo dentro de uma classe, o Strategy encapsula cada algoritmo em sua própria classe, permitindo que o cliente escolha qual usar em tempo de execução.

### Características principais

- Encapsula algoritmos em classes separadas.

- Permite trocar o comportamento de forma flexível.

- Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

- Reduz duplicação de código e melhora a organização.

### Exemplo prático (Java)
```java
// Interface Strategy
interface Frete {
    double calcular(double valor);
}

// Estratégias concretas
class FreteNormal implements Frete {
    public double calcular(double valor) {
        return valor * 0.10; // 10% do valor
    }
}

class FreteExpresso implements Frete {
    public double calcular(double valor) {
        return valor * 0.20; // 20% do valor
    }
}

class FretePromocional implements Frete {
    public double calcular(double valor) {
        return valor * 0.05; // 5% do valor
    }
}

// Contexto
class Pedido {
    private Frete estrategiaFrete;

    public Pedido(Frete estrategiaFrete) {
        this.estrategiaFrete = estrategiaFrete;
    }

    public double calcularFrete(double valor) {
        return estrategiaFrete.calcular(valor);
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Pedido pedido = new Pedido(new FreteExpresso());
        System.out.println("Frete: " + pedido.calcularFrete(100.0));
    }
}
```

Aqui, o cliente pode escolher entre diferentes estratégias de cálculo de frete sem alterar a lógica da classe Pedido.

### Quando usar

- Quando existem múltiplos algoritmos para resolver o mesmo problema.

- Quando você deseja trocar o comportamento em tempo de execução.

- Quando quer evitar condicionais complexas (if/else ou switch) para escolher algoritmos.

### Vantagens

Facilita a extensão com novos algoritmos.

Promove baixo acoplamento entre contexto e algoritmos.

Substitui condicionais por polimorfismo.

Torna o código mais organizado e legível.

### Desvantagens

Pode gerar muitas classes extras (uma para cada estratégia).

Requer que o cliente conheça as estratégias disponíveis.

Em casos simples, pode ser considerado complexidade desnecessária.

---

# Template Method

O Template Method é um padrão de projeto comportamental que define o esqueleto de um algoritmo em um método, deixando que subclasses implementem etapas específicas sem alterar a estrutura geral. Em outras palavras, ele estabelece um modelo fixo de execução, mas permite que partes do processo sejam personalizadas.

### Características principais

Define a estrutura de um algoritmo em uma classe abstrata.

Permite que subclasses sobrescrevam etapas específicas.

Garante consistência no fluxo, mas com flexibilidade nos detalhes.

Segue o princípio Hollywood: “Don’t call us, we’ll call you” (o método abstrato chama as implementações concretas).

### Quando usar

Quando algoritmos possuem estrutura fixa, mas algumas etapas variam.

Quando deseja reutilizar código comum e permitir personalização em pontos específicos.

Em sistemas que precisam de consistência no fluxo, mas flexibilidade nos detalhes.

---

# State

O State é um padrão de projeto comportamental que permite que um objeto altere seu comportamento quando seu estado interno muda.
Em vez de usar condicionais (if/else ou switch) para verificar o estado, o padrão encapsula cada estado em uma classe separada, tornando o código mais organizado e flexível.

### Características principais

Encapsula estados em classes distintas.

O objeto principal delega o comportamento para o estado atual.

Facilita a mudança dinâmica de comportamento.

Elimina condicionais complexas baseadas em estado.

### Quando usar

Quando um objeto precisa mudar de comportamento dependendo de seu estado interno.

Quando há muitos condicionais verificando estados.

Em sistemas que possuem máquinas de estados (ex.: semáforos, caixas eletrônicos, jogos).

---


# Observer

O Observer é um padrão de projeto comportamental que define uma dependência um-para-muitos entre objetos.
Quando um objeto (o sujeito) muda de estado, todos os seus observadores são automaticamente notificados e atualizados.
É muito usado em sistemas de eventos e notificações.

### Características principais

Relacionamento um-para-muitos.

Observadores se registram no sujeito para receber atualizações.

Promove desacoplamento: o sujeito não precisa conhecer os detalhes dos observadores.

Facilita a implementação de sistemas reativos.

### Exemplo prático (Java)
```java
// Interface Observer
interface Observer {
    void atualizar(String mensagem);
}

// Sujeito
class Canal {
    private List<Observer> inscritos = new ArrayList<>();

    public void adicionarInscrito(Observer o) { inscritos.add(o); }
    public void removerInscrito(Observer o) { inscritos.remove(o); }

    public void publicarVideo(String titulo) {
        System.out.println("Novo vídeo publicado: " + titulo);
        notificarInscritos("Assista agora: " + titulo);
    }

    private void notificarInscritos(String mensagem) {
        for (Observer o : inscritos) {
            o.atualizar(mensagem);
        }
    }
}

// Observadores concretos
class Usuario implements Observer {
    private String nome;
    public Usuario(String nome) { this.nome = nome; }

    public void atualizar(String mensagem) {
        System.out.println(nome + " recebeu notificação: " + mensagem);
    }
}

// Uso
public class Main {
    public static void main(String[] args) {
        Canal canal = new Canal();
        Usuario u1 = new Usuario("Alice");
        Usuario u2 = new Usuario("Bob");

        canal.adicionarInscrito(u1);
        canal.adicionarInscrito(u2);

        canal.publicarVideo("Design Patterns em Java");
    }
}
```

Aqui, o Canal é o sujeito e os Usuarios são observadores que recebem notificações automaticamente.

### Quando usar

Quando múltiplos objetos precisam ser notificados sobre mudanças em outro objeto.

Em sistemas de eventos, notificações ou assinaturas.

Em GUIs, quando elementos precisam reagir a mudanças de estado.

Em sistemas distribuídos que exigem atualizações em tempo real.

### Vantagens

Promove baixo acoplamento entre sujeito e observadores.

Facilita a implementação de sistemas reativos e dinâmicos.

Permite adicionar/remover observadores sem alterar o sujeito.

Segue o princípio Open/Closed (aberto para extensão, fechado para modificação).

### Desvantagens

Pode gerar muitos observadores, dificultando controle e performance.

Notificações em cascata podem ser difíceis de depurar.

Se não houver gerenciamento adequado, pode causar problemas de memória (ex.: observadores não removidos).

---

# Mediator

---

# Command

O Command é um padrão de projeto comportamental que encapsula uma solicitação como um objeto. Isso permite que você parametrize métodos com diferentes comandos, coloque comandos em filas, registre operações para desfazer (undo) e mantenha histórico de ações. Em resumo: ele transforma uma ação em um objeto independente.

### Características principais

Encapsula uma ação em um objeto.

Permite implementar fila de comandos, histórico e desfazer/refazer.

Desacopla o emissor da solicitação do executor da ação.

Facilita a extensão e reutilização de operações.

### Quando usar

Quando você precisa desacoplar o solicitante da ação do executor.

Quando deseja implementar histórico de operações (ex.: undo/redo).

Quando precisa de filas de comandos ou execução programada.

Quando quer tratar ações como objetos independentes.


---


# Chain of Responsibility

---



---

# Iterator

---

# Memento

---

# Interpreter

---

# Visitor





