# Gabarito — Lista de Exercícios — ISP

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

> A numeração segue a **[Lista de Exercícios - ISP](Lista_ISP.md)**. As respostas são sugestões: outras soluções podem estar corretas, desde que nenhum cliente dependa de métodos que não usa.

---

### Questão 1 - [título]
**Autor:** [ ]

<!-- resposta -->

---

### Questão 2 - Só quero consultar o estoque!
**Autor:** Luiz Inácio

**1.** A saída do programa será:

```text
true
false
```

Mesmo funcionando corretamente, o código viola o **ISP**, pois a classe `VerificadorDeEstoque` depende dos métodos `registrarEntrada` e `registrarSaida`, mesmo utilizando apenas `consultarQuantidade`.

**2.** Porque, ao implementar a interface `Estoque`, a classe `EstoqueFake` é obrigada a implementar todos os seus métodos, mesmo que apenas um deles seja necessário para o teste.

**3.** Sim. A classe `EstoqueFake` teria que atualizar a assinatura do método `registrarEntrada` para continuar compilando. Isso mostra que o acoplamento desnecessário faz com que mudanças em uma operação afetem classes que nem sequer a utilizam.

**4.** Uma solução é separar as operações de consulta das operações de movimentação do estoque:

```java
public interface ConsultaEstoque {
    int consultarQuantidade(String produto);
}

public interface MovimentacaoEstoque {
    void registrarEntrada(String produto, int quantidade);
    void registrarSaida(String produto, int quantidade);
}

public class VerificadorDeEstoque {
    private final ConsultaEstoque estoque;

    public VerificadorDeEstoque(ConsultaEstoque estoque) {
        this.estoque = estoque;
    }

    public boolean podeAtender(String produto, int quantidade) {
        return estoque.consultarQuantidade(produto) >= quantidade;
    }
}

public class Main {
    public static void main(String[] args) {
        VerificadorDeEstoque verificador =
            new VerificadorDeEstoque(produto -> 10);

        System.out.println(verificador.podeAtender("Teclado", 5));
        System.out.println(verificador.podeAtender("Teclado", 15));
    }
}
```

Como `ConsultaEstoque` possui apenas um método abstrato, podemos utilizar uma expressão lambda no teste, eliminando a necessidade da classe `EstoqueFake`. O estoque real pode implementar as duas interfaces, mantendo todas as suas funcionalidades.

**5.** Não. O **SRP** está relacionado aos motivos que uma classe tem para mudar, enquanto o **ISP** está relacionado às operações das quais um cliente depende.

A classe `VerificadorDeEstoque` possui uma única responsabilidade, mas depende de métodos que não utiliza. Portanto, nesse exemplo, ela respeita o SRP, mas viola o ISP.

---

### Questão 3 - Quem atende na monitoria?
**Autor:** João Victor

**1.** Apenas **uma** dúvida é assumida. O programa imprime `Lia assumiu: Herança` e, na segunda volta, chama `assumirPedido` no coordenador, que lança `UnsupportedOperationException`. As dúvidas “Interfaces” e “Generics” ficam sem ninguém.

**2.**
- `Aluno`: `assumirPedido`, `concluirPedido` e `gerarRelatorio`.
- `Monitor`: `gerarRelatorio`.
- `Coordenador`: `pedirAjuda`, `assumirPedido` e `concluirPedido`.

Isso acaba violando o **LSP**: o `Distribuidor` espera que qualquer `UsuarioDaMonitoria` consiga assumir um pedido, e o coordenador não pode substituir um monitor sem quebrar o programa. Os corpos vazios de `gerarRelatorio` são piores de perceber, porque não lançam nada: simplesmente não acontece.

**3.** Não. As classes ficam menores, mas continuam **prometendo** o que não fazem. O `Distribuidor` ainda aceita um `Coordenador`, o código compila e a exceção continua aparecendo só na execução.

**4.** Uma solução é criar uma interface para cada papel:

```java
public interface Solicitante {
    void pedirAjuda(String duvida);
}

public interface Atendente {
    void assumirPedido(String duvida);
    void concluirPedido(String duvida);
}

public interface EmissorDeRelatorio {
    void gerarRelatorio();
}

public class Aluno implements Solicitante {
    private final String nome;

    public Aluno(String nome) { this.nome = nome; }

    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
}

public class Monitor implements Solicitante, Atendente {
    private final String nome;

    public Monitor(String nome) { this.nome = nome; }

    public void pedirAjuda(String duvida) { System.out.println(nome + " pediu ajuda: " + duvida); }
    public void assumirPedido(String duvida) { System.out.println(nome + " assumiu: " + duvida); }
    public void concluirPedido(String duvida) { System.out.println(nome + " concluiu: " + duvida); }
}

public class Coordenador implements EmissorDeRelatorio {
    private final String nome;

    public Coordenador(String nome) { this.nome = nome; }

    public void gerarRelatorio() { System.out.println("Relatório gerado por " + nome); }
}

//o cliente pede só o que usa
public class Distribuidor {
    public void distribuir(List<Atendente> equipe, List<String> duvidas) {
        for (int i = 0; i < duvidas.size(); i++) {
            equipe.get(i % equipe.size()).assumirPedido(duvidas.get(i));
        }
    }
}

public class Main {
    public static void main(String[] args) {
        new Distribuidor().distribuir(
            List.of(new Monitor("Lia"), new Monitor("Davi")),
            List.of("Herança", "Interfaces", "Generics"));
    }
}
```

O método `getNome` saiu das interfaces porque nenhum cliente o chamava. Passar um `Coordenador` para o `Distribuidor` agora é um **erro de compilação**: o problema aparece antes de o programa rodar.

**5.** Não. Quem assume um pedido é quem depois o conclui: os dois métodos são usados juntos, pelo mesmo tipo de usuário, e formam um único papel (`Atendente`). Separar só criaria interfaces que sempre andam juntas. O ISP pede interfaces **coesas** e voltadas ao cliente, não interfaces de um método só.

---
