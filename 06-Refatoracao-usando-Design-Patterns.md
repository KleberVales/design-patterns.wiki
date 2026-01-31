# Identificação de Code Smells

Alguns problemas recorrentes em sistemas orientados a objetos podem ser resolvidos com Design Patterns. Entre os mais comuns estão:

### If/Else gigante

- Smell:

   - Código cheio de condicionais (if/else) para decidir qual comportamento executar.

   - Dificulta manutenção e extensão, pois cada novo caso exige alterar o bloco condicional.

- Exemplo:
```java
if (tipo.equals("PDF")) { ... }
else if (tipo.equals("WORD")) { ... }
else if (tipo.equals("EXCEL")) { ... }
```

- Refatoração com Design Patterns:

   - Strategy → encapsula cada comportamento em uma classe separada, eliminando condicionais.

   - Factory Method → delega a criação de objetos para subclasses, evitando if/else na instânciação.

### Switch por tipo

- Smell:

   - Uso de switch para decidir ações com base em um tipo ou código.

   - Viola o princípio Open/Closed (precisa alterar o código para adicionar novos tipos).

- Exemplo:
```java
switch (formaPagamento) {
    case "CARTAO": processarCartao(); break;
    case "PIX": processarPix(); break;
    case "BOLETO": processarBoleto(); break;
}
```

- Refatoração com Design Patterns:

   - Strategy → cada forma de pagamento vira uma estratégia independente.

   - State → útil quando o comportamento depende do estado interno do objeto.

   - Command → encapsula cada ação em um objeto, permitindo flexibilidade e histórico.


### God Class

- Smell:

   - Uma classe que concentra muitas responsabilidades (ex.: gerencia dados, lógica de negócio, interface, persistência).

   - Viola o princípio da Responsabilidade Única (SRP).

   - Dificulta testes, manutenção e evolução.

- Exemplo:
```java
class Sistema {
    void salvarBanco() { ... }
    void calcularRelatorio() { ... }
    void enviarEmail() { ... }
    void gerarPDF() { ... }
    // dezenas de métodos misturados
}
```

- Refatoração com Design Patterns:

   - Facade → cria uma interface simplificada para organizar subsistemas.

   - Observer → separa responsabilidades de notificação.

   - Decorator → adiciona funcionalidades sem inflar a classe principal.

   - Composite → organiza hierarquias complexas em estruturas mais claras.





