# Gabarito — Lista de Exercícios — ISP

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

> A numeração segue a **[Lista de Exercícios - ISP](Lista_ISP.md)**. As respostas são sugestões: outras soluções podem estar corretas, desde que nenhum cliente dependa de métodos que não usa.

---

### Questão 1 - Delivery de interfaces
**Autor:** Allan Guilherme
 
**1.**
 
| Classe | Chama | Depende sem usar |
|---|---|---|
| `PainelDaCozinha` | `getCodigo`, `marcarComoPronto` | `getStatus`, `confirmarEntrega`, `cancelar`, `calcularRepasse` |
| `AppDoEntregador` | `confirmarEntrega` | os outros cinco |
| `Financeiro` | `calcularRepasse` | os outros cinco |
| `CentralDeAtendimento` | `getCodigo`, `getStatus`, `cancelar` | `marcarComoPronto`, `confirmarEntrega`, `calcularRepasse` |
| `PainelDoSuporte` | **todos os seis** | nenhum |
 
Quatro classes são forçadas a depender de métodos que não usam. O `PainelDoSuporte` **não** tem do que reclamar: para ele, a interface completa é exatamente o que precisa. Isso mostra que o ISP é analisado **cliente por cliente**: uma interface grande não é, sozinha, uma violação. O problema está em entregá-la a quem só precisa de uma parte dela.
 
**2.** Além de confirmar a entrega, o app consegue **cancelar o pedido**, **marcar como pronto** e **ver o repasse** do restaurante, porque recebe um `Pedido` completo. É um problema de design porque o próprio tipo do parâmetro dá ao app esses poderes: nada no código impede o uso indevido, por erro ou de propósito. Com interfaces segregadas, quem só entrega recebe só a capacidade de entregar, e qualquer outra chamada vira **erro de compilação**. É o benefício de segurança visto no material: quem só precisa de uma operação não recebe o poder de fazer as outras.
 
**3.** Uma solução é criar uma interface para cada papel e fazer `Pedido` **estender** todas elas. Assim, `Pedido` continua existindo com os mesmos seis métodos, e as integrações dos parceiros (e o `PainelDoSuporte`) continuam funcionando sem nenhuma mudança:
 
```java
public interface PedidoEmPreparo {
    String getCodigo();
    void marcarComoPronto();
}
 
public interface PedidoParaEntrega {
    void confirmarEntrega(String foto);
}
 
public interface PedidoFaturavel {
    double calcularRepasse(double taxa);
}
 
public interface PedidoAcompanhavel {
    String getCodigo();
    String getStatus();
}
 
public interface PedidoCancelavel {
    void cancelar(String motivo);
}
 
//a interface completa continua existindo, agora como a soma dos papéis
//(PedidoNoAtendimento junta PedidoAcompanhavel e PedidoCancelavel: ver a resposta 4)
public interface Pedido extends PedidoEmPreparo, PedidoParaEntrega,
        PedidoFaturavel, PedidoNoAtendimento { }
 
//PedidoDelivery não muda nada: continua "implements Pedido"
 
//cada cliente pede só o que usa
public class PainelDaCozinha {
    public void finalizarPreparo(PedidoEmPreparo pedido) {
        pedido.marcarComoPronto();
        System.out.println("Pedido " + pedido.getCodigo() + " pronto para retirada");
    }
}
 
public class AppDoEntregador {
    public void entregar(PedidoParaEntrega pedido, String foto) {
        pedido.confirmarEntrega(foto);
    }
}
 
public class Financeiro {
    public double repasseDoDia(List<PedidoFaturavel> pedidos) {
        double total = 0;
        for (int i = 0; i < pedidos.size(); i++) {
            total += pedidos.get(i).calcularRepasse(0.12);
        }
        return total;
    }
}
 
//PainelDoSuporte continua recebendo Pedido: ele usa tudo
```
 
> O método `getCodigo` aparece em `PedidoEmPreparo` e em `PedidoAcompanhavel`. Em Java isso não é problema: quando uma classe implementa as duas, um único `getCodigo()` atende às duas interfaces.
 
**4.** Uma interface que **combina** os dois papéis:
 
```java
public interface PedidoNoAtendimento extends PedidoAcompanhavel, PedidoCancelavel { }
 
public class CentralDeAtendimento {
    public void atenderReclamacao(PedidoNoAtendimento pedido) {
        System.out.println("Pedido " + pedido.getCodigo() + ": " + pedido.getStatus());
        if (pedido.getStatus().equals("EM PREPARO")) {
            pedido.cancelar("Cliente desistiu");
        }
    }
}
```
 
Só criar `PedidoNoAtendimento` **não basta**. Em Java, um `PedidoDelivery` só é um `PedidoNoAtendimento` se isso estiver declarado na hierarquia, mesmo que ele já tenha todos os métodos. Por isso, `Pedido` estende `PedidoNoAtendimento` (como na resposta 3). Sem isso, `atenderReclamacao(new PedidoDelivery(...))` dá **erro de compilação**.
 
**5.** Não. A interface seria pequena, mas **sem coesão**: os dois métodos foram agrupados pelo que **não** são (não são do cliente final), e não por um papel em comum. Nenhum cliente usa os dois juntos: a cozinha voltaria a depender de `calcularRepasse`, e o financeiro, de `marcarComoPronto`. É o cuidado **falta de coesão** visto em aula: interfaces devem ser organizadas em torno de papéis ou capacidades, e não por exclusão.
 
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
