# Lista de Exercícios — ISP (Princípio da Segregação de Interfaces)

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

**Instruções:**
- Os códigos estão em Java
- Tente resolver cada questão antes de consultar o [gabarito](Gabarito_Lista_ISP.md)

---

### Questão 1 - [título]
**Tópico:** [ ] · **Autor:** [ ]

<!-- enunciado -->

---

### Questão 2 - Só quero consultar o estoque!

**Tópicos:** Testabilidade, acoplamento, impacto de mudanças e relação entre ISP e SRP · **Autor:** Luiz Inácio

**Nível:** intermediário

<details>
<summary><b>O que estudar antes de resolver</b></summary>

Seções do [material de apoio](ISP_Material_de_apoio.pdf):

- **Exemplo 3 (o problema também é do cliente):** dependência de operações que não são utilizadas.
- **ISP × SRP:** diferenças entre os dois princípios.
- **Como reconhecer uma violação do ISP?:** identificação de dependências desnecessárias.
- **Benefícios da aplicação do ISP:** acoplamento, manutenção e testabilidade.

**Dica:** uma interface pode violar o ISP mesmo quando todas as suas operações são implementadas corretamente.

</details>

Uma loja virtual possui um sistema de gerenciamento de estoque que permite consultar a quantidade disponível de um produto, registrar entradas e registrar saídas.

Todas essas operações são implementadas corretamente pelo sistema. Entretanto, a classe `VerificadorDeEstoque`, responsável por verificar se existe quantidade suficiente para atender a um pedido, utiliza apenas uma delas.

```java
public interface Estoque {
    int consultarQuantidade(String produto);
    void registrarEntrada(String produto, int quantidade);
    void registrarSaida(String produto, int quantidade);
}

public class VerificadorDeEstoque {
    private final Estoque estoque;

    public VerificadorDeEstoque(Estoque estoque) {
        this.estoque = estoque;
    }

    public boolean podeAtender(String produto, int quantidade) {
        return estoque.consultarQuantidade(produto) >= quantidade;
    }
}
```

Para testar a classe sem depender do estoque real, um desenvolvedor criou a seguinte implementação fake:

```java
public class EstoqueFake implements Estoque {

    @Override
    public int consultarQuantidade(String produto) {
        return 10;
    }

    @Override
    public void registrarEntrada(String produto, int quantidade) {
        // Não utilizado no teste
    }

    @Override
    public void registrarSaida(String produto, int quantidade) {
        // Não utilizado no teste
    }
}

public class Main {
    public static void main(String[] args) {
        VerificadorDeEstoque verificador =
            new VerificadorDeEstoque(new EstoqueFake());

        System.out.println(verificador.podeAtender("Teclado", 5));
        System.out.println(verificador.podeAtender("Teclado", 15));
    }
}
```

**Responda:**

1. Qual será a saída do programa? Mesmo funcionando corretamente, existe uma violação do ISP? Justifique.
2. Por que a classe `EstoqueFake` precisa implementar métodos que não são necessários para o teste?
3. Imagine que a operação `registrarEntrada` passe a exigir também o nome do fornecedor como parâmetro. Essa alteração afetaria a classe `EstoqueFake`, mesmo que o teste não utilize essa operação? Explique a relação desse problema com o acoplamento.
4. Refatore o código aplicando ISP, mantendo as funcionalidades do estoque. Depois, demonstre como o teste poderia ser realizado utilizando uma expressão lambda, sem precisar da classe `EstoqueFake`.
5. Um desenvolvedor afirma que, como a classe `VerificadorDeEstoque` possui apenas uma responsabilidade, ela já respeita tanto o SRP quanto o ISP. Você concorda? Justifique diferenciando os dois princípios.

---

### Questão 3 - Quem atende na monitoria?
**Tópicos:** Interface inchada, relação com o LSP, segregação por cliente e excesso de interfaces · **Autor:** João Victor

**Nível:** intermediário

<details>
<summary><b>O que estudar antes de resolver</b></summary>

Seções do [material de apoio](ISP_Material_de_apoio.pdf):

- **Exemplo 2 (impressora multifuncional):** métodos que uma classe é obrigada a ter.
- **Exemplo 3 (o problema também é do cliente):** como desenhar a interface a partir de quem usa.
- **Relação com outros princípios:** o que liga o ISP ao LSP.
- **Cuidados (o que costuma confundir):** releia os quatro.

**Dica:** antes de criar as interfaces, liste o que cada **cliente** do código chama.

</details>

O sistema da monitoria tem três tipos de usuário (aluno, monitor e coordenador), e todos implementam a mesma interface:

```java
public interface UsuarioDaMonitoria {
    String getNome();
    void pedirAjuda(String duvida);
    void assumirPedido(String duvida);
    void concluirPedido(String duvida);
    void gerarRelatorio();
}

public class Aluno implements UsuarioDaMonitoria {
    private final String nome;

    public Aluno(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
    public void assumirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void concluirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void gerarRelatorio() { }
}

//monitor também cursa disciplinas, então também pode pedir ajuda
public class Monitor implements UsuarioDaMonitoria {
    private final String nome;

    public Monitor(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
    public void assumirPedido(String duvida) { System.out.println(nome + " assumiu: " + duvida); }
    public void concluirPedido(String duvida) { System.out.println(nome + " concluiu: " + duvida); }
    public void gerarRelatorio() { }
}

public class Coordenador implements UsuarioDaMonitoria {
    private final String nome;

    public Coordenador(String nome) { this.nome = nome; }

    public String getNome() { return nome; }
    public void pedirAjuda(String duvida) { throw new UnsupportedOperationException(); }
    public void assumirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void concluirPedido(String duvida) { throw new UnsupportedOperationException(); }
    public void gerarRelatorio() { System.out.println("Relatório gerado por " + nome); }
}

public class Distribuidor {
    public void distribuir(List<UsuarioDaMonitoria> equipe, List<String> duvidas) {
        for (int i = 0; i < duvidas.size(); i++) {
            equipe.get(i % equipe.size()).assumirPedido(duvidas.get(i));
        }
    }
}

public class Main {
    public static void main(String[] args) {
        new Distribuidor().distribuir(
            List.of(new Monitor("Luan Santana"), new Coordenador("Soso careca")),
            List.of("Herança", "Interfaces", "Generics"));
    }
}
```

**Responda:**
1. O que acontece quando o programa é executado? Quantas dúvidas são assumidas?
2. Quais métodos cada classe é obrigada a implementar sem que façam sentido para ela? Qual outro princípio SOLID isso acaba violando no `Distribuidor`?
3. Um colega sugere manter a interface única e transformar os métodos problemáticos em métodos `default` que lançam `UnsupportedOperationException`. Isso resolve o problema?
4. Refatore o código aplicando ISP. Depois da refatoração, o que acontece se alguém tentar passar um `Coordenador` para o `Distribuidor`?
5. Outro colega propõe uma interface para cada método, separando inclusive `assumirPedido` de `concluirPedido`. Você concorda?

---
