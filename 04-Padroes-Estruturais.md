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

# Facade

# Composite

# Proxy
