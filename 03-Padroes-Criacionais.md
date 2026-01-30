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


# Abstract Factory


# Builder


# Prototype