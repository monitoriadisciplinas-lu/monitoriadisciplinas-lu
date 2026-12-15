# Lista de Exercícios — ISP (Princípio da Segregação de Interfaces)

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

**Instruções:**
- Os códigos estão em Java
- Tente resolver cada questão antes de consultar o [gabarito](Gabarito_Lista_ISP.md)

---

### Questão 1 - Delivery de interfaces
**Tópicos:** Análise por cliente, segurança, evolução de interfaces publicadas, combinação de papéis e coesão · **Autor:** Allan Guilherme
 
**Nível:** intermediário
 
<details>
<summary><b>O que estudar antes de resolver</b></summary>
 
Seções do [material de apoio](ISP_Material_de_apoio.pdf):
 
- **Exemplo 3 (o problema também é do cliente):** inclusive a interface que **estende** outra (`RepositorioDeAlunos extends ConsultaDeAlunos`).
- **Cuidados (o que costuma confundir):** principalmente o de dividir pensando só em quem implementa.
- **Benefícios da aplicação do ISP:** releia o último item.
 
**Dica:** monte uma tabela com uma linha por classe que recebe um `Pedido` e marque quais métodos cada uma realmente chama.
 
</details>
 
Um aplicativo de delivery representa os pedidos com uma única interface, usada por várias partes do sistema:
 
```java
public interface Pedido {
    String getCodigo();
    String getStatus();
    void marcarComoPronto();
    void confirmarEntrega(String foto);
    void cancelar(String motivo);
    double calcularRepasse(double taxa);
}
 
public class PedidoDelivery implements Pedido {
    private final String codigo;
    private final double valor;
    private String status = "EM PREPARO";
 
    public PedidoDelivery(String codigo, double valor) {
        this.codigo = codigo;
        this.valor = valor;
    }
 
    public String getCodigo() { return codigo; }
    public String getStatus() { return status; }
    public void marcarComoPronto() { status = "PRONTO"; }
    public void confirmarEntrega(String foto) { status = "ENTREGUE"; }
    public void cancelar(String motivo) { status = "CANCELADO: " + motivo; }
    public double calcularRepasse(double taxa) { return valor * (1 - taxa); }
}
```
 
Estas são as classes do sistema que usam um `Pedido`:
 
```java
//tela da cozinha do restaurante
public class PainelDaCozinha {
    public void finalizarPreparo(Pedido pedido) {
        pedido.marcarComoPronto();
        System.out.println("Pedido " + pedido.getCodigo() + " pronto para retirada");
    }
}
 
//app instalado no celular dos entregadores (muitos são terceirizados)
public class AppDoEntregador {
    public void entregar(Pedido pedido, String foto) {
        pedido.confirmarEntrega(foto);
    }
}
 
//calcula quanto o restaurante recebe depois da taxa do aplicativo
public class Financeiro {
    public double repasseDoDia(List<Pedido> pedidos) {
        double total = 0;
        for (int i = 0; i < pedidos.size(); i++) {
            total += pedidos.get(i).calcularRepasse(0.12);
        }
        return total;
    }
}
 
//atendentes que respondem às reclamações dos clientes
public class CentralDeAtendimento {
    public void atenderReclamacao(Pedido pedido) {
        System.out.println("Pedido " + pedido.getCodigo() + ": " + pedido.getStatus());
        if (pedido.getStatus().equals("EM PREPARO")) {
            pedido.cancelar("Cliente desistiu");
        }
    }
}
 
//equipe de suporte, que pode corrigir manualmente qualquer etapa de um pedido
public class PainelDoSuporte {
    public void exibir(Pedido pedido) {
        System.out.println(pedido.getCodigo() + " | " + pedido.getStatus()
            + " | repasse: " + pedido.calcularRepasse(0.12));
    }
    public void forcarPronto(Pedido pedido) { pedido.marcarComoPronto(); }
    public void forcarEntrega(Pedido pedido) { pedido.confirmarEntrega("sem-foto"); }
    public void forcarCancelamento(Pedido pedido, String motivo) { pedido.cancelar(motivo); }
}
```
 
Além disso, a interface `Pedido` é pública: vários restaurantes parceiros já escreveram integrações que recebem um `Pedido`, e esse código **não pode ser alterado** pela equipe do aplicativo.
 
**Responda:**
1. Para cada uma das cinco classes acima, quais métodos de `Pedido` ela realmente chama? Quais delas são forçadas a depender de métodos que não usam? Alguma delas **não** tem motivo para “reclamar” do tamanho da interface?
2. O `AppDoEntregador` roda no celular de entregadores terceirizados. O que ele consegue fazer hoje com um pedido, além de confirmar a entrega? Por que isso é um problema de **design**, e não só uma questão de “confiar em quem programa o app”?
3. Refatore o código aplicando ISP **sem quebrar** as integrações dos restaurantes parceiros, que continuam recebendo um `Pedido`.
4. A `CentralDeAtendimento` precisa de métodos de mais de um papel (consultar e cancelar). Que tipo ela deve receber como parâmetro? Depois de criar esse tipo, o que mais precisa ser feito para que um `PedidoDelivery` possa ser passado para ela?
5. Um colega propõe juntar `marcarComoPronto` e `calcularRepasse` em uma interface `OperacoesInternas`, “porque nenhuma das duas é usada pelo cliente final”. Você concorda?
 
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
