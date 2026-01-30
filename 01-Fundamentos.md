# O que são Design Patterns

Design Patterns (ou Padrões de Projeto) são soluções reutilizáveis e testadas para problemas recorrentes no desenvolvimento de software. Eles não são código pronto, mas sim modelos conceituais que orientam como estruturar classes, objetos e interações de forma eficiente e organizada.

Design Patterns são como “receitas” para problemas de design de software. Eles não substituem a criatividade do desenvolvedor, mas fornecem ferramentas conceituais que aumentam a qualidade e a robustez das aplicações.

# Quando usar × quando NÃO usar

### Quando usar

**Problemas recorrentes:** quando você enfrenta um desafio já conhecido no design de software (ex.: criação de objetos complexos, comunicação entre módulos).

**Manutenção e escalabilidade:** em sistemas que precisam crescer e ser mantidos por diferentes equipes.

**Padronização:** quando é importante que todos os desenvolvedores falem a mesma “linguagem” de solução.

**Flexibilidade:** quando você quer desacoplar partes do sistema (ex.: usar Strategy para trocar algoritmos sem mexer no restante do código).

**Boas práticas:** para aplicar princípios como SOLID, DRY e baixo acoplamento.

**Documentação e comunicação:** facilita explicar soluções complexas de forma simples (“isso aqui é um Observer”).

### Quando NÃO usar

**Problemas simples:** aplicar um padrão em algo trivial pode complicar desnecessariamente.

**Overengineering:** usar padrões só para “mostrar conhecimento” sem necessidade real.

**Baixa complexidade:** em projetos pequenos ou scripts pontuais, padrões podem ser exagero.

**Falta de entendimento:** aplicar sem compreender o propósito pode gerar código confuso.

**Substituir lógica clara:** se uma solução direta é mais legível, não há motivo para usar um padrão.

**Uso forçado:** não é porque existe um padrão que ele precisa ser aplicado em todo projeto.


# Vantagens e desvantagens

### ✅ Vantagens

**Reutilização de soluções:** oferecem modelos prontos para problemas comuns, evitando reinventar a roda.

**Melhor comunicação:** criam uma linguagem universal entre desenvolvedores (“isso é um Observer”).

**Manutenção facilitada:** tornam o código mais organizado e fácil de evoluir.

**Flexibilidade e extensibilidade:** permitem trocar algoritmos ou componentes sem alterar toda a estrutura (Strategy, Factory).

**Boas práticas embutidas:** incentivam princípios como baixo acoplamento, alta coesão e SOLID.

**Documentação implícita:** ao usar um padrão conhecido, o código já carrega parte da explicação de como funciona.

### ❌ Desvantagens

**Complexidade desnecessária:** em projetos pequenos, podem complicar mais do que ajudar.

**Curva de aprendizado:** exige conhecimento prévio para aplicar corretamente.

**Risco de uso indevido:** aplicar padrões sem necessidade pode gerar overengineering.

**Código menos direto:** às vezes uma solução simples seria mais clara do que seguir um padrão.

**Dependência de abstrações:** muitos padrões criam camadas extras que podem impactar desempenho.

**Falsa sensação de “obrigatoriedade”:** alguns desenvolvedores acham que sempre precisam usar padrões, mesmo sem contexto.

# Overengineering

Overengineering acontece quando desenvolvedores aplicam soluções excessivamente complexas para problemas simples. No contexto de Design Patterns, significa usar padrões apenas por “status” ou hábito, sem necessidade real, tornando o sistema mais complicado do que deveria.


# Composition over Inheritance

Composition over Inheritance (Composição sobre Herança) é um princípio de design de software que recomenda priorizar a composição de objetos em vez de depender fortemente da herança de classes.
Em outras palavras: em vez de criar hierarquias complexas de classes, você constrói objetos combinando comportamentos de outros objetos.

### Por que usar

- **Flexibilidade:** composição permite trocar ou adicionar funcionalidades sem alterar toda a hierarquia.

- **Baixo acoplamento:** evita dependência rígida entre classes.

- **Reuso de código:** comportamentos podem ser reutilizados em diferentes contextos sem duplicação.

- **Escalabilidade:** facilita evoluir o sistema sem quebrar estruturas existentes.

- **Evita problemas da herança:** como hierarquias profundas, classes infladas e dificuldade de manutenção.

### Exemplos práticos

**Herança tradicional:**

```java
class Animal {
    void mover() { ... }
}

class Cachorro extends Animal {
    void latir() { ... }
}
```

**Composição:**

```java
class Movimento {
    void mover() { ... }
}

class Cachorro {
    private Movimento movimento = new Movimento();
    void latir() { ... }
    void mover() { movimento.mover(); }
}
```


# Programar para interfaces, não implementações

Esse princípio de design orientado a objetos recomenda que o código seja escrito dependendo de abstrações (interfaces) em vez de classes concretas.
Em termos simples: você deve projetar o sistema para trabalhar com contratos (o que uma classe deve fazer), e não com detalhes específicos de como ela faz.

### Por que usar

**Flexibilidade:** facilita trocar implementações sem alterar o restante do código.

**Desacoplamento:** reduz dependência direta entre módulos.

**Testabilidade:** permite usar mocks ou stubs em testes unitários.

**Extensibilidade:** novas funcionalidades podem ser adicionadas sem modificar código existente.

**Manutenção:** torna o sistema mais robusto a mudanças futuras.








