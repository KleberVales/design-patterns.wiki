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

# Refatorar para:

Quando identificamos code smells como if/else gigante, switch por tipo ou God Class, podemos aplicar Design Patterns para tornar o código mais limpo, flexível e extensível.
Aqui estão quatro padrões muito úteis nesse contexto:

### Refatorar para Strategy

- Problema resolvido:

   - Condicionais extensas (if/else ou switch) para escolher algoritmos ou comportamentos.

- Solução:

   - Encapsular cada algoritmo em uma classe separada.

   - O cliente escolhe dinamicamente qual estratégia usar.

- Exemplo:

   - Cálculo de frete, imposto ou desconto.

   - Cada regra vira uma estratégia (FreteNormal, FreteExpresso, etc.).

### Refatorar para State

- Problema resolvido:

   - Objetos que mudam de comportamento dependendo de seu estado interno.

   - Muitos if/else verificando estados.

- Solução:

   - Encapsular cada estado em uma classe distinta.

   - O objeto delega o comportamento ao estado atual.

- Exemplo:

   - Caixa eletrônico (EstadoDisponivel, EstadoSemSaldo, EstadoBloqueado).

   - Player de mídia (Play, Pause, Stop).

### Refatorar para Factory (Factory Method ou Abstract Factory)

- Problema resolvido:

   - Criação de objetos com base em condicionais ou switch.

   - Código cliente acoplado a classes concretas.

- Solução:

   - Delegar a criação de objetos para fábricas especializadas.

   - Facilita extensão sem alterar código existente.

- Exemplo:

   - Criar diferentes tipos de documentos (PDF, Word, Excel).

   - Criar diferentes famílias de objetos (GUI para Windows, Mac, Linux).

### Refatorar para Decorator

- Problema resolvido:

   - Classe “inchada” com múltiplas responsabilidades ou variações de comportamento.

   - Explosão de subclasses para cada combinação de funcionalidades.

- Solução:

   - Adicionar responsabilidades dinamicamente, “embrulhando” objetos em decoradores.

   - Evita modificar a classe original.

- Exemplo:

   - Notificação (Email, SMS, Slack) adicionada dinamicamente.

   - Streams de I/O em Java (BufferedReader, DataInputStream).





