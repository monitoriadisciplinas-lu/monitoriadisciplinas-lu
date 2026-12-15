# Gabarito — Lista de Exercícios — DIP

**Disciplina:** Métodos Avançados de Programação (MAP) — UEPB  
**Professora:** Luciana de Queiroz Leal Gomes  
**Monitores:** Allan Guilherme, João Victor, Luíz Inacio  

> A numeração segue a **[Lista de Exercícios - DIP](Lista_DIP.md)**. As respostas são sugestões: outras soluções podem estar corretas, desde que o módulo de alto nível dependa apenas de abstrações e as dependências concretas sejam definidas fora dele.

---
### Questão 1 - Relatório de vendas
**Autor:** Allan Guilherme

**1.**  **Alto nível:** `RelatorioDeVendas` (regra de negócio: calcular o total do mês).  **Baixo nível:** `VendaDaoPostgres` (acesso ao banco) e `ExportadorPdfItext` (geração do PDF).

**2.** Não concordo, existem os seguintes problemas:
- **Dependência direta de uma classe concreta:** `RelatorioDeVendas` depende de `VendaDaoPostgres`, sem nenhuma abstração. Aqui o DIP simplesmente não foi aplicado.
- **Manutenção da dependência concreta (cuidado 4):** o atributo `exportador` tem o tipo da interface, mas o `new ExportadorPdfItext()` continua dentro do relatório. Para trocar de exportador, ainda é preciso editar o `RelatorioDeVendas`.
- **Vazamento de detalhes (cuidado 2):** a interface `Exportador` tem `configurarFonteItext()`, que só faz sentido para o iText. Um exportador CSV seria obrigado a implementar esse método (o que também viola o ISP), e o relatório continua “sabendo” que existe um iText.

**3.** As duas dependências são criadas **dentro** da classe com `new`. Não há como substituí-las por versões falsas (*fakes*/*mocks*) sem editar o `RelatorioDeVendas`.

**4.** Uma solução:

```java
//abstrações: pertencem ao lado do negócio e descrevem o que o relatório precisa
public interface FonteDeVendas {
    List<Venda> buscarDoMes(int mes);
}

public interface Exportador {
    void exportar(String conteudo);
}

//detalhes: dependem das abstrações
public class VendaDaoPostgres implements FonteDeVendas {
    @Override
    public List<Venda> buscarDoMes(int mes){
        List<Venda> vendas = new ArrayList<>();
        // SELECT * FROM vendas WHERE mes = ...
        return vendas;
    }
}

public class ExportadorPdfItext implements Exportador {
    private final String fonte;

    public ExportadorPdfItext(String fonte){
        this.fonte = fonte; // a configuração do iText fica aqui, escondida
    }

    @Override
    public void exportar(String conteudo){
        // gera o PDF usando a biblioteca iText e a fonte configurada...
    }
}

//alto nível: só conhece abstrações, recebidas pelo construtor
public class RelatorioDeVendas {
    private final FonteDeVendas fonteDeVendas;
    private final Exportador exportador;

    public RelatorioDeVendas(FonteDeVendas fonteDeVendas, Exportador exportador) {
        this.fonteDeVendas = fonteDeVendas;
        this.exportador = exportador;
    }

    public void gerar(int mes){
        List<Venda> vendas = fonteDeVendas.buscarDoMes(mes);
        double total = 0;
        for (int i = 0; i < vendas.size(); i++) {
            total += vendas.get(i).getValor();
        }
        exportador.exportar("Total de vendas do mês " + mes + ": R$ " + total);
    }
}

//composition root
public class Main {
    public static void main(String[] args) {
        RelatorioDeVendas relatorio = new RelatorioDeVendas(
            new VendaDaoPostgres(),
            new ExportadorPdfItext("Arial")
        );
        relatorio.gerar(11);
    }
}
```


**5.** Criar uma classe `ExportadorCsv implements Exportador` e trocar **uma linha no `main`** (no Composition Root). O `RelatorioDeVendas` não muda

---

### Questão 2 - Sistema de empréstimos de uma biblioteca
**Autor:** Luíz Inacio

**1.** O módulo `negocio` deveria ser mais estável, pois contém as regras de negócio. Já o módulo `infraestrutura` está mais sujeito a mudanças, como a troca do mecanismo de armazenamento.

**2.** Não. Apesar de utilizar uma interface e receber a dependência pelo construtor, `EmprestimoService` ainda depende do módulo de infraestrutura, como mostra a importação:

```java
import infraestrutura.RepositorioEmprestimos;
```

A interface deveria pertencer ao módulo de negócio, pois representa uma necessidade dele.

**3.** A direção atual das dependências é:

```text
negocio --> infraestrutura
```

Uma solução é mover a interface `RepositorioEmprestimos` para o pacote `negocio`.

```text
src/
├── negocio/
│   ├── EmprestimoService.java
│   └── RepositorioEmprestimos.java
│
└── infraestrutura/
    └── RepositorioEmMemoria.java
```

Em `RepositorioEmprestimos`, alterar o pacote:

```java
package negocio;

public interface RepositorioEmprestimos {
    boolean possuiEmprestimoAtivo(String codigoLivro);
    void registrar(String matricula, String codigoLivro);
}
```

Em `RepositorioEmMemoria`, adicionar a importação:

```java
import negocio.RepositorioEmprestimos;
```

Em `EmprestimoService`, remover a importação:

```java
import infraestrutura.RepositorioEmprestimos;
```

O restante do código permanece igual. A direção das dependências passa a ser:

```text
infraestrutura --> negocio
```

**4.** Sim. O `EmprestimoService` continua chamando os métodos da implementação concreta por meio da interface.

```text
Dependência do código-fonte:
infraestrutura --> negocio

Fluxo de execução:
negocio --> infraestrutura
```

O DIP inverte a direção das dependências do código-fonte, não necessariamente o fluxo de execução.

**5.** Basta criar uma classe `RepositorioBancoDeDados` no módulo `infraestrutura`, implementar a interface `RepositorioEmprestimos` e alterar o Composition Root para utilizar a nova implementação.

O módulo `negocio` e a regra de empréstimo permanecem iguais, desde que a nova implementação respeite o contrato da interface.

---

### Questão 3 - Aviso de média por e-mail e WhatsApp
**Autor:** João Victor

**1.** Há injeção, mas não há inversão. A dependência é **injetada**, porque `AvisoDeMedia` a recebe pelo construtor em vez de dar `new`. Só que injeção é a técnica de *como* o objeto chega; o DIP trata de *quem* se depende. `ClienteSmtp` é uma interface que descreve o funcionamento do protocolo de e-mail (servidor, porta, cabeçalhos), e não o que o aviso precisa. A regra de negócio continua presa a um detalhe: ela sabe que o aviso vai por SMTP, pelo servidor do Gmail e na porta 587.

**2.** O `ClienteWhatsApp` teria de:
- deixar `conectar` e `desconectar` vazios (ou lançar exceção), ignorando o servidor e a porta;
- em `enviarMime`, ler o texto dos cabeçalhos para descobrir quem é o aluno. Mas ali só há o e-mail, e o WhatsApp precisa do **telefone**, que nunca chega.

Ou seja, não dá para implementar sem gambiarra e sem alterar `AvisoDeMedia`. É o cuidado 3, **abstração subordinada ao baixo nível**: a interface foi desenhada a partir da tecnologia. Ter a palavra `interface` no código não garante o DIP.

**3.** Não. É o cuidado 1, **abstração excessiva**. `CalculadoraDeMedia` é regra de negócio estável: não acessa banco nem rede, só tem uma implementação e pode ser usada de verdade nos testes. A interface passaria a fazer sentido se surgissem formas diferentes de calcular a média (por exemplo, aritmética em uma disciplina e ponderada em outra).

**4.** Uma solução (`Aluno` e `CalculadoraDeMedia` não mudam):

```java
// abstração: descreve o que o negócio precisa (avisar um aluno)
public interface Notificador {
    void notificar(Aluno aluno, String mensagem);
}

// detalhes: cada um sabe qual contato usar e como enviar
public class NotificadorEmail implements Notificador {
    private final String servidor;
    private final int porta;

    public NotificadorEmail(String servidor, int porta) {
        this.servidor = servidor;
        this.porta = porta;
    }

    @Override
    public void notificar(Aluno aluno, String mensagem) {
        // conecta em servidor:porta, envia para aluno.getEmail() e desconecta...
    }
}

public class NotificadorWhatsApp implements Notificador {
    @Override
    public void notificar(Aluno aluno, String mensagem) {
        // envia para aluno.getTelefone() pela API do WhatsApp...
    }
}

// alto nível: não sabe por onde o aviso vai
public class AvisoDeMedia {
    private final Notificador notificador;
    private final CalculadoraDeMedia calculadora;

    public AvisoDeMedia(Notificador notificador, CalculadoraDeMedia calculadora) {
        this.notificador = notificador;
        this.calculadora = calculadora;
    }

    public void avisar(Aluno aluno) {
        double media = calculadora.calcular(aluno.getNotas());
        if (media < 7.0) {
            notificador.notificar(aluno,
                "Olá, " + aluno.getNome() + ". Sua média foi " + media);
        }
    }
}

// Composition Root: único lugar que escolhe a implementação
public class Main {
    public static void main(String[] args) {
        AvisoDeMedia aviso = new AvisoDeMedia(
            new NotificadorEmail("smtp.gmail.com", 587), // ou new NotificadorWhatsApp()
            new CalculadoraDeMedia()
        );
        aviso.avisar(new Aluno("Ana", "ana@exemplo.com", "83 90000-0000",
            List.of(4.0, 6.0)));
    }
}
```

**5.** O *fake* só anota quem foi avisado:

```java
public class NotificadorFake implements Notificador {
    final List<String> avisados = new ArrayList<>();

    @Override
    public void notificar(Aluno aluno, String mensagem) {
        avisados.add(aluno.getNome());
    }
}

public class TesteAvisoDeMedia {
    public static void main(String[] args) {
        NotificadorFake fake = new NotificadorFake();
        AvisoDeMedia aviso = new AvisoDeMedia(fake, new CalculadoraDeMedia());

        aviso.avisar(new Aluno("Bia", "bia@exemplo.com", "", List.of(5.0, 5.0)));
        aviso.avisar(new Aluno("Caio", "caio@exemplo.com", "", List.of(8.0, 8.0)));

        System.out.println(fake.avisados); // [Bia]
    }
}
```

---
